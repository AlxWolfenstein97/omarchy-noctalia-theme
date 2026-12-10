# Noctalia — Omarchy theme

A port of [Noctalia](https://github.com/noctalia-dev/noctalia-shell)'s own
built-in **Noctalia** dark palette to [Omarchy](https://omarchy.org/): a
moonlit indigo night, a pale moon-yellow accent, and soft pastel terminal
colors.

This one isn't part of the game theme pack. It's a thank-you. Before I came
back to Omarchy I ran Archinstall + Hyprland + Noctalia + Catppuccin, and
Noctalia's theming engine is where the itch to theme *everything* started
([Chroma](https://github.com/AlxWolfenstein97/chroma#readme) tells that story).
Chroma and the game theme READMEs have been crediting Noctalia for a while, so
it was time it got a theme of its own.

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

**The last wall** is the same OMARCHY wordmark wall Omarchy's own stock themes
ship as `omarchy.webp` (Catppuccin's, for example): Omarchy's `logo.svg` in
`accent`, centered on `background`, at the same size and position. It's here
for anyone who'd rather have plain colors that match the theme. It stays
completely still: no intro, no loop.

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

## Why Noctalia gets its own theme

Noctalia is a Quickshell desktop shell with a calm, cozy look: a sleepy owl on
a crescent moon, soft lavender and moon yellow on deep indigo. What hooked me
was its theming engine. One palette, a set of color roles, and templates that
carry it into terminals, GTK, Qt, btop, Firefox and more. That's the idea the
whole Oma* family is built on: give every app the theme's color data and let
it follow. Noctalia did it first and did it well.

Its engine goes a long way with templates alone. Noctalia has a Catppuccin
port, but its own palette grew on me anyway. Back in Omarchy 3.x the theming
was leaner, so I went to Noctalia 4.x. Its templates covered so much that I
could fill the leftover gaps with Catppuccin's official ports instead of
writing templates of my own. That's where I learned how GTK and Qt theming
really work. Noctalia ships barely any wallpapers and leans on a big set of
community color schemes instead, and that's how I found the official themes
and their per-app ports, and which apps each one covers.

When I came back with Omarchy 4.0.x, I started doing the same for whatever I
could. Rounds two and three came while the 4.5 and 4.6 release candidates
were on their way to stable. I'd react to what Omarchy changed and, while
waiting, take another look at all this. That's when it got crazy and I went
after more apps, like LibreOffice with
[OmaOffice](https://github.com/AlxWolfenstein97/omaoffice). Among Noctalia's
community color schemes I'd also noticed ports of themes that used to be
Omarchy-only, like Osaka Jade. So porting the other way round, Noctalia to
Omarchy, felt warranted.

If you want to try Noctalia preconfigured with Hyprland or niri, CachyOS ships
a good current 5.x as of writing. It didn't offer Hyprland with Noctalia when
I started, which is why I went with plain Arch.

So this theme takes Noctalia's colors as they are, puts its own wallpaper
first, and lets the plugins below spread them across the rest of the desktop.
If you like the look and want the real thing, go try
[Noctalia](https://docs.noctalia.dev/noctalia/getting-started/installation/)
itself.

## Extend further with plugins

This repo is **palette + assets** on purpose. Omarchy already
color-coordinates the shell, terminals and editor from `colors.toml`. The
plugins below push that as far as it can reasonably go. They're optional
extenders, not theme baggage: the theme works without them, and they work with
every theme, not just this one.

They don't depend on each other. Pick what you want, or run the lot.

### The big sweep

Omarchy 4.6 already themes Qt apps and icons itself. These plugins pick up the
places it still leaves on their defaults.

| Plugin | What it themes |
|--------|----------------|
| **[Chroma](https://github.com/AlxWolfenstein97/chroma)** | GTK3 / GTK4 / libadwaita apps (Qt is Omarchy's own) |
| **[OmaOBS](https://github.com/AlxWolfenstein97/omaobs)** | OBS Studio |
| **[OmaCursor](https://github.com/AlxWolfenstein97/omacursor)** | Mouse pointer (the login screen keeps Omarchy’s own) |
| **[OmaHud](https://github.com/AlxWolfenstein97/omahud)** | MangoHud colors, live in game |
| **[OmaOffice](https://github.com/AlxWolfenstein97/omaoffice)** | LibreOffice's page: paper, text, links and marks |
| **[OmaVT](https://github.com/AlxWolfenstein97/omavt)** | Virtual console / TTY palette |
| **[OmaBoot](https://github.com/AlxWolfenstein97/omaboot)** | Limine boot menu colors (Limine installs only) |

**Boom-in: one paste.** `--enable --yes` skips the per-plugin prompts, then
arm-all arms everything that's installed. Leave out any `plugin add` line you
don't want. Sudo may ask once.

```bash
omarchy plugin add https://github.com/AlxWolfenstein97/chroma.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaobs.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omacursor.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omahud.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaoffice.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omavt.git --enable --yes
# Limine installs only: older installs, BIOS machines, Intel Macs and some
# installs alongside Windows (`omarchy boot backend` tells you). A new UEFI
# install usually boots systemd-boot, which has no menu colors to theme:
# omarchy plugin add https://github.com/AlxWolfenstein97/omaboot.git --enable --yes
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh
```

**Boom-out: one paste.** Tears down every installed family plugin and drops
only the packages they recorded pulling.

```bash
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/wipe-all-family.sh
```

**Piece-meal:** each plugin's README has its own install and uninstall.

### Browser

- **[OmaWeb](https://github.com/AlxWolfenstein97/omaweb)**: reshapes the
  official Catppuccin userstyles bundle to the active theme and paints it with
  a small extension of its own. Theme switches repaint open tabs live. Works in
  Google Chrome, Chromium, Brave and Edge. Install steps are on its README.

### Shell

- **[OmaMenu](https://github.com/AlxWolfenstein97/omamenu)**: the stock menu,
  with highlighted rows that scroll far enough to read.

### Already solved elsewhere (gladly)

- **[Omacord](https://github.com/ASwenia/omacord)**: Vesktop / Vencord Discord
  follows Omarchy themes live, so chat matches the rest of the desktop.
- **[Steam Theme Sync](https://github.com/Lik1ch/omarchy-steam-theme-sync)**: the Steam client
  follows Omarchy themes live, so your game library matches the rest of the desktop.
- **[OMCP](https://github.com/btsouth/omarchy-omcp)**: MCP desktop bridge. It lets
  an AI agent switch themes, arrange windows and take screenshots, which is how
  this theme gets checked and shot.

Browse more on the [Omarchy Plugins](https://plugins.omarchy.org/) site.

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
