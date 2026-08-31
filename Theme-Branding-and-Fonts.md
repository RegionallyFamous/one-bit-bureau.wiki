# Theme, Branding, and Fonts

The `one-bit-bureau` theme is the visual half of the package. It uses Omarchy’s native theme contract instead of maintaining a separate application-specific theming system.

## Visual premise

One-Bit Bureau turns the desktop into a Bitmap Workbench: warm paper, near-black carbon, square rules, restrained semantic color, original one-bit objects, and a calm central field for real windows.

The project borrows the interaction method and graphic economy of early Macintosh software without copying Apple artwork, product names, proprietary typefaces, exact layouts, or historical pixel decisions.

## Theme structure

The installable theme lives at:

```text
themes/one-bit-bureau/
```

Important files include:

- `colors.toml` — canonical Omarchy palette
- `backgrounds/` — two 4K Bitmap Workbench wallpapers
- `preview.png` — wallpaper-only theme-picker preview
- `shell.toml` and narrow shell overrides — square opaque One-Bit surfaces
- `hyprland.lua` — square two-pixel borders with no blur, shadow, rounding, or opacity effects
- `unlock.png` — transparent unlock mark
- `preview-unlock.png` — honest 1920×1080 unlock-picker preview

Omarchy’s normal templates carry the palette into terminals, editors, Chromium, btop, Hyprland, and the shell. Hand-written overrides are limited to surfaces where the One-Bit premise requires behavior the palette alone cannot express.

## Palette

The system centers on:

- Paper: `#f4f4f0`
- Carbon: `#171716`
- Desktop neutral around `#b9b9b4`
- Muted inactive text: `#50504c`

Selection and ownership use shape, rules, and inversion rather than color alone. Terminal and application semantic colors remain as restrained modern exceptions so errors, warnings, success, and syntax do not collapse into indistinguishable grayscale.

The strict native theme validator and real Omarchy template renderer are release gates.

## Wallpaper

Bitmap Workbench 01 and Cleared Shift are 3840×2160 two-color raster reductions of preserved ImageGen masters. Large illustrated forms sit around the perimeter, leaving the center, icon lane, and bottom dock zone usable across common crops.

The artwork contains no Apple marks, text, logos, copied desktop tiles, fake windows, device silhouettes, gradients, or smooth gray effects.

`preview.png` is intentionally a wallpaper preview, not a claimed desktop screenshot. Public runtime screenshots are kept separately under [`docs/screenshots/`](https://github.com/RegionallyFamous/one-bit-bureau/tree/main/docs/screenshots).

## Desktop and app artwork

Generic folders, documents, archives, links, launchers, Trash, volumes, and unsupported pictures use original raster mini-illustrations. Safe photographs keep a stable grayscale desktop preview while their enclosure and label show selection.

The 32 app-role icons are original One-Bit Bureau art. See [Icons and App Associations](Icons-and-App-Associations) for the runtime resolution rules and [`artwork/APP-ICON-PACK.md`](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/artwork/APP-ICON-PACK.md) for the generation and normalization contract.

## Branding

One-Bit Bureau ships:

- Original About text art
- Original screensaver text art
- A transparent unlock mark
- A native unlock-picker preview

Setup backs up the existing user-level About and screensaver files, installs One-Bit Bureau’s versions, and records their hashes. Removal restores the exact prior bytes only while One-Bit Bureau still owns the active file. A later user edit is preserved.

Unlock art is never forced. Select it through Omarchy’s normal Style → Unlock surface.

Branding source and deterministic rendering details live in [`branding/README.md`](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/branding/README.md).

## Fonts

Setup installs both fonts for the current user and refreshes fontconfig. It does not select a font or rewrite terminal configuration.

| Family | Version | License | Best use |
|---|---:|---|---|
| Monaspace Krypton NF | 1.400 | SIL Open Font License 1.1 | Recommended whole-desktop choice; includes Nerd Font symbols |
| Departure Mono | 1.500 | MIT | Sharper pixel-shaped alternative; lacks Nerd Font symbols |

Choose explicitly:

```bash
one-bit-bureau font use krypton
one-bit-bureau font use departure
```

The exact upstream versions, SHA-256 hashes, URLs, and license texts are recorded in [`fonts/README.md`](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/fonts/README.md), [`fonts/licenses/`](https://github.com/RegionallyFamous/one-bit-bureau/tree/main/fonts/licenses), and [`THIRD_PARTY_NOTICES.md`](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/THIRD_PARTY_NOTICES.md).

## Research and non-goals

- [Original Macintosh interface research](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/docs/MACINTOSH-GUIDE-RESEARCH.md)
- [Direction contract](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/docs/DIRECTION.md)
- [Theme override inventory](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/docs/THEME-OVERRIDE-INVENTORY.md)

One-Bit Bureau is not a pixel-perfect reproduction of System 1, Finder, or any Apple operating system. It does not provide a fake global application menu, universal client title-bar styling, copied sound set, proprietary typography, or beige CRT costume.
