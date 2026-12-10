# Noctalia — Omarchy theme

A port of [Noctalia](https://github.com/noctalia-dev/noctalia-shell)'s own
built-in **Noctalia** dark palette to [Omarchy](https://omarchy.org/): a
moonlit indigo night, a pale moon-yellow accent, and soft pastel terminal
colors.

This one isn't part of the game theme pack. It's a thank-you. Before I came
back to Omarchy I ran Archinstall + Hyprland + Noctalia + Catppuccin, and
Noctalia's theming engine is where the itch to theme *everything* started
([Chroma](https://github.com/AlxWolfenstein97/chroma#readme) tells that story).
Every Oma* plugin has been crediting Noctalia for a while, so it was time it
got a theme of its own.

No Omarchy port of the Noctalia palette turned up, only a
[menu port](https://github.com/Misakait/noctalia-omarchy-menu) for running
Noctalia itself. **Not affiliated with or endorsed by the Noctalia project.**

<p align="center">
  <img src="logo.png" alt="Noctalia's logo: an owl on a crescent moon" width="240" />
</p>

![Desktop preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/AlxWolfenstein97/omarchy-noctalia-theme.git
# optional — About + screensaver ASCII for this theme (skippable; see Branding)
cp ~/.config/omarchy/themes/noctalia/about.txt ~/.config/omarchy/branding/about.txt
cp ~/.config/omarchy/themes/noctalia/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
```

That clones **and** applies the theme. Don't follow it with another
`omarchy theme set`, because a second set skips the first wallpaper.

Or clone into place (then you *do* need an explicit set):

```bash
git clone https://github.com/AlxWolfenstein97/omarchy-noctalia-theme.git ~/.config/omarchy/themes/noctalia
omarchy theme set "Noctalia"
```

Cycle wallpapers with `omarchy theme bg next`.

## Colors, straight from Noctalia

Every slot comes from Noctalia's built-in palette
(`src/theme/builtin_palettes.cpp`), value for value. Noctalia has no orange,
no brown and no step darker than its surface, so only those three are derived,
each by a stated rule rather than by eye.

| Omarchy slot | Noctalia role | Value |
|---|---|---|
| `accent` | `primary` | `#f7e9a8` |
| `background` | `surface` | `#15162e` |
| `lighter_background` | `surface_container` | `#20213d` |
| `darker_background` | `shadow` | `#0b0c1b` |
| `dark_background` | *derived:* midway from `surface` to `shadow` | `#101025` |
| `foreground` | `on_surface` | `#ece9f4` |
| `dark_foreground` | `on_surface_variant` | `#a5a7c6` |
| `light_foreground` / `bright_foreground` | terminal white / bright white | `#dbd9e8` / `#f5f1fa` |
| `selection` | terminal `selection_bg` | `#42476c` |
| `muted` | terminal bright black | `#8589ac` |
| red … magenta, `bright_*` | terminal normal / bright | as shipped |
| `orange` | *derived:* midpoint of terminal red and yellow | `#edb69d` |
| `brown` | *derived:* `orange` mixed half and half into `surface` | `#816665` |
| `icon_mark` | `secondary` (the owl's lavender) | `#b3b8ed` |
| Hyprland border | `primary` → `secondary`, moon to owl | gradient |
| Inactive border | `outline_variant` | `#3e4166` |
| Keyboard backlight | `primary` | `#f7e9a8` |

The thin gold curves in Noctalia's wallpaper sample as the same pale moon
yellow as `primary`, so the artwork doesn't hide an orange either.

## Backgrounds

| # | Wallpaper | Intro | Loop |
|---|---|---|---|
| 0 | Noctalia's own wallpaper: the owl on the moon | ✓ | glow: the moon and owl breathe softly |
| 1 | Full moon over a violet dusk | ✓ | |
| 2 | Crescent above lavender clouds | ✓ | |
| 3 | Crescent in a starfield | ✓ | |
| 4 | Milky Way over a quiet house | ✓ | |
| last | `omarchy.webp`: the OMARCHY wordmark in the theme's accent | none, on purpose | none, on purpose |

**The last wall** is the OMARCHY wordmark wall that Omarchy's own stock themes
ship as `omarchy.webp`: Omarchy's `logo.svg` in `accent`, centered on
`background`, at the same size and position. It's here for anyone who'd
rather have plain colors that match, the same way the boot splash, login and
shutdown screens now follow the theme. It stays completely still: no intro,
no loop.

**Intros and loops.** Each wallpaper has an intro in
`backgrounds/intros/<wallpaper-stem>.mp4` that rises out of the theme's
background color and settles on the exact still. Loops live in
`backgrounds/loops/`. They were made with a small scripted generator, same as
my game themes' clips. I'm mostly blind, so they look cool to me, but a
well-sighted person might fairly call them trash. If that's you: fork and
retune, swap in your own, or turn intros off with
`omarchy theme bg intro disable`.

## What's in the pack

| Asset | Role |
|-------|------|
| `colors.toml` | Palette (the real theme) |
| `keyboard.rgb` | Keyboard backlight color |
| `backgrounds/` | Wallpapers, intros, loops |
| `preview.png` | Theme switcher preview |
| `icon.txt` / `logo.txt` (+ `about.txt` / `screensaver.txt`) | About and screensaver **ASCII** branding |
| `icon.png` / `logo.png` | Noctalia's official logo, the owl on the moon, as images |

### Branding (About / screensaver)

**Optional.** About shows Noctalia's owl on its crescent moon. The screensaver
shows a **NOCTALIA** wordmark. Both are plain block characters, one per cell,
so About's sheen animation runs over the owl. Skip the `cp` lines if you
already have your own marks in `~/.config/omarchy/branding/`, or back those up
first.

## Extend further with plugins

This repo is **palette + assets**. Omarchy already colors the shell, terminals
and editor from `colors.toml`. The Oma* plugins push that further and work with
every theme, this one included. See
[Chroma](https://github.com/AlxWolfenstein97/chroma#readme) for the family and
the one-paste install.

## Credits / legal-ish

- **[Noctalia](https://github.com/noctalia-dev/noctalia-shell)** (MIT, © Noctalia
  Authors): the palette, the wallpaper (`assets/noctalia-wallpaper.png`) and the
  owl-and-moon logo (`assets/noctalia.svg`, and the same logo from
  assets.noctalia.dev that tops Noctalia's own README), which the About ASCII,
  `icon.png` and `logo.png` are drawn from. Its MIT notice is in `LICENSE.noctalia`.
- Photographs from Wallhaven: `48p2kk` (full moon, by poune), `zxolkj`
  (crescent clouds, by Philos), `zm9yry` (crescent stars), `0p8d2p` (Milky Way).
  The last two uploaders' accounts are deleted. If one is yours and you'd like
  credit or removal, open an issue.
- The Omarchy mark wall is Omarchy's own, drawn by `omarchy-theme-bg-generate`.

## License

See [LICENSE](LICENSE). Short version: do whatever you want with the theme;
Noctalia's pieces stay under Noctalia's MIT license.
