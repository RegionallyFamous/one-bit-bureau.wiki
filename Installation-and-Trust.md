# Installation and Trust

One-Bit Bureau installs a shell plugin and its matching theme, fonts, branding, command, and user state as one owned package. It requires a current Omarchy Quattro installation.

## Quick install

```bash
bash <(curl -fsSL https://bureau.regionallyfamous.com/install)
```

The bootstrap is the checked-in [`shortlink/src/install.sh`](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/shortlink/src/install.sh). It does two things:

1. Calls Omarchy’s validated Git plugin installer for the canonical repository.
2. Runs the matching setup script from that installed checkout with `--adopt-plugin --yes`, completing the plugin, theme, font, branding, and command installation in the same invocation.

Running the quick-install command is consent to activate unsandboxed One-Bit Bureau code from the canonical repository. Omarchy still validates the plugin and initially adds it disabled; the bootstrap explicitly explains that temporary state and continues immediately, so its “Enable it later” message is not the end of installation.

## Inspect before running

```bash
curl -fsSL https://bureau.regionallyfamous.com/install
```

The live response is served from a first-party RegionallyFamous domain. The shortlink Worker has no data bindings, cookies, third-party page assets, or external icon lookup.

## Complete audit-first install

Use these commands when you do not want a fetched bootstrap:

```bash
omarchy plugin add https://github.com/RegionallyFamous/one-bit-bureau.git --yes
bash "$HOME/.config/omarchy/plugins/io.github.regionallyfamous.one-bit-bureau/setup" --adopt-plugin
```

`omarchy plugin add` validates the manifest and installs a disabled Git checkout. The second command verifies that checkout’s identity and origin, presents the trust warning, installs the companion pieces, enables the plugin, and applies the theme.

After independently reviewing the source, add `--yes` to the setup command for a noninteractive installation.

If an earlier quick-install attempt stopped after Omarchy added the checkout—or reports that the plugin must be installed and disabled—rerun the same quick-install command. It verifies that the checkout is canonical and clean, rescans it into Omarchy, disables it if necessary, updates it, and completes setup without manual removal.

## Requirements

One-Bit Bureau relies on the tools supplied by a current Omarchy installation:

- Omarchy’s plugin and theme commands
- `python3` with Gio bindings
- `hyprctl`
- `jq`
- Git and coreutils
- fontconfig

Run setup as your normal Omarchy user, never as root.

## Conflicting plugins

Setup refuses to continue while any of these standalone plugins are enabled:

- `henri.desktop-icons`
- `crmne.active-window`
- `expose.window-overview`
- `rosakodu.dock`

They provide surfaces already owned by One-Bit Bureau. Disable them first so the shell does not load two desktops, docks, overviews, or active-window widgets.

## What setup changes

- Installs and enables `io.github.regionallyfamous.one-bit-bureau`.
- Adds its active-application bar widget after the Omarchy menu.
- Installs and applies the `one-bit-bureau` theme through Omarchy’s theme-source ownership system when available.
- Uses a verified plugin-linked theme on earlier compatible Quattro builds.
- Places the bar at the top and makes it opaque.
- Installs both bundled fonts for the current user and refreshes fontconfig without changing the selected font.
- Backs up and replaces the user-level Omarchy About and screensaver branding.
- Installs the `one-bit-bureau` coordinator under `~/.local/bin/`.
- Creates the configured XDG Desktop directory when it is enabled and missing. If XDG Desktop is explicitly disabled by mapping it to the home directory, setup preserves that state and does not recreate `~/Desktop`.

Setup does not rewrite `XDG_DESKTOP_DIR`, input policy, or Hyprland bindings. Unlock branding ships as theme data and remains an explicit choice in Omarchy’s unlock picker; setup does not run privileged Plymouth or initramfs commands.

## Ownership and rollback

Setup records exact ownership under:

```text
~/.local/state/omarchy/plugins/io.github.regionallyfamous.one-bit-bureau/install-state.json
```

If installation fails after mutation begins, setup rolls back the partial transaction. Removal changes only components that still match the recorded One-Bit Bureau-owned values. A branding file or command edited after installation is preserved instead of being overwritten or deleted.

## Update

```bash
one-bit-bureau update
```

Update requires a clean canonical Git checkout. It updates the plugin through Omarchy, updates or reconciles the recorded theme source, verifies that plugin and theme end at the same commit, and reapplies the theme only when it was already active.

## Remove

```bash
one-bit-bureau remove
```

Removal restores the previous theme, bar position, transparency, and branding only while One-Bit Bureau still owns the active values. It removes the owned plugin, theme, unmodified fonts, command, and ownership record.

Removal deliberately keeps user data:

- Files in the configured Desktop directory
- Dock pins and ordering
- Dock settings
- App-icon choices
- Custom icons
- Desktop object positions

## Canonical identity

| Item | Value |
|---|---|
| Repository | `https://github.com/RegionallyFamous/one-bit-bureau.git` |
| Plugin ID | `io.github.regionallyfamous.one-bit-bureau` |
| Theme | `one-bit-bureau` |
| User configuration | `~/.config/omarchy/one-bit-bureau/` |
| Ownership record | `~/.local/state/omarchy/plugins/io.github.regionallyfamous.one-bit-bureau/install-state.json` |
