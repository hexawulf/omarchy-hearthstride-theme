<div align="center">

# Hearthstride — 爐塔牧歌

A light [Omarchy Linux](https://omarchy.org/) 4.6 theme built from a summer pasture with weathered teal towers and glowing furnaces. It ships native `colors.toml` support, two wallpaper variants, a walk-in intro and animated loop, a standalone [Ghostty](https://ghostty.org/) theme, and a custom [Fastfetch](https://github.com/fastfetch-cli/fastfetch) pixel-art sprite.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/hearthstride)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-96400F?style=flat-square&labelColor=1F2B29)](https://omarchy.org/)
[![Light Mode](https://img.shields.io/badge/Mode-Light-145861?style=flat-square&labelColor=1F2B29)](#color-palette)
[![WCAG 2.1 AAA](https://img.shields.io/badge/WCAG%202.1-AAA%20text-2D6D31?style=flat-square&labelColor=1F2B29)](#color-palette)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Extra-2357AE?style=flat-square&labelColor=1F2B29)](#ghostty-theme)
[![Fastfetch Extra](https://img.shields.io/badge/Fastfetch-Extra-6C4100?style=flat-square&labelColor=1F2B29)](#fastfetch-layout)
[![Walk-In Intro & Loop](https://img.shields.io/badge/Wallpaper-Walk--In%20%26%20Loop-842341?style=flat-square&labelColor=1F2B29)](#animated-intro-loop-and-wallpapers)
[![MIT License](https://img.shields.io/badge/License-MIT-4C5E59?style=flat-square&labelColor=1F2B29)](LICENSE)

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

The surfaces, ink, and accent come from pixels in `backgrounds/01-hearthstride.jpeg`. They also match `backgrounds/02-hearthstride-no-robot.jpeg`. The canvas (`#E4E8E2`, `OKLCH L=0.926`) is the color of the low clouds over the ridge. It keeps the daylight of the scene without the glare of pure white.

Body text reaches 11.80:1 on the canvas, which passes WCAG 2.1 AAA. Selected text reaches 10.77:1 on its pale teal selection wash (1.29:1 against the canvas). All six normal ANSI colors pass AA at 5.07:1 or higher, with a 46.8 degree minimum OKLCH hue separation. They also stay apart in simulated red-green color blindness. Top-bar accent (4.95:1) and muted icons (4.93:1) also pass AA on `dark_background`.

### Surfaces, ink, and borders

| Token | Use | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `background` | Main canvas | `#E4E8E2` | `oklch(0.926 0.0091 134.9)` | 1.00:1 | 1.13:1 | Low cloud over the ridge |
| `lighter_background` | Cards and tooltips | `#F1F4EF` | `oklch(0.963 0.0073 132.4)` | 1.12:1 | 1.26:1 | Bright cloud crest |
| `dark_background` | Top bar and Chromium frame | `#D5DCD6` | `oklch(0.887 0.0111 149.8)` | 1.13:1 | 1.00:1 | Shaded cloud base |
| `darker_background` | Tracks and recessed wells | `#C3CDC7` | `oklch(0.839 0.0137 159.9)` | 1.32:1 | 1.17:1 | Grey cloud shadow |
| `selection` | Selected text and menu rows | `#BFD0D2` | `oklch(0.845 0.0187 205.3)` | 1.29:1 | 1.14:1 | Pale haze on the horizon |
| `selection_foreground` | Text on a selection | `#141D1C` | `oklch(0.222 0.0132 187.8)` | 13.86:1 | 12.30:1 | Deep spruce shadow |
| `foreground` | Body text | `#1F2B29` | `oklch(0.277 0.0169 183.8)` | 11.80:1 | 10.47:1 | Shaded spruce branches |
| `bright_foreground` | Strong text | `#141D1C` | `oklch(0.222 0.0132 187.8)` | 13.86:1 | 12.30:1 | Deep spruce shadow |
| `light_foreground` | Secondary text | `#354643` | `oklch(0.378 0.0222 183.1)` | 8.03:1 | 7.13:1 | Spruce and shaded steel |
| `muted` | Comments and dim labels | `#4C5E59` | `oklch(0.465 0.0235 176.5)` | 5.55:1 | 4.93:1 | Weathered steel and asphalt |
| `accent` | Focus, cursor, and icons | `#96400F` | `oklch(0.480 0.1287 44.9)` | 5.58:1 | 4.95:1 | Rust beside the furnace grate |
| active border, start | Focused window | `#C8622A` | `oklch(0.610 0.1465 46.3)` | 3.23:1 | 2.87:1 | Furnace glow |
| active border, end | Focused window | `#3D878D` | `oklch(0.579 0.0736 202.5)` | 3.36:1 | 2.98:1 | Teal tower paint |
| inactive border | Other windows | `#A3B4AE` | `oklch(0.755 0.0207 172.6)` | 1.75:1 | 1.55:1 | Pale tower paint |

### Semantic and ANSI 16 colors

| Slot | Name | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `0` | Black | `#1F2B29` | `oklch(0.277 0.0169 183.8)` | 11.80:1 | 10.47:1 | Shaded spruce branches |
| `1` | Red | `#842341` | `oklch(0.419 0.1328 6.4)` | 7.37:1 | 6.54:1 | Deepened from the rust-red legs |
| `2` | Green | `#2D6D31` | `oklch(0.478 0.1132 144.7)` | 5.07:1 | 4.50:1 | Meadow grass in shade |
| `3` | Yellow | `#6C4100` | `oklch(0.417 0.0913 68.2)` | 7.08:1 | 6.28:1 | Dry grass in shade |
| `4` | Blue | `#2357AE` | `oklch(0.473 0.1499 260.2)` | 5.56:1 | 4.94:1 | Deepened from the summer sky |
| `5` | Magenta | `#742985` | `oklch(0.432 0.1579 319.7)` | 7.06:1 | 6.27:1 | Chosen for contrast, not sampled |
| `6` | Cyan | `#145861` | `oklch(0.424 0.0658 208.2)` | 6.52:1 | 5.79:1 | Shaded teal tower panel |
| `7` | White | `#D5DCD6` | `oklch(0.887 0.0111 149.8)` | 1.13:1 | 1.00:1 | Shaded cloud base |
| `8` | Bright black | `#4C5E59` | `oklch(0.465 0.0235 176.5)` | 5.55:1 | 4.93:1 | Weathered steel and asphalt |
| `9` | Bright red | `#A93C5C` | `oklch(0.518 0.1450 5.6)` | 4.86:1 | 4.31:1 | Lightened from the rust-red legs |
| `10` | Bright green | `#43874A` | `oklch(0.563 0.1153 146.0)` | 3.53:1 | 3.13:1 | Sunlit meadow grass |
| `11` | Bright yellow | `#8F5F0C` | `oklch(0.525 0.1075 73.4)` | 4.45:1 | 3.95:1 | Sunlit dry grass |
| `12` | Bright blue | `#4478CF` | `oklch(0.580 0.1453 260.1)` | 3.50:1 | 3.11:1 | Deepest sky blue |
| `13` | Bright magenta | `#9449A8` | `oklch(0.537 0.1603 318.8)` | 4.48:1 | 3.98:1 | Chosen for contrast, not sampled |
| `14` | Bright cyan | `#2F7986` | `oklch(0.536 0.0746 211.1)` | 4.03:1 | 3.58:1 | Teal tower paint |
| `15` | Bright white | `#F1F4EF` | `oklch(0.963 0.0073 132.4)` | 1.12:1 | 1.26:1 | Bright cloud crest |
| `orange` | Orange | `#96400F` | `oklch(0.480 0.1287 44.9)` | 5.58:1 | 4.95:1 | Rust beside the furnace grate |
| `brown` | Brown | `#7F5945` | `oklch(0.499 0.0590 48.7)` | 4.96:1 | 4.40:1 | Barn timber and rust |

## What this theme includes

A Marketplace install copies only the core theme files: `colors.toml`, `light.mode`, `backgrounds/`, `backgrounds/intros/`, `backgrounds/loops/`, `preview.png`, `README.md`, and `LICENSE`. Hearthstride is complete from those core files because Omarchy generates every app config from `colors.toml` and ships zero executable root configs.

A direct Git install or clone also includes the color-only configs (`shell.toml`, `btop.theme`, `chromium.theme`) and the data-only `extras/` folder. All helper scripts and theme-set hooks live in [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras), and those scripts download any extra files missing after a Marketplace install.

| Path | Content |
|---|---|
| `colors.toml` | Core light palette for Omarchy 4.6 (self-sufficient, zero denied root configs) |
| `light.mode` | Marker file that sets light mode |
| `shell.toml` | Omarchy Shell bar, launcher, menu, notification, tooltip, polkit, and lock colors |
| `btop.theme` | Matching cloud, tower teal, and furnace rust gradients for btop |
| `chromium.theme` | Browser frame color (`213,220,214`) matching `dark_background` |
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
