# sway-retro-dots

Retro 1990s (Win95-ish) dotfiles for a Sway/SwayFX setup.

## Includes

- **waybar** — bottom bar with beveled Win95-style blocks, `START` button, workspace buttons, clock/volume/mem/date modules
- **alacritty** — green phosphor CRT-style terminal theme (grey background, block cursor)
- **anyrun** — retro launcher styling (beveled window, navy selection, icons hidden)

## Notes

- Waybar config uses `sway/workspaces` and custom modules (`custom/mem`, `custom/date`).
- Alacritty is configured to launch `bash`.
- Anyrun style is in `~/.config/anyrun/style.css`.

## Install

Copy the folders into your `~/.config/`:

```sh
cp -r waybar alacritty anyrun ~/.config/
```
