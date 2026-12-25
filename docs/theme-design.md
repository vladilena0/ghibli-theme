# Studio Ghibli Themes — Design & Technical Specification

This document specifies the architecture, color token system, contrast guarantees, wallpaper pipeline, and dual-surface mapping for **Studio Ghibli Themes** across **Google Antigravity App** (`v2.42.0+`) and **Antigravity CLI (`agy` `v1.6.1+`)**.

## 1. Included Themes (Named by Anime Title)

| Preset / Scheme | Mode | File ID | Visual Motif | Palette Foundation |
| :--- | :---: | :--- | :--- | :--- |
| **哈尔的移动城堡** (*Howl's Moving Castle*) | Light | `howl` | Flying castle drifting across clear cumulus skies | Low-glare warm parchment (`#EFE9DD`), forest sage accent (`#3D6E4E`) inspired by `Ghibli Sky` |
| **龙猫** (*My Neighbor Totoro*) | Dark | `totoro` | Rainy night bus stop under forest canopy | Deep moss forest (`#1A251F`), warm cream ink (`#EAE2D3`), moss mint accent (`#6FB88A`) inspired by `Ghibli Forest` |
| **千与千寻** (*Spirited Away — Sea Train*) | Light | `chihiro-light` | Twilight ocean train & mirror sea | Low-glare misty lavender paper (`#E7E3EE`), Aburaya plum accent (`#7A3B5E`), auto-paired with `chihiro-dark` |
| **千与千寻** (*Spirited Away — Bathhouse Night*) | Dark | `chihiro-dark` | Aburaya bathhouse glowing at night | Deep plum twilight (`#1A1420`), warm lantern coral-gold (`#F09472` / `#FFD080`) inspired by `Spirited Night` |

## 2. Repository Architecture

The repository root is directly installable as an official zero-MCP Antigravity App Theme Plugin while also providing four directly importable `agy` CLI native JSON themes:

```text
ghibli-theme/
├── plugin.json                     # Antigravity App plugin manifest (0 MCP, non-invasive)
├── themes/
│   ├── howl.json                   # Antigravity App Light theme
│   ├── totoro.json                 # Antigravity App Dark theme
│   ├── chihiro-light.json          # Antigravity App Light theme (paired under "千与千寻")
│   └── chihiro-dark.json           # Antigravity App Dark theme (paired under "千与千寻")
├── assets/
│   ├── howl.webp                   # 1920x1420 animated WebP (3.25 MiB, 10fps, loop=0)
│   ├── totoro.webp                 # 1920x1420 60s narrative WebP (3.78 MiB, 60,000 ms, loop=0)
│   ├── chihiro-light.webp          # 1920x1420 feathered WebP (0.15 MiB)
│   └── chihiro-dark.webp           # 1920x1420 animated WebP (3.26 MiB, 16fps, loop=0)
├── cli-themes/
│   ├── howl.json                   # agy CLI Light scheme (paintScreen: false)
│   ├── totoro.json                 # agy CLI Dark scheme (paintScreen: false)
│   ├── chihiro-light.json          # agy CLI Light scheme (paintScreen: false)
│   └── chihiro-dark.json           # agy CLI Dark scheme (paintScreen: false)
├── docs/
│   └── theme-design.md             # This specification
└── README.md                       # Bilingual English + Simplified Chinese guide
```

## 3. Wallpaper Engineering (`assets/*.webp`)

- **Shared Home & Chat framing**: Each theme points both `wallpapers.home` (`opacity: 1.0`) and `wallpapers.chat` (`0.34–0.44`) at the exact same `1920x1420` `.webp` file so transitioning from Home into a conversation has zero zoom or framing jump.
- **Greeting clearance without visible seam**: Each `1920x1080` animated scene is extended to `1920x1420` via a `130px` half-cosine feather into a `340px` solid band matching the theme's exact `background` hex.
- **Seamless infinite playback**: Animated `.webp` assets stay strictly below Antigravity's `4 MiB` per-surface limit with `ANIM loop=0`.
  - **`totoro.webp` (v2 — True 60-Second Narrative Loop, `3.78 MiB`, `60,000 ms`)**: Built with a custom RIFF/ANMF WebP muxer using pixel-locked resting/eye-contact/blink keyframes and two start/end-locked `1080p` motion clips. During `0–10s`, the girl gently tilts her red umbrella back-left and shares a warm eye-contact smile with Totoro before returning smoothly to the resting pose; during `10–60s`, the scene rests at `q=86` full-1080p clarity while Totoro blinks naturally every `10s` (`t = 20s, 30s, 40s, 50s`) beneath subtle warm streetlamp breathing, ending seamlessly on Frame `0`.
  - **`howl.webp` & `chihiro-dark.webp`**: Built with cosine cross-dissolve loop windows (`ANIM loop=0`).
- **Unobstructed chat reading**: `wallpapers.chatColumn` is intentionally omitted so prose and code remain clean without a vertical dark veil bar.

## 4. Contrast Verification (WCAG AA / AAA)

Every core, semantic, sidebar, and Prism syntax token was programmatically verified against each theme's `background` and `card` surfaces:

| Theme | `foreground` / `background` | Minimum Prism Syntax Contrast | Status |
| :--- | :---: | :---: | :---: |
| `howl.json` (Light) | `12.38:1` (AAA) | `5.26:1` (AA+) | Pass |
| `totoro.json` (Dark) | `12.28:1` (AAA) | `6.09:1` (AA+) | Pass |
| `chihiro-light.json` (Light) | `13.24:1` (AAA) | `5.03:1` (AA+) | Pass |
| `chihiro-dark.json` (Dark) | `14.58:1` (AAA) | `5.63:1` (AA+) | Pass |

## 5. Antigravity CLI (`agy`) Integration

Each file under `cli-themes/` implements all `23` UI `colors` keys and `13` syntax `code` keys from the official Antigravity CLI native JSON schema:

- `"paintScreen": false` by default so terminal emulators retain their native background and transparency without screen-painting interference.
- Explicit `"light": true` / `"light": false` flags allow clean pairing under `"colorScheme": "adaptive"` in `~/.gemini/antigravity-cli/settings.json`.

## 6. Credits

- Palette structure and color inspiration adapted from [danibram/ghibli-theme](https://github.com/danibram/ghibli-theme).
- Reference still frames sourced from Studio Ghibli's official public still gallery (`ghibli.jp/works/`, for personal non-commercial use).
