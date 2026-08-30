# Icons and App Associations

One-Bit Bureau ships 32 original offline app-role icons. They cover every launcher-visible application in a fresh Omarchy Quattro installation without copying vendor logos:

![The One-Bit Bureau app-role pack](https://raw.githubusercontent.com/RegionallyFamous/one-bit-bureau/main/docs/app-icon-pack.png)

| Role ID | Display name |
|---|---|
| `application` | Application |
| `files` | Files |
| `terminal` | Terminal |
| `browser` | Web |
| `code` | Code |
| `mail` | Mail |
| `chat` | Chat |
| `music` | Music |
| `video` | Video |
| `calendar` | Calendar |
| `settings` | Controls |
| `games` | Games |
| `notes` | Notes |
| `theme` | Themes |
| `document` | Documents |
| `disk` | Disks |
| `image` | Images |
| `spreadsheet` | Spreadsheets |
| `presentation` | Presentations |
| `writer` | Writing |
| `transfer` | Transfer |
| `paint` | Paint |
| `video-edit` | Video Editing |
| `broadcast` | Broadcast |
| `calculator` | Calculator |
| `printer` | Printing |
| `ocr` | Text Scan |
| `project` | Projects |
| `containers` | Containers |
| `contacts` | Contacts |
| `maps` | Maps |
| `social` | Social |

## Fresh-install coverage

The bundled catalog currently contains 36 launcher-visible Omarchy applications:

| Authored role | Applications |
|---|---|
| Themes | Aether |
| Web | Chromium |
| Music | Cliamp |
| Documents | Document Viewer |
| Terminal | Foot |
| Disks | Disks, Disk Usage |
| Images | Image Viewer, Google Photos |
| Video Editing | Kdenlive, Omacut |
| Spreadsheets | LibreOffice Calc |
| Presentations | LibreOffice Impress |
| Writing | LibreOffice Writer, Omawrite |
| Transfer | LocalSend |
| Games | Moonlight |
| Video | Media Player, YouTube, Zoom |
| Broadcast | OBS Studio |
| Notes | Obsidian, Xournal++ |
| Calculator | Omacalc |
| Paint | Pinta |
| Printing | Print Settings |
| Text Scan | Tensaku |
| Projects | Basecamp |
| Chat | Discord, Google Messages, WhatsApp |
| Containers | Docker |
| Contacts | Google Contacts |
| Maps | Google Maps |
| Mail | HEY |
| Social | X |

The catalog lives in `components/dock/assets/app-icons/pack.json`, so role definitions, fresh-install associations, rendered files, the picker, and tests can be checked against the same source of truth.

## Resolution order

The dock resolves an app icon in this order:

1. A user-selected local custom icon.
2. A manually assigned One-Bit role.
3. An explicit Native choice.
4. An automatic One-Bit association for a recognized Linux desktop ID.
5. The app’s native icon rendered in grayscale.
6. The authored one-bit Application mark when no native icon can be resolved.

Custom files and manual One-Bit roles render as supplied. Native restores the application’s original full-color icon. Automatic keeps cataloged apps in the One-Bit family, makes an uncommon app visually compatible without destroying a recognizable native silhouette, and never leaves an empty box when the native icon is missing.

The same fallback decision is used across the dock, drag ghost, window preview fallback, optional app switcher, and icon manager.

## Use the icon manager

Open **Manage Icons** from the dock. Choose an app, then select:

- **Automatic** to use matching plus grayscale fallback
- **Native** to keep the original full-color application icon
- One of the 32 One-Bit roles
- A safe local custom file

This is the preferred path because it shows both the app and the available visual result.

## CLI commands

List the One-Bit pack:

```bash
one-bit-bureau icon pack list
```

Assign a role:

```bash
one-bit-bureau icon pack set org.gnome.Nautilus files
one-bit-bureau icon pack set firefox browser
```

Use the original native icon:

```bash
one-bit-bureau icon native firefox
```

Return to automatic behavior:

```bash
one-bit-bureau icon auto firefox
```

Remove a custom mapping:

```bash
one-bit-bureau icon clear firefox
```

Inspect current pins and mappings:

```bash
one-bit-bureau icon list
```

Open the One-Bit Bureau configuration folder:

```bash
one-bit-bureau icon folder
```

App IDs may contain ASCII letters, digits, periods, underscores, and hyphens. A trailing `.desktop` is normalized away.

## State files

```text
~/.config/omarchy/one-bit-bureau/dock-icons.json
~/.config/omarchy/one-bit-bureau/dock-pinned.json
~/.config/omarchy/one-bit-bureau/icons/
```

State reads are bounded by size, record count, and field length. The configuration directory, mapping file, and custom-icon paths are rejected when unsafe symlink or file-type conditions are detected.

## Privacy and network behavior

Icon association is local. One-Bit Bureau does not send application names to an icon service and does not download third-party art. Automatic matching uses bundled rules and the installed Linux desktop metadata already available to Omarchy.

## Artwork provenance

The 32 app-role illustrations are original ImageGen outputs made for One-Bit Bureau, then deterministically alpha-thresholded, cropped, and normalized inside a shared optical box for consistent 48–64 pixel reading. They contain no logos, letters, trademarks, platform marks, gradients, or copied historical system icons.

The full prompt and rendering contract are documented in [`artwork/APP-ICON-PACK.md`](https://github.com/RegionallyFamous/one-bit-bureau/blob/main/artwork/APP-ICON-PACK.md).
