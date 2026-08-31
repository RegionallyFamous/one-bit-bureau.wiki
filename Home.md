# One-Bit Bureau Wiki

One-Bit Bureau is a one-install Macintosh-inspired experience for Omarchy: real desktop files, one shared Inspector, safe routes and proven Undo, a dock with a Window Ledger, a workspace board, top-bar application context, theme, wallpaper, icons, fonts, and branding.

![One-Bit Bureau running in a disposable Omarchy guest](https://raw.githubusercontent.com/RegionallyFamous/one-bit-bureau/main/docs/screenshots/runtime-desktop.png)

This Wiki holds the detailed material that would slow down the project README. If you only want to see it and install it, start on the [project page](https://github.com/RegionallyFamous/one-bit-bureau).

## Start here

| I want to… | Read |
|---|---|
| Install safely or audit the bootstrap | [Installation and Trust](Installation-and-Trust) |
| Learn the desktop, dock, overview, fonts, and motion controls | [Everyday Use](Everyday-Use) |
| Change an app icon or understand fallbacks | [Icons and App Associations](Icons-and-App-Associations) |
| Fix an installation or runtime problem | [Troubleshooting](Troubleshooting) |
| Understand components, IPC, ownership, and state | [Architecture and State](Architecture-and-State) |
| Inspect theme, wallpaper, branding, and font decisions | [Theme, Branding, and Fonts](Theme-Branding-and-Fonts) |
| Build, test, or release the project | [Development and Testing](Development-and-Testing) |

## Quick install

```bash
bash <(curl -fsSL https://bureau.regionallyfamous.com/install)
```

The quick installer uses Omarchy’s validated Git plugin flow, then installs and activates the matching plugin, theme, fonts, and branding in the same run. Running it is consent to activate unsandboxed code from the canonical repository. Read [Installation and Trust](Installation-and-Trust) for the inspect-first path, complete manual command, setup transaction, paths, permissions, and removal contract.

## How the interaction system works

![The shared Inspector showing identity, facts, launcher trust, and actions for a desktop object](https://raw.githubusercontent.com/RegionallyFamous/one-bit-bureau/main/docs/screenshots/runtime-inspector-desktop.png)

Select the noun first. The shared Inspector keeps Identity, Facts, and Actions in the same places for desktop objects, dock applications, and overview windows.

![A result receipt after moving two selected files to Projects, with a proven Undo action](https://raw.githubusercontent.com/RegionallyFamous/one-bit-bureau/main/docs/screenshots/runtime-route-receipt-undo.png)

Every route names its verb and destination before release, reports the result locally, and offers Undo only while reversal is still provable.

## Project links

- [Source repository](https://github.com/RegionallyFamous/one-bit-bureau)
- [Latest release](https://github.com/RegionallyFamous/one-bit-bureau/releases/latest)
- [Installer source](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/shortlink/src/install.sh)
- [Changelog](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/CHANGELOG.md)
- [Source-backed 1.2 research backlog](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/docs/ONE-BIT-BUREAU-1.2-RESEARCH-BACKLOG.md)
- [License and third-party notices](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/THIRD_PARTY_NOTICES.md)

## What this project is not

One-Bit Bureau uses the interaction method and graphic economy of early Macintosh software without copying Apple artwork, names, proprietary fonts, or exact trade dress. It does not replace Omarchy’s tiling model, launcher, Quick Look, notification system, controls, or normal `Super` navigation.
