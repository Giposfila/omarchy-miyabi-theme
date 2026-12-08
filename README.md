# Miyabi

A dark Omarchy theme inspired by Hoshimi Miyabi from Zenless Zone Zero. Midnight
steel surfaces, icy cyan accents, pale text, and crimson highlights complement
the six included wallpapers. Terminal colors remain distinct for different kinds
of output.

![Miyabi desktop preview](miyabi.webp)

The screenshot shows Miyabi in a real desktop session with Neovim and btop.
Window arrangement and transparency settings are personal desktop customizations
and are not installed by this theme.

## Install

```bash
omarchy theme install https://github.com/Giposfila/omarchy-miyabi-theme.git
```

Omarchy installs and applies the theme as `miyabi`.

## Install locally

From this repository directory, register the checkout as a user theme:

```bash
mkdir -p "$HOME/.config/omarchy/themes"
ln -s "$PWD" "$HOME/.config/omarchy/themes/miyabi"
omarchy theme set miyabi
```

The symlink command expects `miyabi` to be unused. After editing the palette,
apply `omarchy theme set miyabi` again. Cycle the included wallpapers with:

```bash
omarchy theme bg next
```

## Theme format

`colors.toml` defines the palette; Omarchy's built-in templates generate terminal,
editor, shell, browser, and other application configs. `icons.theme` selects
Yaru-blue. The active border uses a cyan-to-blue gradient.

| Role | Color |
| --- | --- |
| Background | `#0b1118` |
| Raised surface | `#172630` |
| Accent | `#70cfe0` |
| Border gradient end | `#567eac` |
| Text | `#d8e5e9` |
| Selection | `#254758` |

## Wallpapers

![Miyabi in warm light](backgrounds/03f158b2de511a172f3dfb9e85aa0a75_3843692159925037117_upscayl_2x_upscayl-standard-4x.png)

![Miyabi with sword](backgrounds/1097189527978676149.png)

![Miyabi with icy blue highlights](backgrounds/Miyabi%20%28Zenless%20Zone%20Zero%29_upscayl_3x_upscayl-standard-4x.png)

![Miyabi in blue light](backgrounds/Miyabi_upscayl_2x_upscayl-standard-4x.png)

![Miyabi in a snowy scene](backgrounds/a_black_and_white_swirly_pattern.jpg)

![Monochrome Miyabi](backgrounds/%D0%91%D0%B5%D0%B7%20%D0%B8%D0%BC%D0%B5%D0%BD%D0%B8.jpg)

## Wallpaper credits

The supplied images retain their original filenames. The image named
`Miyabi_upscayl_2x_upscayl-standard-4x.png` was rotated to landscape orientation.
Artist information and redistribution licenses were not supplied. Wallpaper rights
remain with their respective owners; the MIT license applies to the theme
configuration and documentation only and excludes `backgrounds/`. Zenless Zone
Zero and Miyabi belong to their respective owners.
