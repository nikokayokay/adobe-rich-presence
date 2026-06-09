read me from the info .zip **


- vibecoded; first test from toying w/ mythos decided to make something simple

# Adobe Rich Presence for Discord

Show what you're creating, not just that you're online. This daemon detects Adobe Creative Cloud apps automatically and mirrors them to Discord Rich Presence — product logo, active file name, rotating status text, live tool detection in Photoshop, session timer, and profile buttons.

```
🎨 Adobe Photoshop
   poster_v3.psd
   Color grading | Brush tool
   42:17 elapsed
   [ View project ]  [ Open Creative Cloud ]
```

## Features

- **Zero-toggle detection** — based on running processes and the focused window, not manual switching
- **Live tool detection in Photoshop** — an optional UXP plugin reports your *actual* active tool (Brush, Pen, Crop, Type...) and real export events over a localhost WebSocket
- **Activity states** — Editing / Idle / Exporting, switched automatically (system-wide idle detection; render-window detection for Premiere and After Effects)
- **Rotating status text** — app-specific vocabulary plus meaningful session time ("Working for 42m"), never a dead 0:00 timer
- **Multi-app** — Photoshop, Premiere Pro, After Effects, Illustrator out of the box; adding more is a config entry, not code
- **Resilient** — survives Discord restarting, Adobe apps crashing, and rapid app switching; respects Discord's rate limits with a token bucket
- **Private by design** — everything runs locally; nothing leaves your machine except the presence payload to your own Discord client. Document names can be hidden with one config flag.

## Requirements

