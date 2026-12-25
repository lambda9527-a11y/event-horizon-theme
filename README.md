# Event Horizon Theme for Google Antigravity

A high-contrast dark **Midnight Galaxy** UI theme plugin for **Google Antigravity App (`v2.42.0+`)** featuring a seamlessly looping **1080p 24fps 3D volumetric relativistic black-hole animated WebP** wallpaper, light-violet (`#d2bcff`) code highlighting, and a translucent `chatColumn` reading veil.

## Highlights

- **3D Volumetric Animated Black Hole (`1920×1080`, 24fps, 80-frame seamless loop)**: Schwarzschild geodesic raytraced accretion disk with swirling turbulent plasma, foreground optical occlusion, and continuous gravitational infall right up to the event horizon.
- **Zero Runtime Overhead**: Native animated `.webp` wallpapers (`~3.4 MiB` each, under Antigravity's `4 MiB` cap) — no JS, WebGL, or heavy SVG filters.
- **Dedicated Surface Framing**:
  - `wallpapers.home`: Positioned cleanly for Antigravity's top-to-bottom Home fade mask.
  - `wallpapers.chat` + `wallpapers.chatColumn`: Vibrant animated black hole in the periphery with a lightweight `1.4 KiB` cosmic-indigo reading veil and hairline edge rails keeping prose and code sharp.
- **WCAG AA Verified Palette**: Obsidian `#020107` background, crisp `#f0f0ff` prose (`18.43:1`), light-violet `#d2bcff` inline code (`12.26:1`), 18 Prism syntax tokens, and full Strong Contrast (`*Strong`) overrides.

## Installation

### Option 1: Install via `agy` CLI (recommended)

```bash
git clone https://github.com/lambda9527-a11y/event-horizon-theme.git
agy plugin validate --strict ./event-horizon-theme
agy plugin install ./event-horizon-theme
```

### Option 2: Manual install

Copy this repository into your global Antigravity plugins folder:

- **macOS / Linux:** `~/.gemini/config/plugins/event-horizon-theme/`
- **Windows:** `%USERPROFILE%\.gemini\config\plugins\event-horizon-theme\`

### Activate the Theme

1. Open **Google Antigravity App** → **Plugins > Installed** → **Event Horizon Theme**.
2. Click **Apply** on the **Event Horizon** card under **Themes**.
3. Open **New chat** (Home) or any conversation to see the animated wallpapers.
4. Switch presets or revert to `Default` anytime under **Settings > Appearance > Preset**.

## Bundle Contents

```text
event-horizon-theme/
├── plugin.json
├── README.md
├── LICENSE
├── themes/
│   └── event-horizon.json
└── assets/
    ├── event-horizon-home.webp     # 1080p 24fps animated Home wallpaper (~3.4 MiB)
    ├── event-horizon-chat.webp     # 1080p 24fps animated Chat wallpaper (~3.4 MiB)
    ├── event-horizon-column.svg    # chatColumn reading veil + hairline rails
    └── logo.svg                    # Plugin icon
```

## License

MIT — see [LICENSE](./LICENSE).
