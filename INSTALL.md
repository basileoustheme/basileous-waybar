### [Waybar](https://github.com/Alexays/Waybar)

#### Install manually

1. Download the repository as a zip, or clone it:

   ```sh
   git clone https://github.com/afterdamage/basileous-waybar.git
   cd basileous-waybar
   ```

2. Back up your current stylesheet, if you have one:

   ```sh
   cp ~/.config/waybar/style.css ~/.config/waybar/style.css.bak
   ```

3. Copy the stylesheet and the palette you want. The palette must be named `basileous.css` and sit next to `style.css`:

   ```sh
   mkdir -p ~/.config/waybar
   cp style.css ~/.config/waybar/style.css

   # Basileous Dark
   cp themes/basileous-dark.css ~/.config/waybar/basileous.css

   # …or Basileous Light
   cp themes/basileous-light.css ~/.config/waybar/basileous.css
   ```

4. Optional: start from the example config, which uses every coloured module. It's written for Hyprland. On Sway, Niri or River, change the `hyprland/*` modules to match your compositor.

   ```sh
   cp example/config.jsonc ~/.config/waybar/config.jsonc
   ```

5. Restart Waybar:

   ```sh
   pkill waybar && waybar &
   ```

#### Switching between Dark and Light

Only `basileous.css` changes between the two. If you keep both palettes in your config folder, switching is a single symlink:

```sh
cp themes/basileous-*.css ~/.config/waybar/
ln -sf basileous-light.css ~/.config/waybar/basileous.css   # or basileous-dark.css
pkill -SIGUSR2 waybar                                       # reload the style
```

#### Fonts

The theme uses **JetBrainsMono Nerd Font** for text and icons, and falls back to JetBrains Mono, then to any monospace font. Without a Nerd Font, the icons in the example config won't show. To use another font, change `font-family` in the `*` rule at the top of `style.css`.

#### Omarchy

Omarchy's own Waybar stylesheet only reads `foreground` and `background` from the active theme. Copy the matching file into your Omarchy theme folder:

```sh
cp omarchy/basileous-dark/waybar.css ~/.config/omarchy/themes/basileous-dark/waybar.css
cp omarchy/basileous-light/waybar.css ~/.config/omarchy/themes/basileous-light/waybar.css
```

For the full Basileous look on Omarchy, with coloured modules, oxblood workspaces and sharp separators, use the manual install above instead.