- [Node.js](https://nodejs.org) 18 or newer
- The Discord **desktop** app (Rich Presence uses a local IPC socket — the browser version cannot work)
- Windows or macOS (Linux runs process detection only; see [Platform notes](#platform-notes))

## Quick start

### 1. Clone and install

```bash
git clone https://github.com/YOURNAME/adobe-rpc.git
cd adobe-rpc
npm install
```

### 2. Create your Discord application

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) → **New Application**
2. Name it `Adobe Photoshop` or `Adobe Creative Cloud` — **the application name is the "Playing ..." line** everyone sees
3. Copy the **Application ID** from General Information

### 3. Configure

```bash
cp config.example.json config.json     # Windows: copy config.example.json config.json
```

Open `config.json` and set `clientId` to your Application ID. Optionally edit the two buttons — note Discord only accepts `https://` URLs there (no `photoshop://` deep links), and you can never see buttons on your *own* profile; everyone else can.

### 4. Upload art assets

In your Discord application → **Rich Presence → Art Assets**, upload square PNGs (minimum 512×512) with these exact key names:

| Key | Used for |
|---|---|
| `photoshop` | Photoshop large logo |
| `premiere` | Premiere Pro large logo |
| `aftereffects` | After Effects large logo |
| `illustrator` | Illustrator large logo |
| `status-active` | small icon: editing (no live tool known) |
| `status-idle` | small icon: idle |
| `status-export` | small icon: exporting / rendering |
| `tool-brush` `tool-pen` `tool-crop` `tool-type` `tool-move` `tool-select` | small icons: live Photoshop tools (requires the UXP plugin) |

Missing assets never break anything — Discord just shows no image for that key. Start with the four logos and three status icons. **New uploads take 5–15 minutes to propagate**; restart the daemon before assuming something's wrong.

### 5. Run

```bash
npm run build
npm start
```

You should see `connected to Discord`. Open an Adobe app and check your profile. In Discord, make sure Settings → Activity Privacy → **"Display current activity as a status message"** is enabled.

For development with hot reload: `npm run dev`.

## Live tool detection (the UXP plugin)

Without the plugin, Photoshop presence still works fully — tool names are simulated from a curated status pool. With it, the small image and state line track your **real** active tool, document names come from the Photoshop API instead of window-title parsing, and Export As triggers a real "Exporting" state.

1. Install **UXP Developer Tools** from the Creative Cloud desktop app
2. With Photoshop *and* the daemon running: UXP Developer Tools → **Add Plugin** → select `uxp-plugin/manifest.json` → **Load**
3. A small "RPC Beacon" panel appears in Photoshop showing "Connected to presence daemon"; the daemon logs `live tool detection active`

The plugin talks only to `ws://127.0.0.1:48732` — localhost, nothing external. Photoshop has ~70 tools and only the common ones are mapped; when you select an unmapped one, the daemon logs its raw class name once, and you add it to `PS_TOOL_MAP` in `src/apps.ts`. Note that dev-loaded UXP plugins unload when Photoshop closes — re-Load each session, or package as a `.ccx` (one click in UXP Developer Tools) for permanent install.

## Configuration reference

| Key | Default | Meaning |
|---|---|---|
| `clientId` | — | Your numeric Discord Application ID |
| `buttons` | placeholders | Up to 2 profile buttons, https URLs only |
| `pollSeconds` | `2` | Detection cadence |
| `rotateSeconds` | `10` | State-text rotation. Discord allows 5 activity updates per 20s; the daemon enforces this, so values below ~5 just queue. |
| `idleMinutes` | `5` | System input idle before presence flips to Idle |
| `showDocumentNames` | `true` | Set `false` to hide file names entirely (privacy) |
| `onlyWhenFocused` | `false` | `true` clears presence whenever a non-Adobe window is focused |
| `bridgePort` | `48732` | UXP bridge port (must match `uxp-plugin/main.js` + manifest) |
| `assetTheme` | `"default"` | `"dark"` appends `-dark` to every asset key. Note: Discord shows the *same* asset to all viewers regardless of their theme — per-viewer dark mode is not possible on the platform; this switches your whole set. |

### Adding another Adobe app

One entry in `src/apps.ts` plus one logo upload:

```ts
{
  id: "indesign",
  displayName: "Adobe InDesign",
  largeImage: "indesign",
  priority: 40,
  processMatch: ["indesign"],
  statusPool: ["Laying out pages", "Setting type"],
  exportTitleHints: ["export"],
},
```

`processMatch` substrings are checked case-insensitively against process names, which is why one entry covers both `InDesign.exe` (Windows) and `Adobe InDesign 2026` (macOS).

## Run at startup

**Windows** — after `npm run build`, create a shortcut in `shell:startup` (Win+R) targeting:

```
"C:\Program Files\nodejs\node.exe" C:\path\to\adobe-rpc\dist\index.js
```

**macOS** — use a launchd user agent in `~/Library/LaunchAgents` pointing at `node /path/to/adobe-rpc/dist/index.js` with `RunAtLoad` and `KeepAlive`.

## Platform notes

| Capability | Windows | macOS | Linux |
|---|---|---|---|
| Process detection | ✅ | ✅ | ✅ (Wine) |
| Focused app + window title | ✅ Win32 sidecar | ✅ AppleScript (titles need Accessibility permission) | ❌ priority fallback |
| System idle detection | ✅ GetLastInputInfo | ✅ ioreg | ❌ |
| UXP bridge | ✅ | ✅ | — |

On macOS, grant Accessibility permission to your terminal (System Settings → Privacy & Security → Accessibility) to get document names from window titles; everything else works without it.

## How detection actually works (honesty section)

App, document, idle, and Premiere/AE render detection are **real** — process scan + a persistent PowerShell sidecar reading `GetForegroundWindow`/`GetLastInputInfo` on Windows, AppleScript + `ioreg` on macOS. Photoshop **tool state is only real via the UXP plugin** — there is no external API for it, and any project claiming otherwise is guessing. Without the plugin, status text is clearly vocabulary-level simulation ("Compositing") rather than fake precision.

## Troubleshooting

- **`Discord unavailable; retrying`** — the Discord *desktop* app isn't running. Browser Discord cannot work.
- **Presence shows, no images** — asset propagation lag (wait 15 min, restart daemon) or a key-name typo in Art Assets.
- **No document name** — the app's window title doesn't expose it (or macOS Accessibility permission is missing). The UXP plugin fixes this for Photoshop.
- **Buttons missing on your own profile** — by design; Discord hides your own buttons from you. Ask a friend or check from another account.
- **`No inputs were found in config file`** on build — your `src/` folder is missing or empty; check the repo structure survived your download/clone.

## Disclaimer

This is an unofficial fan project. Not affiliated with, endorsed by, or sponsored by Adobe Inc. or Discord Inc. "Adobe", "Photoshop", "Premiere Pro", "After Effects", "Illustrator", and the associated logos are trademarks of Adobe Inc. — logo assets are **not** bundled with this repository; you upload your own to your own Discord application for personal use. Use of Adobe marks should follow [Adobe's brand guidelines](https://www.adobe.com/legal/permissions.html).

## License

MIT — see [LICENSE](LICENSE).
