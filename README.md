# ![Kissa 喫茶](logo.svg)　喫茶　· /kissa/ · "KEE-sah"
WCAG AA+ accessible color schemes rooted in espresso.

<div align="center">
  <img src="assets/macchiato.png" width="49%" /> <img src="assets/latte.png" width="49%" />
</div>

## Quick Start

### Neovim

Using [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "rwendell/kissa",
  lazy = false,
  priority = 1000,
  config = function()
    require("kissa").setup({ variant = "auto" })
  end,
}
```

### OpenCode

Copy the theme into OpenCode's global themes directory, then pick `kissa` with
`/themes` or set it in `~/.config/opencode/cli.json`:

```sh
mkdir -p ~/.config/opencode/themes
cp extras/opencode/kissa.json ~/.config/opencode/themes/
```

```json title="~/.config/opencode/cli.json"
{
  "theme": { "name": "kissa", "mode": "system" }
}
```

The port uses OpenCode's native v2 theme format: Latte and Macchiato share one
semantic token tree, and each mode carries the full nine-step hue scales.

### Glance

Copy the matching theme block from `extras/glance/` into your Glance
configuration, or install both variants as presets:

- [`macchiato.yml`](extras/glance/macchiato.yml)
- [`latte.yml`](extras/glance/latte.yml)
- [`presets.yml`](extras/glance/presets.yml)

See [`extras/glance/README.md`](extras/glance/README.md) for details and the
palette mapping. For automatic light/dark switching, use the
[Theme Switcher](https://github.com/rwendell/glance-plugins/tree/main/plugins/theme-switcher)
plugin.

### KDE Plasma

Copy the color schemes and global themes into your user data directories:

```sh
mkdir -p ~/.local/share/color-schemes ~/.local/share/plasma/look-and-feel
cp extras/plasma/color-schemes/*.colors ~/.local/share/color-schemes/
cp -r extras/plasma/look-and-feel/rwendell.kissa.* ~/.local/share/plasma/look-and-feel/
```

Pick **Kissa Macchiato** or **Kissa Latte** under *System Settings → Colors*.
The **Kissa Macchiato Auto** and **Kissa Latte Auto** global themes are for
Plasma's automatic dark/light switching. They expect the Papirus icon theme and
Bibata cursors.

Keep the `.colors` filenames unchanged: Plasma uses the filename as the scheme
ID, and the global themes reference `KissaMacchiato` and `KissaLatte` by ID.

## Palette

| Color | Macchiato | Latte | Usage |
|-------|-----------|-------|-------|
| `bg` | ![#1F1C16](https://placehold.co/22x22/1F1C16/1F1C16) | ![#F5F4F0](https://placehold.co/22x22/F5F4F0/F5F4F0) | Background |
| `bg_alt` | ![#35322D](https://placehold.co/22x22/35322D/35322D) | ![#E8E7E3](https://placehold.co/22x22/E8E7E3/E8E7E3) | Statusline, gutters |
| `surface0` | ![#47443F](https://placehold.co/22x22/47443F/47443F) | ![#D5D2CB](https://placehold.co/22x22/D5D2CB/D5D2CB) | Selection, panels |
| `surface1` | ![#5D5B57](https://placehold.co/22x22/5D5B57/5D5B57) | ![#C5C0B8](https://placehold.co/22x22/C5C0B8/C5C0B8) | Cursor line, folds |
| `surface2` | ![#6D6B68](https://placehold.co/22x22/6D6B68/6D6B68) | ![#B5AFA6](https://placehold.co/22x22/B5AFA6/B5AFA6) | Dim surfaces |
| `fg` | ![#FAF0E6](https://placehold.co/22x22/FAF0E6/FAF0E6) | ![#1F1C16](https://placehold.co/22x22/1F1C16/1F1C16) | Primary text |
| `fg_dim` | ![#E8D5B7](https://placehold.co/22x22/E8D5B7/E8D5B7) | ![#6E6459](https://placehold.co/22x22/6E6459/6E6459) | Secondary text |
| `fg_muted` | ![#D4C4A8](https://placehold.co/22x22/D4C4A8/D4C4A8) | ![#746C62](https://placehold.co/22x22/746C62/746C62) | Tertiary text |
| `fg_subtle` | ![#B8A48C](https://placehold.co/22x22/B8A48C/B8A48C) | ![#91887D](https://placehold.co/22x22/91887D/91887D) | Comments |
| `red` | ![#E87777](https://placehold.co/22x22/E87777/E87777) | ![#9E3E3E](https://placehold.co/22x22/9E3E3E/9E3E3E) | Errors, deletes |
| `orange` | ![#DA9050](https://placehold.co/22x22/DA9050/DA9050) | ![#8F5D22](https://placehold.co/22x22/8F5D22/8F5D22) | Operators, numbers |
| `yellow` | ![#EAC67A](https://placehold.co/22x22/EAC67A/EAC67A) | ![#7D6820](https://placehold.co/22x22/7D6820/7D6820) | Labels, warnings, TODOs |
| `green` | ![#8CB870](https://placehold.co/22x22/8CB870/8CB870) | ![#387050](https://placehold.co/22x22/387050/387050) | Strings, diff-add |
| `teal` | ![#6AB8B0](https://placehold.co/22x22/6AB8B0/6AB8B0) | ![#287070](https://placehold.co/22x22/287070/287070) | Types, regex |
| `blue` | ![#7FA8D4](https://placehold.co/22x22/7FA8D4/7FA8D4) | ![#3468A8](https://placehold.co/22x22/3468A8/3468A8) | Functions, keywords, links |
| `purple` | ![#B094CC](https://placehold.co/22x22/B094CC/B094CC) | ![#6438A0](https://placehold.co/22x22/6438A0/6438A0) | Constants, statements |
| `pink` | ![#CC88AA](https://placehold.co/22x22/CC88AA/CC88AA) | ![#943A68](https://placehold.co/22x22/943A68/943A68) | Properties, preprocessor, macros |
| `diff_add_bg` | ![#2D3A28](https://placehold.co/22x22/2D3A28/2D3A28) | ![#D8ECD0](https://placehold.co/22x22/D8ECD0/D8ECD0) | Filled diff added lines |
| `diff_remove_bg` | ![#3A2222](https://placehold.co/22x22/3A2222/3A2222) | ![#ECD0D0](https://placehold.co/22x22/ECD0D0/ECD0D0) | Filled diff removed lines |

## Ports

| Format | Path |
|--------|------|
| Neovim | [`colors/`](colors/) |
| Ghostty | [`extras/ghostty/`](extras/ghostty/) |
| Kitty | [`extras/kitty/`](extras/kitty/) |
| Alacritty | [`extras/alacritty/`](extras/alacritty/) |
| WezTerm | [`extras/wezterm/`](extras/wezterm/) |
| Foot | [`extras/foot/`](extras/foot/) |
| iTerm2 | [`extras/iterm2/`](extras/iterm2/) |
| XResources | [`extras/xresources/`](extras/xresources/) |
| OpenCode | [`extras/opencode/`](extras/opencode/) |
| KDE Plasma | [`extras/plasma/`](extras/plasma/) |
| Glance | [`extras/glance/`](extras/glance/) |
| Ovis | [`extras/ovis/`](extras/ovis/) |
| Base16 | [`base16/`](base16/) |
| Palette TOML | [`palette/`](palette/) |


## Etymology

**Kissa** (喫茶) is Japanese for "coffee house" — specifically the *kissaten* (喫茶店), the quiet, craft-focused coffee shops that predate speciality cafes. 喫 (ki) means "to drink/savor" and 茶 (sa) means "tea" — though in practice it means the place where coffee is served with intention.
