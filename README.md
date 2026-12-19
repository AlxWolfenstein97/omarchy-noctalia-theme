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

Open the Omarchy menu, pick **Install > Style >
Theme** and paste this address:

```
https://github.com/AlxWolfenstein97/omarchy-noctalia-theme
```

Or paste this into a terminal:

```bash
omarchy theme install https://github.com/AlxWolfenstein97/omarchy-noctalia-theme.git
```

Either way the theme is switched on straight away. Don't run
`omarchy theme set` after it: a second switch skips the first wallpaper.

Coming back to it later? Pick **Noctalia** in **Appearance > Theme**.

## Wallpapers

6 wallpapers come with the theme. Flip through them with
**Appearance > Background**, or `omarchy theme bg next`.

| # | Wallpaper | Intro | Loop |
|---|---|---|---|
| 0 | Noctalia's own wallpaper: the owl on the moon | ✓ | glow: the moon and owl breathe softly |
| 1 | Full moon over a violet dusk | ✓ | |
| 2 | Crescent above lavender clouds | ✓ | |
| 3 | Crescent in a starfield | ✓ | |
| 4 | Milky Way over a quiet house | ✓ | |
| last | `omarchy.webp`: the OMARCHY wordmark in the theme's accent | none, on purpose | none, on purpose |

Each wallpaper starts with a short intro clip that rises out of the theme's
colors and settles on the picture, and the first one also has a slow loop.
They were made with a small scripted generator. I'm mostly blind, so they look
cool to me, but a well-sighted person might fairly call them trash. If that's
you: swap in your own, or turn intros off with
`omarchy theme bg intro disable`.

