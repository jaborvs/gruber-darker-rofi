# Gruber Darker for rofi

A [Gruber Darker](https://github.com/blazkowolf/gruber-darker.nvim) theme for the [rofi](https://github.com/davatorium/rofi) launcher. It is a flat, single-column list with square corners.

- The window uses the `#181818` background with a `#453d41` border.
- The prompt and the selected entry are yellow (`#ffdd33`) on `#282828`.

## Install

```sh
mkdir -p ~/.config/rofi/themes
curl -fsSL https://raw.githubusercontent.com/jaborvs/gruber-darker-rofi/main/gruber-darker.rasi \
  -o ~/.config/rofi/themes/gruber-darker.rasi
```

Then select it at the end of `~/.config/rofi/config.rasi`:

```
@theme "themes/gruber-darker.rasi"
```

Run `rofi -show drun` to see it.

## Related

- [gruber-darker-foot](https://github.com/jaborvs/gruber-darker-foot): the terminal.
- [gruber-darker-sway](https://github.com/jaborvs/gruber-darker-sway): window borders and the swaybar.
- [gruber-darker-waybar](https://github.com/jaborvs/gruber-darker-waybar): Waybar.
- [gruber-darker-mako](https://github.com/jaborvs/gruber-darker-mako): notifications.
- [gruber-darker-swaylock](https://github.com/jaborvs/gruber-darker-swaylock): the lock screen.
- [gruber-darker-omp](https://github.com/jaborvs/gruber-darker-omp): the omp coding agent.
- [gruber-minimal-obsidian](https://github.com/jaborvs/gruber-minimal-obsidian): a minimal Obsidian theme.
- [gruber-darker-minimal](https://github.com/jaborvs/gruber-darker-minimal): the zsh prompt.

## Credits

The palette comes from [blazkowolf/gruber-darker.nvim](https://github.com/blazkowolf/gruber-darker.nvim), based on the Emacs theme by Jason Blevins and its update by rexim. MIT licence.
