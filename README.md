# Studio Ghibli Themes for Google Antigravity

[English](#english) | [简体中文](#简体中文)

---

## English

A collection of anime-named, official non-invasive **Studio Ghibli** themes for both **Google Antigravity App** (`v2.42.0+`) and **Antigravity CLI (`agy` `v1.6.1+`)** — zero client patching, zero background MCP processes, WCAG AA/AAA verified palettes (including pixel-verified blended chat readability), and jitter-free `1080p` `12 fps` seamless looping animated WebP wallpapers.

### Included Themes

| Theme Name | Mode | Wallpaper | Palette Vibe |
| :--- | :---: | :--- | :--- |
| **哈尔的移动城堡** (*Howl's Moving Castle*) | Light | 1080p animated WebP (`3.25 MiB`, `loop=0`) | Low-glare warm parchment (`#EFE9DD`) & forest sage |
| **龙猫** (*My Neighbor Totoro*) | Dark | 1080p animated WebP (`3.75 MiB`, `12 fps`, `loop=0`, zero-jitter solo remaster) | Deep rainy moss forest (`#1A251F`) & warm cream |
| **千与千寻 · 汤屋夜** (*Spirited Away — Bathhouse Night*) | Dark | 1080p animated WebP (`3.26 MiB`, `16 fps`, `loop=0`, standalone Dark) | Midnight Aburaya plum (`#1A1420`) & lantern gold |
| **千与千寻 · 海上列车** (*Spirited Away — Sea Train*) | Light / Dark (Adaptive) | Dual 1080p `12 fps` animated WebPs (`3.58` / `3.25 MiB` Day + `2.09 MiB` Night) | Low-glare warm linen (`#E4DFD5`) & sage-teal / Prussian starlight (`#131D2E`) & warm cabin lights |

### Preview

| 哈尔的移动城堡 (Light) | 龙猫 (Dark · 12fps Zero-Jitter) |
| :---: | :---: |
| ![Howl's Moving Castle animated wallpaper](assets/howl.webp) | ![My Neighbor Totoro animated wallpaper](assets/totoro.webp) |

| 千与千寻 · 汤屋夜 (Dark) | 千与千寻 · 海上列车 · 白昼 (Light · 12fps) |
| :---: | :---: |
| ![Spirited Away Bathhouse Night animated wallpaper](assets/chihiro-dark.webp) | ![Spirited Away Sea Train Light animated wallpaper](assets/sea-train-light-home.webp) |

| 千与千寻 · 海上列车 · 星夜 (Dark · 12fps) | 千与千寻 · 海上列车 · 白昼对话 (Readability-Lifted) |
| :---: | :---: |
| ![Spirited Away Sea Train Dark animated wallpaper](assets/sea-train-dark.webp) | ![Spirited Away Sea Train Light Chat animated wallpaper](assets/sea-train-light-chat.webp) |

### Installation

#### 1. Antigravity App (Desktop UI Theme Plugin)

Clone directly into your Antigravity global plugins directory:

```bash
git clone https://github.com/vladilena0/ghibli-theme.git ~/.gemini/config/plugins/ghibli
```

Then in Antigravity App:
1. Open **Plugins > Installed > Studio Ghibli Themes** and click **Apply** on any theme card under **Themes**, or
2. Switch anytime under **Settings > Appearance > Preset** (**`哈尔的移动城堡`**, **`龙猫`**, **`千与千寻 · 汤屋夜`**, or adaptive Light/Dark **`千与千寻 · 海上列车`**).

#### 2. Antigravity CLI (`agy` `v1.6.1+`)

Import directly inside `agy` using the official non-invasive `/theme import` command (`"paintScreen": false` by default to preserve terminal transparency):

```text
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/howl.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/totoro.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/chihiro-dark.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/sea-train-light.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/sea-train-dark.json
```

Optional adaptive Dark/Light pairing in `~/.gemini/antigravity-cli/settings.json`:

```json
{
  "colorScheme": "adaptive",
  "lightColorScheme": "千与千寻 · 海上列车（白昼）",
  "darkColorScheme": "千与千寻 · 海上列车（星夜）"
}
```

### Documentation & Credits

- [Design & Technical Specification](docs/theme-design.md) — Full token system, blended WCAG contrast verification, and jitter-free `12 fps` WebP pipeline.
- Palette foundations inspired by [danibram/ghibli-theme](https://github.com/danibram/ghibli-theme); visual artwork references Studio Ghibli's official public still gallery (`ghibli.jp/works/`, for personal non-commercial use).

---

## 简体中文

面向 **Google Antigravity App**（`v2.42.0+`）与 **Antigravity CLI（`agy` `v1.6.1+`）** 的**吉卜力动漫命名双端主题套装**。完全基于官方原生无侵染协议制作（**无客户端补丁、无常驻 MCP 进程**），全套通过 WCAG AA/AAA 实测叠图对比度校验，并附带 `1080p` `12 fps` 零抖动首尾无缝循环动态 WebP 壁纸。

### 包含主题（独立单模式 + 深浅自适应拆分）

| 主题预设名 | 模式 | 壁纸规格 | 配色氛围 |
| :--- | :---: | :--- | :--- |
| **`哈尔的移动城堡`** (`howl`) | 浅色 | 1080p 动态 WebP（`3.25 MiB`，无限无缝循环） | 低眩光暖画纸（`#EFE9DD`）+ 森林松绿 |
| **`龙猫`** (`totoro`) | 深色 | 1080p `12 fps` 零抖动动态 WebP（`3.75 MiB`，独处龙猫雨夜重制） | 雨夜深苔藓绿（`#1A251F`）+ 暖米字色 |
| **`千与千寻 · 汤屋夜`** (`chihiro-dark`) | 深色 | 1080p `16 fps` 动态 WebP（`3.26 MiB`，独立纯深色主题） | 汤屋暮紫夜空（`#1A1420`）+ 暖金灯火 |
| **`千与千寻 · 海上列车`** (`sea-train-light` / `sea-train-dark`) | 浅 / 深自适应 | 双模式 1080p `12 fps` 零抖动动态 WebP（白昼首页 `3.58 MiB` + 护眼对话 `3.25 MiB` / 星夜 `2.09 MiB`） | 低蓝光暖亚麻（`#E4DFD5`）× 松青 / 深靛星海（`#131D2E`）× 暖灯车厢 |

### 效果预览

| 哈尔的移动城堡（浅色） | 龙猫（深色 · 12fps 零抖动） |
| :---: | :---: |
| ![哈尔的移动城堡动态壁纸](assets/howl.webp) | ![龙猫动态壁纸](assets/totoro.webp) |

| 千与千寻 · 汤屋夜（深色） | 千与千寻 · 海上列车 · 白昼（浅色 · 12fps） |
| :---: | :---: |
| ![千与千寻汤屋夜动态壁纸](assets/chihiro-dark.webp) | ![千与千寻海上列车白昼动态壁纸](assets/sea-train-light-home.webp) |

| 千与千寻 · 海上列车 · 星夜（深色 · 12fps） | 千与千寻 · 海上列车 · 白昼对话（护眼抬暗部） |
| :---: | :---: |
| ![千与千寻海上列车星夜动态壁纸](assets/sea-train-dark.webp) | ![千与千寻海上列车白昼对话动态壁纸](assets/sea-train-light-chat.webp) |

### 安装方式

#### 1. Antigravity App（桌面端主题插件）

直接克隆到 Antigravity 全局插件目录：

```bash
git clone https://github.com/vladilena0/ghibli-theme.git ~/.gemini/config/plugins/ghibli
```

随后在 Antigravity App 中：
1. 打开 **Plugins > Installed > Studio Ghibli Themes**，在 **Themes** 下点击对应卡片的 **Apply**；或
2. 前往 **Settings > Appearance > Preset** 随时切换 **`哈尔的移动城堡`**、**`龙猫`**、**`千与千寻 · 汤屋夜`** 或深浅自动配对的 **`千与千寻 · 海上列车`**。

#### 2. Antigravity CLI（`agy` `v1.6.1+`）

在 `agy` 对话框内直接用官方命令无侵染导入（默认 `"paintScreen": false`，保留终端原生透明度）：

```text
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/howl.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/totoro.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/chihiro-dark.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/sea-train-light.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/sea-train-dark.json
```

如需跟随系统自动切换深浅色，可在 `~/.gemini/antigravity-cli/settings.json` 中配置：

```json
{
  "colorScheme": "adaptive",
  "lightColorScheme": "千与千寻 · 海上列车（白昼）",
  "darkColorScheme": "千与千寻 · 海上列车（星夜）"
}
```

### 设计文档与致谢

- [设计规范与色板明细（English）](docs/theme-design.md)
- 配色灵感源自开源项目 [danibram/ghibli-theme](https://github.com/danibram/ghibli-theme)；画面参考吉卜力工作室官网公开剧照库（`ghibli.jp/works/`，仅供个人非商用欣赏）。
