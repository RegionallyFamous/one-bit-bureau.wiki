# Everyday Use

One-Bit Bureau adds mouse-friendly desktop landmarks without replacing Omarchy’s keyboard-first navigation.

## Desktop objects

The desktop shows the real files and folders from your configured XDG Desktop directory.

| Action | Result |
|---|---|
| Single click | Select the object |
| Double-click | Open the object |
| Return | Open the selected object |
| Click empty desktop space | Clear selection |
| Drag | Move the object and remember its position |
| Right-click | Open the object menu |

Trash, folders, documents, archives, links, launchers, mounted volumes, and safe local images receive purpose-built desktop treatments.

PNG, JPEG, WebP, and BMP files up to 32 MiB can appear as grayscale desktop previews. The source file is never rewritten and opens in its original color. Unsupported, oversized, remote, or unsafe image inputs use the authored one-bit picture fallback.

Copied `.desktop` launchers remain untrusted unless they came from canonical application directories. One-Bit Bureau asks before trusting or running one, and Cancel is the safe default.

## Dock

The bottom dock launches apps, focuses existing windows, shows running state, previews windows, and remembers pins and order. A fresh installation starts with Files, Chromium, and Foot.

Right-click an app for pinning, window actions, icon choices, and dock settings. The dock can auto-hide and owns one persisted output.

Set a preferred monitor:

```bash
one-bit-bureau dock setScreen DP-1
```

Inspect the current resolved monitor:

```bash
one-bit-bureau dock getScreen
```

If the preferred output disconnects, the dock falls back safely and returns when that output reconnects.

## Window overview

Move the pointer into the top-left hot corner or run:

```bash
one-bit-bureau overview
```

Inside the overview:

| Key | Action |
|---|---|
| Arrow keys | Move between windows |
| Type | Filter windows |
| Space | Preview the selected window |
| Tab | Change workspace scope |
| Enter | Open the selected window |
| Shift+Q | Close the selected window |
| Escape | Close the overview |

The overview keeps preview bodies visually stable while keyboard focus moves. The active window has its own double-rule marker.

## Top bar

One-Bit Bureau places an active-application widget beside the Omarchy menu. The app name is primary; a distinct document or window title is secondary. The rest of Omarchy’s top bar stays intact.

The widget can be adjusted through Omarchy’s plugin settings:

- Show or hide the window title
- Change icon size
- Change maximum title width
- Adjust icon saturation
- Enable reduced motion

## Motion

```bash
one-bit-bureau motion reduce
one-bit-bureau motion status
one-bit-bureau motion full
```

Reduced mode removes nonessential transitions from One-Bit Bureau’s dock, overview, previews, and app-context surfaces. It is a One-Bit Bureau setting, not a claim to be a system-wide accessibility preference.

## Fonts

```bash
one-bit-bureau font list
one-bit-bureau font use krypton
one-bit-bureau font use departure
```

Monaspace Krypton NF is recommended for whole-desktop use because it includes Nerd Font symbols used by Omarchy. Departure Mono has the sharper pixel character but lacks those symbols.

Setup installs both fonts but changes neither the selected font nor terminal configuration. A font changes only when you explicitly run `font use`.

## App icons

Open **Manage Icons** from the dock to assign one of twelve One-Bit roles, use automatic matching, restore an app’s full-color native icon, or select a local custom image.

See [Icons and App Associations](Icons-and-App-Associations) for the exact resolution order, CLI commands, state files, and fallback behavior.

## Optional app-switcher binding

One-Bit Bureau never replaces global Alt+Tab. To add its app-switcher HUD on the non-conflicting Alt+Grave chord, put this user-owned snippet in `~/.config/hypr/bindings.lua`:

```lua
o.bind("ALT + GRAVE", "One-Bit Bureau app switcher next", "omarchy-shell -q regionallyfamous.one-bit-bureau.dock altTabNext")
o.bind("ALT + SHIFT + GRAVE", "One-Bit Bureau app switcher previous", "omarchy-shell -q regionallyfamous.one-bit-bureau.dock altTabPrev")
```

An optional overview binding can use Ctrl+Up without taking a `Super` chord:

```lua
o.bind("CTRL + UP", "One-Bit Bureau window overview", hl.dsp.event("regionallyfamous.one-bit-bureau.overview:toggle"))
```

## Coordinator command

```text
one-bit-bureau status
one-bit-bureau update [--yes]
one-bit-bureau remove
one-bit-bureau overview
one-bit-bureau dock <IPC-command> [arguments]
one-bit-bureau motion <reduce|full|status>
one-bit-bureau icon <command> [arguments]
one-bit-bureau font list
one-bit-bureau font use <krypton|departure>
```
