# Dotfiles

Chezmoi source for my Linux workstation configuration.

## Usage

```bash
chezmoi init https://github.com/textyre/dotfiles.git
chezmoi apply
```

`chezmoi init` prompts once for the color theme (`dracula` or `monochrome`).

## Layout

- `.chezmoi.toml.tmpl` generates the chezmoi configuration, including the theme choice.
- `.chezmoidata/` contains reusable template data (fonts, layout, themes, per-app settings).
- `dot_config/` maps to `~/.config/`.
- `dot_local/` maps to `~/.local/`, including executable helpers and wallpapers.
- `.chezmoiscripts/` contains post-apply scripts.
- `.chezmoiignore` excludes repository-only content.

## Inspection

```bash
chezmoi status
chezmoi diff
chezmoi data
```
