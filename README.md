# Basileous for Alacritty

Dark and light [Basileous](https://basileous.com) colour themes for the [Alacritty](https://alacritty.org) terminal.

## Install

```sh
git clone https://github.com/afterdamage/basileous-alacritty /tmp/basileous-alacritty
mkdir -p ~/.config/alacritty/themes
cp /tmp/basileous-alacritty/themes/*.toml ~/.config/alacritty/themes/
```

Then add the import to `~/.config/alacritty/alacritty.toml` (create the file if it doesn't exist):

```toml
[general]
import = ["~/.config/alacritty/themes/basileous_dark.toml"]
```

Use `basileous_light.toml` for the light theme. Alacritty reloads the config automatically when the file is saved.

On Alacritty 0.13, `import` goes at the top level of the file instead of under `[general]`:

```toml
import = ["~/.config/alacritty/themes/basileous_dark.toml"]
```

## Palette

| Name      | Dark      | Light     |
|-----------|-----------|-----------|
| Stain (background) | `#150c0d` | `#f8f3f3` |
| Foreground | `#eee6e8` | `#1c1415` |
| Oxblood (selection) | `#3f1820` | `#f2d0d6` |
| Blood     | `#ff4d6d` | `#d6234a` |
| Absinthe  | `#a6f26b` | `#3f7d08` |
| Gold      | `#ffd166` | `#946500` |
| Sapphire  | `#6cb6ff` | `#1c66cc` |
| Rose      | `#ff6ac1` | `#c2288a` |
| Glacier   | `#4de8e0` | `#087a75` |
| Amethyst  | `#b48cff` | `#7c4ddb` |

## License

[MIT](LICENSE)