**The last wall** is the same OMARCHY wordmark wall Omarchy's own stock themes
ship as `omarchy.webp` (Catppuccin's, for example): Omarchy's `logo.svg` in
`accent`, centered on `background`, at the same size and position. It's here
for anyone who'd rather have plain colors that match the theme. It stays
completely still: no intro, no loop.

## There's more

Everything above is Omarchy's own way of applying a theme. These extras go further, and each is optional.

<details>
<summary><strong>Make the rest of the desktop match</strong> (my plugins, for every theme)</summary>

The theme already colors everything Omarchy themes. These plugins of mine
carry the same colors further, and they work with every theme, not just this
one. They're optional and don't need each other: pick what you want.

| Plugin | What it themes |
|--------|----------------|
| **[Chroma](https://github.com/AlxWolfenstein97/chroma)** | GTK apps: Papers, GNOME Disks, BleachBit, LibreOffice's toolbars |
| **[OmaOffice](https://github.com/AlxWolfenstein97/omaoffice)** | LibreOffice's page: paper, text, links and marks |
| **[OmaWeb](https://github.com/AlxWolfenstein97/omaweb)** | Websites, in Google Chrome, Chromium, Brave and Edge |
| **[OmaSteam](https://github.com/AlxWolfenstein97/omasteam)** | Steam, and with OmaWeb its store and community pages (install Steam first) |
| **[OmaChat](https://github.com/AlxWolfenstein97/omachat)** | Discord: Vesktop and other clients, and with OmaWeb the web app |
| **[OmaCursor](https://github.com/AlxWolfenstein97/omacursor)** | The mouse pointer |
| **[OmaOBS](https://github.com/AlxWolfenstein97/omaobs)** | OBS Studio (install OBS first) |
| **[OmaHud](https://github.com/AlxWolfenstein97/omahud)** | MangoHud's in-game overlay (install Gaming Tools first) |
| **[OmaVT](https://github.com/AlxWolfenstein97/omavt)** | The text console |
| **[OmaBoot](https://github.com/AlxWolfenstein97/omaboot)** | The Limine boot menu (Limine machines only) |

[OmaMenu](https://github.com/AlxWolfenstein97/omamenu) isn't about colors: it makes long names in the menu
scroll so you can read them.

**All of them at once.** Leave out any line you don't want. `--yes` skips the
questions, and your password may be asked once:

```bash
omarchy plugin add https://github.com/AlxWolfenstein97/chroma.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaoffice.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omacursor.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omaobs.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omahud.git --enable --yes
omarchy plugin add https://github.com/AlxWolfenstein97/omavt.git --enable --yes
# Limine machines only: older installs, BIOS machines, Intel Macs and some
# installs alongside Windows (`omarchy boot backend` tells you). A new UEFI
# install usually boots systemd-boot, which has no menu colors to theme:
# omarchy plugin add https://github.com/AlxWolfenstein97/omaboot.git --enable --yes
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh
# My way, uncomment what you want. Root GTK apps (sudo bleachbit) follow
# live too, instead of the line above (the trade is in Chroma's README):
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/arm-all-family.sh --with-root
# Open GTK4 windows repaint live: SaneAspect's gtk4-live-css, built here
# for your channel's gtk4 and rebuilt by updates (a few minutes; Chroma's README):
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/bin/chroma-gtk4-live on
# Websites:
omarchy plugin add https://github.com/AlxWolfenstein97/omaweb.git --enable --yes
~/.config/omarchy/plugins/io.github.alxwolfenstein97.omaweb/install.sh --yes
# Steam: install it first from the Omarchy menu (Install > Gaming > Steam),
# then uncomment (OmaSteam's README has the rest):
# omarchy plugin add https://github.com/AlxWolfenstein97/omasteam.git --enable --yes
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.omasteam/install.sh --yes
# Discord: the web app Omarchy ships, or the client you pick in OmaChat's README:
# omarchy plugin add https://github.com/AlxWolfenstein97/omachat.git --enable --yes
# ~/.config/omarchy/plugins/io.github.alxwolfenstein97.omachat/install.sh --yes
```

**All of them gone again**, with only the packages they installed removed:

```bash
~/.config/omarchy/plugins/io.github.alxwolfenstein97.chroma/tools/wipe-all-family.sh
~/.config/omarchy/plugins/io.github.alxwolfenstein97.omaweb/uninstall.sh --yes
```

Each plugin's README covers installing and removing it on its own.

Someone else's plugin, gladly:

- **[OMCP](https://github.com/btsouth/omarchy-omcp):** an MCP desktop bridge
  that lets an AI agent switch themes, arrange windows and take screenshots,
  which is how this theme gets checked and shot.

Browse more on the [Omarchy plugin marketplace](https://plugins.omarchy.org/),
or see [just mine](https://plugins.omarchy.org/?author=AlxWolfenstein97#catalog), hearts and all.

</details>

<details>
<summary><strong>This theme's About and screensaver art</strong></summary>

Omarchy's About screen and screensaver can show this theme's own text art. To
use it, paste:

```bash
cp ~/.config/omarchy/themes/noctalia/about.txt ~/.config/omarchy/branding/about.txt
cp ~/.config/omarchy/themes/noctalia/screensaver.txt ~/.config/omarchy/branding/screensaver.txt
```

Skip this if you already have your own art in `~/.config/omarchy/branding/`,
or back it up first: that folder is really meant for *your* marks, and
there's no need to bring mine. Run the two lines again whenever you come back
to this theme. You can also change the text by hand in **Appearance >
Branding > About** (or **Screensaver**) **> Edit Text**.

The `logo.png` and `icon.png` files are the same marks as pictures, for this
page and for **Set From Image**. In my experience Omarchy's picture-to-text
step is a bit finicky with color and boxes, so the text files are the good
path.

</details>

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

## My other themes

All from games: [Asphalt Legends](https://github.com/AlxWolfenstein97/omarchy-asphalt-legends-theme), [Counter-Strike](https://github.com/AlxWolfenstein97/omarchy-counter-strike-theme), [Cyber Shadow](https://github.com/AlxWolfenstein97/omarchy-cyber-shadow-theme), [Doom 2016](https://github.com/AlxWolfenstein97/omarchy-doom-2016-theme), [Doom Eternal](https://github.com/AlxWolfenstein97/omarchy-doom-eternal-theme), [C.A.G.E.D.](https://github.com/AlxWolfenstein97/omarchy-half-life-caged-theme), [HEV Suit](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme), [Killer Instinct](https://github.com/AlxWolfenstein97/omarchy-killer-instinct-theme), [Metal Gear Rising](https://github.com/AlxWolfenstein97/omarchy-metal-gear-rising-theme), [Operation Galuga](https://github.com/AlxWolfenstein97/omarchy-operation-galuga-theme), [The Stanley Parable: Ultra Deluxe](https://github.com/AlxWolfenstein97/omarchy-stanley-parable-theme), [Street Fighter 6](https://github.com/AlxWolfenstein97/omarchy-street-fighter-6-theme), [Terminator 2D: NO FATE](https://github.com/AlxWolfenstein97/omarchy-terminator-2d-no-fate-theme), [Ultra Street Fighter IV](https://github.com/AlxWolfenstein97/omarchy-ultra-street-fighter-iv-theme).

<details>
<summary><strong>How it's made</strong> (for theme reviewers and the curious)</summary>

### What's in the pack

| File | What it's for |
|------|---------------|
| `colors.toml` | The palette: the theme itself |
| `keyboard.rgb` | Keyboard backlight color |
| `backgrounds/` | Wallpapers |
| `backgrounds/intros/` | One intro clip per wallpaper, named after it (all but the wordmark) |
| `backgrounds/loops/` | The looping clip for the first wallpaper |
| `preview.png` | The picture in Omarchy's theme picker |
| `icon.txt` / `logo.txt`, `about.txt` / `screensaver.txt` | About and screensaver text art |
| `icon.png` / `logo.png` | The same marks as pictures |
| `LICENSE.noctalia` | Noctalia's MIT notice |

The theme is files only: no scripts, hooks or anything that runs. Omarchy
generates every app's colors from `colors.toml`.

### Installing by hand

`omarchy theme install` clones the repo into
`~/.config/omarchy/themes/noctalia` and switches to it. To do the same by hand:

```bash
git clone https://github.com/AlxWolfenstein97/omarchy-noctalia-theme.git ~/.config/omarchy/themes/noctalia
omarchy theme set "Noctalia"
```

Intros live in `backgrounds/intros/<wallpaper-stem>.mp4`. Omarchy 4.5 plays
them on a theme switch, and 4.6 also when you change wallpaper within the
theme. Loops in `backgrounds/loops/` are a 4.6 option.

### Colors, straight from Noctalia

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

</details>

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

Do whatever you want with this theme pack unless the Noctalia folks (or the
law) say otherwise. Fork it, recolor it, ship it in a rice. No warranty —
it's a borrowed palette and hex codes. See [LICENSE](LICENSE).

The palette is Noctalia's, under their MIT license
([`LICENSE.noctalia`](LICENSE.noctalia)), so that notice travels with any
copy. And if this theme makes you curious, go try
[the shell it came from](https://github.com/noctalia-dev/noctalia-shell): it's
where the itch to theme everything started.
