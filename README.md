# Basileous for [Waybar](https://github.com/Alexays/Waybar)

> Sharp edges, oxblood and blood-red: a dark and a light theme for Waybar.

![Basileous Dark](./screenshots/basileous-dark.png)
![Basileous Light](./screenshots/basileous-light.png)

## Install

All instructions can be found in [INSTALL.md](./INSTALL.md).

## What's inside

| Path | What it is |
| --- | --- |
| `style.css` | The stylesheet. Imports its colours from `basileous.css`. |
| `themes/basileous-dark.css` | Basileous Dark palette (`@define-color`) |
| `themes/basileous-light.css` | Basileous Light palette (`@define-color`) |
| `omarchy/` | Minimal `waybar.css` files for Omarchy themes |
| `example/config.jsonc` | Example Hyprland config that shows every coloured module |

The stylesheet covers workspaces (Hyprland, Sway, Niri, River tags), the window title, taskbar, clock, CPU, memory, disk, temperature, backlight, network, Bluetooth, PulseAudio and WirePlumber, MPRIS, battery, tray, idle inhibitor, power profiles, privacy indicators, tooltips and tray menus.

Every module colour comes from a palette name, so you can use the same names in your own rules:

```css
#custom-weather {
  color: @glacier;
}
```

## Palette

| Name | Dark | Light |
| --- | --- | --- |
| background (stain) | `#150c0d` | `#f8f3f3` |
| foreground | `#eee6e8` | `#1c1415` |
| selection (oxblood) | `#3f1820` | `#f2d0d6` |
| accent | `#ff4d6d` | `#d6234a` |
| muted | `#958a8c` | `#6f6466` |
| red (blood) | `#ff4d6d` | `#d6234a` |
| yellow (gold) | `#ffd166` | `#946500` |
| orange (ember) | `#ff8a4c` | `#b84a0a` |
| green (absinthe) | `#a6f26b` | `#3f7d08` |
| cyan (glacier) | `#4de8e0` | `#087a75` |
| blue (sapphire) | `#6cb6ff` | `#1c66cc` |
| magenta (rose) | `#ff6ac1` | `#c2288a` |
| bright blue (amethyst) | `#b48cff` | `#7c4ddb` |

The full palette, including the dark, darker, lighter and bright variants, is in the files under `themes/`.

## More Basileous

Basileous is a line of themes for many apps: Firefox, Chrome, VS Code, Zed, Neovim, Ghostty, Alacritty, Konsole, KDE Plasma, btop, Claude Code and more. See [basileous.com](https://basileous.com).

## License

[MIT License](./LICENSE)
