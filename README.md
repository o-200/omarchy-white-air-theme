# omarchy-white-air-theme

A clean, modern, high-contrast light theme for **Omarchy Linux 4.5+**.

![White Air Theme Preview](preview.png)

## Installation

Run the following command in your terminal:

```bash
omarchy theme install https://github.com/o-200/omarchy-white-air-theme
```

Or switch directly if installed locally:

```bash
omarchy theme set white-air
```

## How it works

The theme follows the modern Omarchy theme spec: a single `colors.toml`
palette drives everything Omarchy generates on theme switch — Alacritty,
Ghostty, Kitty, Foot, btop, Chromium, Hyprland (window border gradients),
Neovim, Helix, VS Code, Obsidian, Pi, Claude, Hermes, and the entire
Omarchy shell (bar, menus, notifications, OSD, lock screen).

Crisp dark slate typography (`#1e293b`) on pure white (`#ffffff`) with a
sky-blue accent (`#0a64f5`) and a matching active-window border gradient.

Files that carry custom look-and-feel beyond the palette:

- `shell.bar.toml`, `shell.hyprland.toml`, `shell.controls.toml` —
  per-section shell overrides (translucent white bar, accent hover and
  focus states, gradient-aligned popup borders). Every other shell
  surface falls back to the values generated from `colors.toml`.
- `icons.theme` — `Yaru-blue` file-manager icons to match the accent.
- `unlock.png` + `preview-unlock.png` — Plymouth unlock screen logo in
  the accent color; listed under *Appearance → Unlock*.
- `backgrounds/` — wallpapers shipped with the theme.
