# Studio Ghibli Themes — Design & Technical Specification

This document specifies the architecture, color token system, WCAG contrast guarantees, jitter-free `12 fps` WebP wallpaper pipeline, and dual-surface mapping for **Studio Ghibli Themes** across **Google Antigravity App** (`v2.42.0+`) and **Antigravity CLI (`agy` `v1.6.1+`)**.

## 1. Included Themes (Named by Anime Title)

Single-mood scenes ship as dedicated single-mode presets instead of forcing unrelated Day/Night pairs, while **Spirited Away · Sea Train** ships as a unified adaptive Light + Dark preset sharing the exact same framing:

| Preset / Scheme | Mode | File ID | Visual Motif | Palette Foundation |
| :--- | :---: | :--- | :--- | :--- |
| **哈尔的移动城堡** (*Howl's Moving Castle*) | Light | `howl` | Flying castle drifting across clear cumulus skies | Low-glare warm parchment (`#EFE9DD`), forest sage accent (`#3D6E4E`) |
| **龙猫** (*My Neighbor Totoro*) | Dark | `totoro` | Solo Totoro under dark umbrella at a rainy night forest bus stop | Deep moss forest (`#1A251F`), warm cream ink (`#EAE2D3`), moss mint accent (`#6FB88A`) |
| **千与千寻 · 汤屋夜** (*Spirited Away — Bathhouse Night*) | Dark | `chihiro-dark` | Aburaya bathhouse glowing at night (standalone Dark) | Deep plum twilight (`#1A1420`), warm lantern coral-gold (`#F09472` / `#FFD080`) |
| **千与千寻 · 海上列车** (*Spirited Away — Sea Train*) | Light | `sea-train-light` | Stationary sunset train at submerged wooden station platform (`v1` warm ivory-linen) | Low-glare warm linen (`#E4DFD5`, `Y=0.74`), deep sage-teal accent (`#235C56`) |
| **千与千寻 · 海上列车** (*Spirited Away — Sea Train*) | Dark | `sea-train-dark` | Stationary starlight train with warm illuminated cabin windows (`v1` Prussian indigo) | Deep Prussian night (`#131D2E`), sea-foam teal accent (`#58B8A4`), warm cabin glow |

## 2. Repository Architecture

The repository root is directly installable as an official zero-MCP Antigravity App Theme Plugin while also providing five directly importable `agy` CLI native JSON themes:

```text
ghibli-theme/
├── plugin.json                         # Antigravity App plugin manifest (0 MCP, non-invasive)
├── themes/
│   ├── howl.json                       # Antigravity App Light theme
│   ├── totoro.json                     # Antigravity App Dark theme
│   ├── chihiro-dark.json               # Antigravity App standalone Dark theme ("千与千寻 · 汤屋夜")
│   ├── sea-train-light.json            # Antigravity App Light theme (paired under "千与千寻 · 海上列车")
│   └── sea-train-dark.json             # Antigravity App Dark theme  (paired under "千与千寻 · 海上列车")
├── assets/
│   ├── howl.webp                       # 1920x1420 animated WebP (3.25 MiB, loop=0)
│   ├── totoro.webp                     # 1920x1420 animated WebP (3.75 MiB, 12fps, 6.06s, loop=0)
│   ├── chihiro-dark.webp               # 1920x1420 animated WebP (3.26 MiB, 16fps, loop=0)
│   ├── sea-train-light-home.webp       # 1920x1420 animated WebP (3.58 MiB, 12fps, 6.47s, loop=0)
│   ├── sea-train-light-chat.webp       # 1920x1420 readability-lifted Chat WebP (3.25 MiB, 12fps, loop=0)
│   └── sea-train-dark.webp             # 1920x1420 animated WebP (2.09 MiB, 12fps, 6.47s, loop=0)
├── cli-themes/
│   ├── howl.json                       # agy CLI Light scheme (paintScreen: false)
│   ├── totoro.json                     # agy CLI Dark scheme (paintScreen: false)
│   ├── chihiro-dark.json               # agy CLI Dark scheme (paintScreen: false)
│   ├── sea-train-light.json            # agy CLI Light scheme (paintScreen: false)
│   └── sea-train-dark.json             # agy CLI Dark scheme (paintScreen: false)
├── docs/
│   └── theme-design.md                 # This specification
└── README.md                           # Bilingual English + Simplified Chinese guide
```

## 3. Wallpaper Engineering (`assets/*.webp`)

- **Tripod-locked native source pipeline**: All newly produced animated assets (`totoro.webp`, `sea-train-light-{home,chat}.webp`, `sea-train-dark.webp`) are mastered from Google Flow's native `720p` (`1280x720 @ 24fps`) original streams rather than the server-side `1080p` AI upscaler (which introduces `±1.5–2.3 px` horizontal micro-shake on static anime lineart), then deterministically upscaled via `Lanczos` (`1920x1080`) with gentle luma micro-crispness (`unsharp=3:3:0.35:3:3:0.0`).
- **Exact integer `2:1` cadence & zero mid-loop keyframe pumping**: Frames are decimated by an exact integer divisor (`24fps -> 12fps`, uniform `83ms` per frame, eliminating `2:3` pulldown judder) and encoded with keyframes strictly restricted to `[0]` or `[0, N-1]` — zero mid-loop `VP8` keyframes, zero periodic brightness/quantization pumping, and zero residual facial delta ghosting.
- **Home fade-mask framing & greeting clearance**: Every `1920x1080` animated scene is extended to `1920x1420` via a `130–135px` half-cosine feather into a `340px` solid band matching the theme's exact `background` hex. For **Sea Train**, the horizon is lifted to `y=585` so the train sits squarely inside Antigravity Home's prime `34–41%` visibility window rather than the bottom fade band.
- **Dedicated readability-lifted Light Chat surface**: `sea-train-light.json` pairs the full-contrast `sea-train-light-home.webp` (`opacity: 1`) with a shadow-lifted `sea-train-light-chat.webp` (`opacity: 0.44`) sharing pixel-identical geometry, guaranteeing WCAG AA (`>= 4.60:1`) across 100% of pixels behind prose, inline code, and syntax comments without adding an opaque chat column veil.
- **Automated decoder-level verification gate**: Every `.webp` is decoded frame-by-frame (plus headless Chromium decode check `OK:1920x1420`) and must pass: size `<= 4 MiB`, `ANIM loop=0`, `mid_kfs == []`, FFT sub-pixel static-subject lock `max|dx|, max|dy| <= 0.06 px` (`revs == 0`), balanced full-width motion, and seamless loop wraparound continuity.

## 4. Contrast Verification (WCAG AA / AAA)

Every core, semantic, sidebar, and Prism syntax token was programmatically verified against each theme's `background` and `card` surfaces, and Sea Train Chat readability was verified directly against the pixel-blended animated Chat wallpaper:

| Theme | `foreground` / `background` | Minimum Solid Syntax CR | Blended Chat Pixel CR (`fg` / `code` / `comment`) | Status |
| :--- | :---: | :---: | :---: | :---: |
| `howl.json` (Light) | `12.38:1` (AAA) | `5.26:1` (AA+) | — | Pass |
| `totoro.json` (Dark) | `12.28:1` (AAA) | `6.09:1` (AA+) | — | Pass |
| `chihiro-dark.json` (Dark) | `14.58:1` (AAA) | `5.63:1` (AA+) | — | Pass |
| `sea-train-light.json` (Light) | `13.32:1` (AAA) | `6.10:1` (AA+) | min `7.71` / `4.84` / `4.60` (p5 `8.51` / `5.35` / `5.08`) | Pass |
| `sea-train-dark.json` (Dark) | `14.74:1` (AAA) | `5.80:1` (AA+) | p5 `12.28` / `7.81` / `4.84` (med `14.28` / `9.08` / `5.62`) | Pass |

## 5. Antigravity CLI (`agy`) Integration

Each file under `cli-themes/` implements all `23` UI `colors` keys and `13` syntax `code` keys from the official Antigravity CLI native JSON schema:

- `"paintScreen": false` by default so terminal emulators retain their native background and transparency without screen-painting interference.
- Explicit `"light": true` / `"light": false` flags allow clean pairing under `"colorScheme": "adaptive"` in `~/.gemini/antigravity-cli/settings.json`.

## 6. Credits

- Palette structure and color inspiration adapted from [danibram/ghibli-theme](https://github.com/danibram/ghibli-theme).
- Reference still frames sourced from Studio Ghibli's official public still gallery (`ghibli.jp/works/`, for personal non-commercial use).
