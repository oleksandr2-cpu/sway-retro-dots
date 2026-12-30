# sway-retro-dots

Retro 1990s (Win95-ish) dotfiles for a Sway/SwayFX setup.

## Includes

- **waybar** — bottom bar with beveled Win95-style blocks, `START` button, workspace buttons, clock/volume/mem/date modules
- **alacritty** — green phosphor CRT-style terminal theme (grey background, block cursor)
- **wofi** — Win95-style Start-menu launcher (bottom-left, blue sidebar, navy selection)
- **anyrun** — previous retro launcher styling (kept for reference)

## Notes

- Waybar config uses `sway/workspaces` and custom modules (`custom/mem`, `custom/date`).
- Alacritty is configured to launch `bash`.
- Wofi is styled as a Win95 Start menu and positioned above the bottom bar.

## Install

Copy the folders into your `~/.config/`:

```sh
cp -r waybar alacritty wofi ~/.config/
```
