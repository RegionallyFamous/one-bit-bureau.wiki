# Architecture and State

One-Bit Bureau is a native Omarchy Quattro plugin plus a matching native Omarchy theme and reversible companion assets.

## Plugin identity

| Field | Value |
|---|---|
| Plugin ID | `io.github.regionallyfamous.one-bit-bureau` |
| Plugin kinds | `service`, `panel`, `bar-widget` |
| Service entry point | `components/desktop/Service.qml` |
| Panel entry point | `Experience.qml` |
| Bar widget entry point | `components/active-window/BarWidget.qml` |
| Theme | `themes/one-bit-bureau` |
| Coordinator | `one-bit-bureau` |

`keepLoaded` is enabled so the desktop, dock, overview, and app-context surfaces keep their models and lifecycle state while panels open and close.

## Runtime components

### Desktop service

`components/desktop/` indexes the configured XDG Desktop directory, classifies objects, provides safe local icon and preview sources, stores positions, opens selected objects through Gio, and gates untrusted launchers.

The QML layer rejects remote and inline icon schemes. Python helpers enforce no-follow file access, regular-file checks, bounded input sizes, record limits, and deadlines.

### Dock panel

`components/dock/` combines pinned applications with running windows, persists order, owns one output, manages auto-hide, launches or focuses apps, exposes previews, and hosts the icon manager and optional app-switcher HUD.

Dock IPC target:

```text
regionallyfamous.one-bit-bureau.dock
```

The public coordinator forwards `one-bit-bureau dock ...` to that target.

### Window overview

`components/overview/` builds a searchable contact sheet from live toplevel metadata, maintains separate active and keyboard-selected states, supports workspace filtering and multi-monitor modes, and exposes settings plus a configurable hot corner.

Overview IPC target:

```text
regionallyfamous.one-bit-bureau.overview
```

### Active-application widget

`components/active-window/` resolves the current application name, optional secondary window title, and app icon. It is registered as a native Omarchy bar widget in the left section after `omarchy.menu`.

## User configuration

One-Bit Bureau keeps feature preferences together:

```text
~/.config/omarchy/one-bit-bureau/
  desktop-icon-positions.json
  dock-icons.json
  dock-pinned.json
  dock-settings.json
  icons/
```

These files are user data and intentionally survive removal.

Inline bar-widget settings remain in Omarchy’s normal shell configuration rather than a parallel One-Bit preference system. That includes title visibility, icon sizing, saturation, maximum width, and reduced motion.

## Installation ownership

The installation transaction records its owned values in:

```text
~/.local/state/omarchy/plugins/io.github.regionallyfamous.one-bit-bureau/install-state.json
```

The record includes:

- Canonical plugin origin and commit
- Theme installation mode, source identity, and commit
- Hashes for the installed command, font tree, About branding, and screensaver branding
- Previous theme, bar position, and transparency
- Whether prior branding files existed
- Ownership flags for every installed component

Update and removal validate this record before mutation.

## Theme ownership modes

One-Bit Bureau supports two remote installation modes:

- **Source:** Current Omarchy theme-source APIs own a separate canonical source checkout and the installed theme link.
- **Plugin link:** Earlier compatible Quattro builds use one verified link into the Git-managed plugin checkout.

Both modes require the plugin and theme to resolve to the same commit. Local development uses a copied theme and is deliberately separate from the public remote-install contract.

## Installed paths

```text
~/.config/omarchy/plugins/io.github.regionallyfamous.one-bit-bureau/
~/.config/omarchy/themes/one-bit-bureau
~/.local/share/fonts/one-bit-bureau/
~/.config/omarchy/branding/about.txt
~/.config/omarchy/branding/screensaver.txt
~/.local/bin/one-bit-bureau
```

The theme path is an ownership-managed link for public installations. Fonts and the command are ordinary user files with recorded hashes.

## Security boundaries

- No helper runs as root.
- Setup does not invoke `sudo`, `pkexec`, Plymouth, or initramfs commands.
- The plugin runs with the current user’s shell privileges.
- Remote and inline desktop preview/icon URLs are rejected.
- Launcher trust is explicit and defaults to Cancel.
- State readers reject unsafe symlinks, FIFOs, malformed JSON, oversized inputs, and excessive records.
- Helper processes use bounded deadlines and escalate cancellation when a child refuses to exit.
- The icon system is offline.
- Update refuses a changed origin, dirty checkout, mismatched ownership record, or plugin/theme commit split.
- Removal refuses to delete an unowned or modified component.

## Stock Omarchy behavior

One-Bit Bureau does not replace the shell root. Disabling the plugin restores the stock shell without deleting user state. Global Alt+Tab and normal `Super` navigation remain Omarchy-owned.

The project follows Omarchy’s documented theme, background, branding, font, top-bar, and navigation boundaries. The design contract is recorded in [`docs/DIRECTION.md`](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/docs/DIRECTION.md).
