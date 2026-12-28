<div align="center">

# Hearthstride — 爐塔牧歌

A dark [Omarchy Linux](https://omarchy.org/) 4.6 theme built from a weathered teal and glowing amber pasture scene. It ships native `colors.toml` support, two wallpaper variants, a walk-in intro and animated loop, a standalone [Ghostty](https://ghostty.org/) theme, and a custom [Fastfetch](https://github.com/fastfetch-cli/fastfetch) pixel-art sprite.

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-E88B4D?style=flat-square&labelColor=111A19)](https://omarchy.org/)
[![Dark Mode](https://img.shields.io/badge/Mode-Dark-70B4B8?style=flat-square&labelColor=111A19)](#color-palette)
[![WCAG 2.1 AAA](https://img.shields.io/badge/WCAG%202.1-AAA%20text-8EB36C?style=flat-square&labelColor=111A19)](#color-palette)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Extra-6FA3D4?style=flat-square&labelColor=111A19)](#ghostty-theme)
[![Fastfetch Extra](https://img.shields.io/badge/Fastfetch-Extra-D9BA63?style=flat-square&labelColor=111A19)](#fastfetch-layout)
[![Walk-In Intro & Loop](https://img.shields.io/badge/Wallpaper-Walk--In%20%26%20Loop-D9715B?style=flat-square&labelColor=111A19)](#animated-intro-loop-and-wallpapers)
[![MIT License](https://img.shields.io/badge/License-MIT-8EA49E?style=flat-square&labelColor=111A19)](LICENSE)

</div>

![Hearthstride live desktop with Fastfetch, Neovim, and btop](screenshots/desktop-hero.png)

## Sector Four

By 1989, the county road past Sector Four belonged to the walkers. Two riveted boiler towers stand on three hydraulic legs above the spruce ridge. Their teal paint peels in the summer sun. Inside each steel belly, slatted furnace grates burn warm orange. The near tower vents steam from an upper pipe. The far tower wears faded yellow bands while small black birds circle its crown.

Nobody recalls who scheduled their rounds. Farmers kept mowing around the heavy footpads and strung power lines past the timber barn. Its corrugated iron roof rusted red years ago, yet the steel mast on the far hill still keeps its watch.

Every morning at nine, a small green utility robot leaves the road bend. It carries a dented steel bucket and a wire basket with wrenches on its back. The asphalt winds uphill toward the humming reactors. The robot walks up the lane, checks the intake valves, and heads home before the afternoon heat settles.

## Gallery

| Ghostty, Neovim, ANSI swatches, and btop | Tiled workflow with Omarchy menu and notification |
|---|---|
| ![Ghostty coding workspace](screenshots/ghostty-coding.png) | ![Tiled workflow with Omarchy menu](screenshots/workflow-tiled.png) |

### Animated intro, loop, and wallpapers

This theme includes two matching 2720x1530 wallpapers with paired motion clips:

- `backgrounds/01-hearthstride.jpeg` pairs with a walk-in intro (`backgrounds/intros/01-hearthstride.mp4`, 2560x1440, `24 fps`, `8 seconds`, no audio). The utility robot walks up the empty road into place. Then the intro hands off to an animated loop (`backgrounds/loops/01-hearthstride.mp4`, 2560x1440, `24 fps`, `8 seconds`, no audio). White steam drifts from the near vent pipe, furnace grates pulse softly, black birds glide between the towers, and the robot looks up from its planted stance.
- `backgrounds/02-hearthstride-no-robot.jpeg` omits the robot for a quiet pasture composition and pairs with a 60 fps Lanczos ease-out zoom intro (`backgrounds/intros/02-hearthstride-no-robot.mp4`, 2560x1440, `5 seconds`, no audio).

Press `Super + Ctrl + Space` or run `omarchy theme bg next` to switch between the two wallpapers. You can [toggle the animated wallpaper off or on](#toggle-the-animated-wallpaper-on-or-off) with one command.

![Hearthstride animated wallpaper loop preview](screenshots/loop-preview.webp)

### Palette card

![Hearthstride palette card](screenshots/palette.png)

## Toggle the animated wallpaper on or off

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

## Color palette

Every color comes from regional pixel samples of `backgrounds/01-hearthstride.jpeg` and stays balanced on `backgrounds/02-hearthstride-no-robot.jpeg`. The dark spruce-slate canvas (`#16201F`, `OKLCH L=0.234`) replaces flat black with the deep shadow tone of the conifer ridge and oxidized steel plating.

Body text reaches 12.97:1 on the canvas, which passes WCAG 2.1 AAA. Selected text reaches 9.15:1 on its oxidized teal selection wash (1.65:1 against the canvas). All six normal ANSI colors pass AA at 5.13:1 or higher, with a 40.9 degree minimum OKLCH hue separation. Top-bar accent (6.94:1) and muted icons (6.71:1) also pass AA on `dark_background`.

### Surfaces, ink, and borders

| Token | Use | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `background` | Main canvas | `#16201F` | `oklch(0.234 0.0144 188.6)` | 1.00:1 | 1.06:1 | Deep spruce shadow and teal steel |
| `lighter_background` | Cards and tooltips | `#1E2B2A` | `oklch(0.277 0.0178 190.3)` | 1.14:1 | 1.21:1 | Shaded riveted hull panel |
| `dark_background` | Top bar and Chromium frame | `#111A19` | `oklch(0.209 0.0133 187.7)` | 1.06:1 | 1.00:1 | Conifer canopy shadow (`#111E15`) |
| `darker_background` | Tracks and recessed wells | `#0C1312` | `oklch(0.179 0.0109 185.5)` | 1.13:1 | 1.06:1 | Deep undercarriage shadow |
| `selection` | Selected text and menu rows | `#2F4644` | `oklch(0.375 0.0288 189.2)` | 1.65:1 | 1.75:1 | Oxidized slate-teal hull shade |
| `selection_foreground` | Text on a selection | `#F0F5F1` | `oklch(0.965 0.0075 151.9)` | 15.10:1 | 16.06:1 | Bright cumulus cloud crest |
| `foreground` | Body text | `#DDE5DF` | `oklch(0.914 0.0117 153.7)` | 12.97:1 | 13.79:1 | Horizon haze and steam plume |
| `bright_foreground` | Strong text | `#EEF3EF` | `oklch(0.959 0.0075 151.9)` | 14.84:1 | 15.77:1 | Sunlit cloud highlight |
| `light_foreground` | Secondary text | `#C4D1CB` | `oklch(0.849 0.0163 166.6)` | 10.57:1 | 11.24:1 | Soft pale mist near horizon |
| `muted` | Comments and dim labels | `#8EA49E` | `oklch(0.700 0.0261 177.3)` | 6.31:1 | 6.71:1 | Weathered steel and asphalt mist |
| `accent` | Focus, cursor, and icons | `#E88B4D` | `oklch(0.724 0.1371 52.5)` | 6.53:1 | 6.94:1 | Slatted reactor furnace core (`#DD854E`) |
| active border, start | Focused window | `#E88B4D` | `oklch(0.724 0.1371 52.5)` | 6.53:1 | 6.94:1 | Glowing furnace amber |
| active border, end | Focused window | `#70B4B8` | `oklch(0.726 0.0691 200.5)` | 7.07:1 | 7.51:1 | Oxidized slate-teal hull |
| inactive border | Other windows | `#384E4B` | `oklch(0.405 0.0282 187.4)` | 1.91:1 | 2.03:1 | Dark oxidized tank seam |

### Semantic and ANSI 16 colors

| Slot | Name | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `0` | Black | `#1E2B2A` | `oklch(0.277 0.0178 190.3)` | 1.14:1 | 1.21:1 | Deep shaded hull panel |
| `1` | Red | `#D9715B` | `oklch(0.664 0.1351 33.2)` | 5.13:1 | 5.45:1 | Oxide-red hydraulic struts (`#A1756B`) |
| `2` | Green | `#8EB36C` | `oklch(0.722 0.1051 131.0)` | 6.99:1 | 7.43:1 | Sunlit meadow and olive robot (`#8F8E46`) |
| `3` | Yellow | `#D9BA63` | `oklch(0.798 0.1125 90.1)` | 8.85:1 | 9.41:1 | Far tower yellow warning band (`#E2DA9B`) |
| `4` | Blue | `#6FA3D4` | `oklch(0.698 0.0912 247.8)` | 6.24:1 | 6.63:1 | Summer zenith sky (`#66A3D5`) |
| `5` | Magenta | `#B484A8` | `oklch(0.672 0.0764 335.7)` | 5.40:1 | 5.74:1 | Warm rust and sky shadow mix |
| `6` | Cyan | `#70B4B8` | `oklch(0.726 0.0691 200.5)` | 7.07:1 | 7.51:1 | Oxidized slate-teal hull (`#55737A`) |
| `7` | White | `#C4D1CB` | `oklch(0.849 0.0163 166.6)` | 10.57:1 | 11.24:1 | Pale horizon cloud layer |
| `8` | Bright black | `#7D938D` | `oklch(0.642 0.0253 177.2)` | 5.10:1 | 5.42:1 | Weathered barn wood and asphalt |
| `9` | Bright red | `#E88B75` | `oklch(0.730 0.1187 34.2)` | 6.65:1 | 7.07:1 | Sunlit terracotta hydraulic joint |
| `10` | Bright green | `#A8CC83` | `oklch(0.801 0.1051 129.8)` | 9.23:1 | 9.81:1 | Sunlit pasture grass tips |
| `11` | Bright yellow | `#EAD07E` | `oklch(0.862 0.1060 92.4)` | 10.97:1 | 11.66:1 | Sunlit warning stripe highlight |
| `12` | Bright blue | `#8FBAE6` | `oklch(0.774 0.0783 249.4)` | 8.20:1 | 8.72:1 | Mid-sky pale summer blue |
| `13` | Bright magenta | `#CFA2C2` | `oklch(0.763 0.0680 337.0)` | 7.62:1 | 8.10:1 | Soft dusk-violet tint |
| `14` | Bright cyan | `#8FD0D4` | `oklch(0.815 0.0660 200.8)` | 9.63:1 | 10.24:1 | Sunlit teal boiler dome |
| `15` | Bright white | `#EEF3EF` | `oklch(0.959 0.0075 151.9)` | 14.84:1 | 15.77:1 | Bright cumulus peak (`#F2F3F4`) |
| `orange` | Orange | `#E88B4D` | `oklch(0.724 0.1371 52.5)` | 6.53:1 | 6.94:1 | Glowing furnace slats (`#F9C182`) |
| `brown` | Brown | `#B58B6D` | `oklch(0.669 0.0664 56.8)` | 5.46:1 | 5.80:1 | Rusted corrugated barn roof (`#966656`) |

## What this theme includes

A Marketplace install copies only the core theme files: `colors.toml`, `backgrounds/`, `backgrounds/intros/`, `backgrounds/loops/`, `preview.png`, `README.md`, and `LICENSE`. Hearthstride is complete from those core files because Omarchy generates every app config from `colors.toml` and ships zero executable root configs.

A direct Git install or clone also includes the color-only configs (`shell.toml`, `btop.theme`, `chromium.theme`) and the data-only `extras/` folder. All helper scripts and theme-set hooks live in [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras), and those scripts download any extra files missing after a Marketplace install.

| Path | Content |
|---|---|
| `colors.toml` | Core dark palette for Omarchy 4.6 (self-sufficient, zero denied root configs) |
| `shell.toml` | Omarchy Shell bar, launcher, menu, notification, tooltip, polkit, and lock colors |
| `btop.theme` | Matching spruce-slate, verdigris teal, and furnace-amber gradients for btop |
| `chromium.theme` | Browser frame color (`17,26,25`) matching `dark_background` |
| `backgrounds/01-hearthstride.jpeg` | Primary wallpaper with the walking utility robot, 2720x1530 |
| `backgrounds/02-hearthstride-no-robot.jpeg` | Alternate wallpaper without the robot, 2720x1530 |
| `backgrounds/intros/01-hearthstride.mp4` | Animated walk-in intro for the primary wallpaper, 2560x1440, 24 fps, 8 seconds |
| `backgrounds/intros/02-hearthstride-no-robot.mp4` | 60 fps ease-out zoom intro for the robot-free wallpaper, 2560x1440, 5 seconds |
| `backgrounds/loops/01-hearthstride.mp4` | Animated wallpaper loop, 2560x1440, 24 fps, 8 seconds |
| `preview.png` | Desktop hero preview for Omarchy Marketplace |
| `extras/ghostty/hearthstride` | Standalone Ghostty 16-color theme with 1:1 parity to `colors.toml` |
| `extras/fastfetch/` | Full and compact 36x32 pixel-art Fastfetch layouts (data files only) |
| `screenshots/` | Desktop hero, coding, tiled workflow, loop and zoom WebP previews, and palette card |

## Install

### Omarchy Linux 4.6

Install with the full Git URL from either the [Omarchy Theme Marketplace](https://themes.omarchy.org/) or a terminal:

```bash
omarchy theme install https://github.com/hexawulf/omarchy-hearthstride-theme
```

You can also open **Install > Style > Theme** in the Omarchy menu and paste the same URL. Omarchy applies the theme right away. To activate it later, run `omarchy theme set hearthstride`.

### Extras

Clone the helper scripts repository first:

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
```

Each install script supports `--dry-run` to preview actions before it edits any file.

#### Ghostty theme

Install the standalone Ghostty theme and theme-set hook:

```bash
./ghostty-theme.sh install hearthstride --dry-run
./ghostty-theme.sh install hearthstride
```

To use the Ghostty theme without Omarchy, clone this repository and copy `extras/ghostty/hearthstride` to `~/.config/ghostty/themes/hearthstride`:

```bash
git clone https://github.com/hexawulf/omarchy-hearthstride-theme
mkdir -p ~/.config/ghostty/themes
cp omarchy-hearthstride-theme/extras/ghostty/hearthstride ~/.config/ghostty/themes/hearthstride
```

Then add `theme = hearthstride` to `~/.config/ghostty/config`.

#### Fastfetch layout

The custom Fastfetch layout draws the teal reactor tower, white steam puff, orange furnace grate, terracotta legs, and utility robot in 36x32 pixel art. It needs a Nerd Font and a true-color terminal.

```bash
./fastfetch-theme.sh install hearthstride --dry-run
./fastfetch-theme.sh install hearthstride
```

For smaller terminals (61 columns by 18 rows), add `--compact`:

```bash
./fastfetch-theme.sh install hearthstride --compact
```

The script saves your existing layout as `default.jsonc` and restores it when you switch to another theme.

#### Animated intro and loop

Omarchy plays `backgrounds/intros/01-hearthstride.mp4` on login and theme switches, then hands off to `backgrounds/loops/01-hearthstride.mp4`. You do not need an install step. To render a 60 fps camera zoom intro instead, run:

```bash
./render-intro.sh hearthstride --res 3840x2160
```

To disable all Omarchy intros, run `omarchy theme bg intro disable`.

#### Remove the extras

```bash
./ghostty-theme.sh uninstall hearthstride
./fastfetch-theme.sh uninstall hearthstride
```

## Credits and license

Artwork: `Hearthstride / 爐塔牧歌` (`backgrounds/01-hearthstride.jpeg` and `backgrounds/02-hearthstride-no-robot.jpeg`).

Google Veo 3.1 generated the 1080p walk-in and loop motion clips from the artwork, composited onto native 2560x1440 Lanczos plates with optical-flow soft-landing and loop blending.

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`) for [Omarchy Linux](https://omarchy.org), [Ghostty](https://ghostty.org), and [Fastfetch](https://github.com/fastfetch-cli/fastfetch). Licensed under the [MIT License](LICENSE).
