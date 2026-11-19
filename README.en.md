# Formivy

English | [Русский](README.md)

A file converter for Windows with a radial menu right under your cursor

You've got a `.mov`, but you need an `.mp4`. Or a short GIF to drop into a chat. So you open another app, find the same file again, and dig through the export settings. With a batch of files, it's the same hassle, just more of it

The whole idea behind Formivy is to cut that down: **select a file, hold a shortcut, pick a format**. Start right where the file already is

by [youpzdev](https://github.com/youpzdev)

> **Still in development.** The first test version has been built locally, but there's no public release yet. Conversion has been tested on real files; the live tray, shortcut, and Explorer-selection workflow still needs testing on Windows

## The idea

Formivy runs in the system tray. You don't need to open a separate converter window

1. Select a file or a whole batch in File Explorer or on the Windows desktop
2. Hold the shortcut. A small progress ring fills around the cursor
3. The ring opens into a radial menu with suitable output formats
4. Pick one. Go straight to quick conversion, or open the settings if you want to tweak the result

The everyday stuff should take a few quick moves. If all you need is an MP4 instead of a MOV, there shouldn't be a codec deep dive every time. For a GIF, though, choosing the clip, frame rate, and compression actually makes sense

## Quick conversion or a few tweaks

Quick mode is for when you just need a different format. Pick it on the wheel, confirm the conversion, grab the result

Choose "Configure" to open a compact panel next to the cursor. For a GIF, that means:

- **Clip range.** Where to start and stop, so an entire video doesn't turn into one massive GIF
- **Frame rate.** How smooth the animation should be
- **Image size.** Because a chat message probably doesn't need all 1920 pixels of the original
- **Compression.** Whether you care more about a cleaner image or a smaller file

The available settings depend on the format. A setting should change the result. Otherwise, what's it doing there?

## What about other files?

The first version handles video, music, images, and office documents. Video outputs include MP4, WEBM, GIF, and audio extraction to MP3/WAV. Audio outputs are MP3, WAV, FLAC, and OGG; image outputs are PNG, JPG, and WEBP. Documents, spreadsheets, and presentations can be converted within their own family or exported to PDF

Promising "anything to anything" would be a stretch. Formats have different limits, especially documents, where fonts, tables, and layout matter. PDF is currently an output format; converting it back into an editable document isn't supported

Batches need a clear result too: which files were converted, which weren't, and why. Silently skipping half the selection and calling it "done" wouldn't be much help

## What's ready now

There's a radial menu, quick conversion, compact settings, and a queue for up to 100 files. Progress, cancellation, and results stay nearby. Originals are preserved, and output files get an available name. Closing the panel hides it; quitting the app is a separate action in the tray menu

FFmpeg and LibreOffice are bundled with the installer. You won't need to find and install converters separately. The first document conversion can take several seconds, especially when LibreOffice starts cold

Startup update checks can be turned off in settings. Downloads start when you click, and installation needs a separate confirmation and restart

A downloaded package stays available between launches. If you close the app and lose your connection later, you don't have to download the same update again

Local package tests cover finding a newer version, downloading it, checking its checksum, restoring a downloaded update, and refusing a downgrade. Corrupted packages fail verification. Installation with a restart and the full update cycle through published GitHub releases haven't been tested yet

The tray, global shortcut, Explorer selection, and multi-monitor placement are implemented, but have only been checked through source review and isolated tests so far. Live input still needs testing. Desktop selection is also implemented; third-party file managers aren't supported yet

## Download

There are no public releases yet. When the first one is available, the installer will be on the [Releases page](https://github.com/youpzdev/formivy-releases/releases)

Target platform: Windows 10 and 11, 64-bit. The installer bundles .NET, so you won't need to install the runtime separately

Each release will include:

| File | What it's for |
| --- | --- |
| `youpzdev.Formivy-win-x64.msi` | App installer |
| `SHA256SUMS` | Checksums for that release's files |
| `youpzdev.Formivy-<version>-win-x64-full.nupkg` | Package used by the built-in updater |
| `releases.win-x64.json` | Version index used by the updater |

For a normal installation, open the `.msi` and follow the standard Windows installer wizard. You don't need to do anything with the `.nupkg` or JSON files yourself

## Verify your download

Get the installer and `SHA256SUMS` from the same release. Open PowerShell in the folder containing the download:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\youpzdev.Formivy-win-x64.msi
```

The full hash must match the installer's entry in `SHA256SUMS`. If it doesn't match, don't run the file

A checksum helps detect a corrupted or changed download. It doesn't replace a publisher's digital signature. The local test builds are currently unsigned

## What's in this repository

This repository will contain ready-to-use builds, release notes, and checksums. Formivy's source code is private and isn't included here
