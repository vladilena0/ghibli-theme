# Studio Ghibli Themes for Google Antigravity

[English](#english) | [简体中文](#简体中文)

---

## English

A collection of anime-named, official non-invasive **Studio Ghibli** themes for both **Google Antigravity App** (`v2.42.0+`) and **Antigravity CLI (`agy` `v1.6.1+`)** — zero client patching, zero background MCP processes, WCAG AA/AAA verified palettes, and 1080p seamless looping animated WebP wallpapers.

### Included Themes

| Theme Name | Mode | Wallpaper | Palette Vibe |
| :--- | :---: | :--- | :--- |
| **哈尔的移动城堡** (*Howl's Moving Castle*) | Light | 1080p animated WebP (`3.25 MiB`, `loop=0`) | Low-glare warm parchment (`#EFE9DD`) & forest sage |
| **龙猫** (*My Neighbor Totoro*) | Dark | 1080p 60s narrative WebP (`3.78 MiB`, `loop=0`, 0–10s umbrella eye-contact + 10s blink cycle) | Deep rainy moss forest (`#1A251F`) & warm cream |
| **千与千寻** (*Spirited Away — Sea Train*) | Light | 1080p feathered WebP (`149 KiB`, auto-paired) | Soft twilight lavender mist (`#E7E3EE`) & plum rose |
| **千与千寻** (*Spirited Away — Bathhouse Night*) | Dark | 1080p animated WebP (`3.26 MiB`, `loop=0`) | Midnight Aburaya plum (`#1A1420`) & lantern gold |

### Preview

| 哈尔的移动城堡 (Light) | 龙猫 (Dark) |
| :---: | :---: |
| ![Howl's Moving Castle animated wallpaper](assets/howl.webp) | ![My Neighbor Totoro animated wallpaper](assets/totoro.webp) |

| 千与千寻 · 海上列车 (Light) | 千与千寻 · 汤屋夜 (Dark) |
| :---: | :---: |
| ![Spirited Away Sea Train wallpaper](assets/chihiro-light.webp) | ![Spirited Away Bathhouse Night animated wallpaper](assets/chihiro-dark.webp) |

### Installation

#### 1. Antigravity App (Desktop UI Theme Plugin)

Clone directly into your Antigravity global plugins directory:

```bash
git clone https://github.com/vladilena0/ghibli-theme.git ~/.gemini/config/plugins/ghibli
```

Then in Antigravity App:
1. Open **Plugins > Installed > Studio Ghibli Themes** and click **Apply** on any theme card under **Themes**, or
2. Switch anytime under **Settings > Appearance > Preset** (**`哈尔的移动城堡`**, **`龙猫`**, or Light/Dark paired **`千与千寻`**).

#### 2. Antigravity CLI (`agy` `v1.6.1+`)

Import directly inside `agy` using the official non-invasive `/theme import` command (`"paintScreen": false` by default to preserve terminal transparency):

```text
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/howl.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/totoro.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/chihiro-light.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/chihiro-dark.json
```

Optional adaptive Dark/Light pairing in `~/.gemini/antigravity-cli/settings.json`:

```json
{
  "colorScheme": "adaptive",
  "lightColorScheme": "哈尔的移动城堡",
  "darkColorScheme": "龙猫"
}
```

### Documentation & Credits

- [Design & Technical Specification](docs/theme-design.md) — Full token system, WCAG contrast verification, and seamless WebP pipeline.
- Palette foundations inspired by [danibram/ghibli-theme](https://github.com/danibram/ghibli-theme); visual artwork references Studio Ghibli's official public still gallery (`ghibli.jp/works/`, for personal non-commercial use).

---

## 简体中文

面向 **Google Antigravity App**（`v2.42.0+`）与 **Antigravity CLI（`agy` `v1.6.1+`）** 的**吉卜力动漫命名双端主题套装**。完全基于官方原生无侵染协议制作（**无客户端补丁、无常驻 MCP 进程**），全套通过 WCAG AA/AAA 对比度校验，并附带 `1080p` 首尾无缝循环动态 WebP 壁纸。

### 包含主题（按动漫作品名编号）

| 主题预设名 | 模式 | 壁纸规格 | 配色氛围 |
| :--- | :---: | :--- | :--- |
| **`哈尔的移动城堡`** (`howl`) | 浅色 | 1080p 动态 WebP（`3.25 MiB`，无限无缝循环） | 低眩光暖画纸（`#EFE9DD`）+ 森林松绿 |
| **`龙猫`** (`totoro`) | 深色 | 1080p 60 秒叙事动态 WebP（`3.78 MiB`，首尾锁定循环：前 10 秒抬伞对视 + 常态每 10 秒眨眼） | 雨夜深苔藓绿（`#1A251F`）+ 暖米字色 |
| **`千与千寻`**（浅色 · 海上列车） | 浅色 | 1080p 羽化高清 WebP（与汤屋夜自动深浅配对） | 黄昏雾紫云海（`#E7E3EE`）+ 柔梅红点缀 |
| **`千与千寻`**（深色 · 汤屋夜） | 深色 | 1080p 动态 WebP（`3.26 MiB`，无限无缝循环） | 汤屋暮紫夜空（`#1A1420`）+ 暖金灯火 |

### 效果预览

| 哈尔的移动城堡（浅色） | 龙猫（深色） |
| :---: | :---: |
| ![哈尔的移动城堡动态壁纸](assets/howl.webp) | ![龙猫动态壁纸](assets/totoro.webp) |

| 千与千寻 · 海上列车（浅色） | 千与千寻 · 汤屋夜（深色） |
| :---: | :---: |
| ![千与千寻海上列车壁纸](assets/chihiro-light.webp) | ![千与千寻汤屋夜动态壁纸](assets/chihiro-dark.webp) |

### 安装方式

#### 1. Antigravity App（桌面端主题插件）

直接克隆到 Antigravity 全局插件目录：

```bash
git clone https://github.com/vladilena0/ghibli-theme.git ~/.gemini/config/plugins/ghibli
```

随后在 Antigravity App 中：
1. 打开 **Plugins > Installed > Studio Ghibli Themes**，在 **Themes** 下点击对应卡片的 **Apply**；或
2. 前往 **Settings > Appearance > Preset** 随时切换 **`哈尔的移动城堡`**、**`龙猫`** 或深浅自动配对的 **`千与千寻`**。

#### 2. Antigravity CLI（`agy` `v1.6.1+`）

在 `agy` 对话框内直接用官方命令无侵染导入（默认 `"paintScreen": false`，保留终端原生透明度）：

```text
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/howl.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/totoro.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/chihiro-light.json
/theme import https://github.com/vladilena0/ghibli-theme/blob/main/cli-themes/chihiro-dark.json
```

如需跟随系统自动切换深浅色，可在 `~/.gemini/antigravity-cli/settings.json` 中配置（也可把浅/深分别绑为 `千与千寻 · 海上列车` 与 `千与千寻 · 汤屋夜`）：

```json
{
  "colorScheme": "adaptive",
  "lightColorScheme": "哈尔的移动城堡",
  "darkColorScheme": "龙猫"
}
```

### 设计文档与致谢

- [设计规范与色板明细（English）](docs/theme-design.md)
- 配色灵感源自开源项目 [danibram/ghibli-theme](https://github.com/danibram/ghibli-theme)；画面参考吉卜力工作室官网公开剧照库（`ghibli.jp/works/`，仅供个人非商用欣赏）。
