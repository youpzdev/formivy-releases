<p align="center">
  <img src="assets/banner-en.svg" alt="Formivy. A converter right at your cursor" width="100%">
</p>

<p align="center">
  <a href="https://github.com/youpzdev/formivy-releases/releases/latest/download/Formivy-Setup.exe"><img src="assets/download-en.svg" alt="Download Formivy for Windows" height="60"></a>
</p>

<p align="center">
  English&nbsp;&nbsp;|&nbsp;&nbsp;<a href="README.ru.md">Русский</a>
</p>

You have a `.mov` and the chat wants an `.mp4`. The usual way is to open a separate program, find the file all over again and dig through export settings.

Formivy skips that part. Select files in Explorer or on the desktop, hold **Ctrl + Alt + Space** for a moment, and a ring of formats opens around the cursor. One click and the new file lands next to the original.

<p align="center">
  <img src="assets/ring-en.png" alt="A ring of formats around the cursor over a folder with photos" width="49%">
  <img src="assets/tune-en.png" alt="Settings for a video: trim, frame rate, width and quality" width="49%">
</p>

## <img src="assets/icon-stack.svg" width="28" align="absmiddle" alt=""> What it can do

<table>
  <tr>
    <td width="64"><img src="assets/icon-cursor.svg" width="44" alt=""></td>
    <td><b>No main window.</b> Formivy sits in the tray. Formats, progress and the result all show up at the cursor.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-cut.svg" width="44" alt=""></td>
    <td><b>Settings when you want them.</b> Right-click a format to trim a video, change its speed, rotate it, set the width and frame rate, or squeeze it under a size limit such as 10 MB.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-stack.svg" width="44" alt=""></td>
    <td><b>Up to 100 files at once.</b> Only formats that suit every selected file are offered. A pile of scans can become one PDF.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-lock.svg" width="44" alt=""></td>
    <td><b>Files stay on your PC.</b> Everything is converted locally, so no account and no upload. The internet is only used for updates, and the automatic check can be turned off.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-page.svg" width="44" alt=""></td>
    <td><b>Originals are never touched.</b> If the name is taken, the new file gets a number.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-globe.svg" width="44" alt=""></td>
    <td><b>English and Russian.</b> The language follows Windows and can be switched in the settings.</td>
  </tr>
</table>

## <img src="assets/icon-picture.svg" width="28" align="absmiddle" alt=""> Formats

| | From | To |
|:-:|---|---|
| <img src="assets/icon-video.svg" width="32" alt="Video"> | MOV, MP4, MKV, AVI, WEBM, M4V, MPEG, MPG | MP4, WEBP, GIF, WEBM, MOV, MKV, AVI, MP3, WAV, M4A, OGG |
| <img src="assets/icon-video.svg" width="32" alt="GIF"> | GIF | MP4, WEBP, WEBM, GIF, MOV, MKV |
| <img src="assets/icon-sound.svg" width="32" alt="Sound"> | MP3, WAV, FLAC, OGG, M4A, AAC, OPUS, WMA, AIFF | MP3, WAV, FLAC, M4A, OGG, OPUS |
| <img src="assets/icon-picture.svg" width="32" alt="Pictures"> | PNG, JPG, WEBP, BMP, TIFF, AVIF | PNG, JPG, WEBP, PDF, AVIF, ICO, TIFF, BMP |
| <img src="assets/icon-page.svg" width="32" alt="PDF"> | PDF | PNG, JPG, WEBP, TXT |
| <img src="assets/icon-page.svg" width="32" alt="Documents"> | DOC, DOCX, ODT, RTF, TXT | PDF, DOCX, ODT, RTF, TXT |
| <img src="assets/icon-table.svg" width="32" alt="Spreadsheets"> | XLS, XLSX, ODS, CSV | PDF, XLSX, ODS, CSV |
| <img src="assets/icon-slides.svg" width="32" alt="Slides"> | PPT, PPTX, ODP | PDF, PPTX, ODP |

A few limits worth knowing: a PDF turns into pictures or plain text but not into an editable document, CSV gets only the first sheet, and transparency becomes white in JPG, BMP and AVIF.

## <img src="assets/icon-download.svg" width="28" align="absmiddle" alt=""> Install

<p align="center">
  <img src="assets/setup-en.png" alt="Formivy installer" width="360">
</p>

1. Download [Formivy-Setup.exe](https://github.com/youpzdev/formivy-releases/releases/latest/download/Formivy-Setup.exe). It is 616 MB because the video and document engines are inside.
2. Run it and press **Install**. No admin rights, no internet. You need Windows 10 or 11 x64 and about 3.1 GB of free space for the installation itself; the program takes 2 GB afterwards.
3. Select something in Explorer and hold **Ctrl + Alt + Space**.

**Windows will warn you about an unknown publisher.** The installer has no paid code-signing certificate yet, so SmartScreen shows a blue window. Press **More info**, then **Run anyway**. To be sure you have the original file, compare its hash with `SHA256SUMS` from the [release page](https://github.com/youpzdev/formivy-releases/releases/latest):

```powershell
Get-FileHash .\Formivy-Setup.exe -Algorithm SHA256
```

To remove Formivy, use Settings, Apps, Installed apps in Windows.

## <img src="assets/icon-help.svg" width="28" align="absmiddle" alt=""> If something goes wrong

**Nothing happens when I hold the keys.** Another program may already use this combination. Open Formivy settings from the tray and choose F8 or F9 instead of Space.

**The format I need is missing.** With several files selected you only see what they have in common. Look behind the **More** drop too.

**Something else.** [Open an issue](https://github.com/youpzdev/formivy-releases/issues) and mention your Windows version, the source format and the target format.

## <img src="assets/icon-lock.svg" width="28" align="absmiddle" alt=""> License

Formivy is closed-source software. This repository holds only finished releases and this page. Copyright 2026 [youpzdev](https://github.com/youpzdev), all rights reserved.

The program runs FFmpeg (GPL v3) and LibreOffice (MPL 2.0) as separate processes. They keep their own licenses, and the license texts are installed with the program. FFmpeg sources are attached to every release as `ffmpeg-9.0.2-sources.zip`; LibreOffice sources are on the [Document Foundation site](https://download.documentfoundation.org/libreoffice/src/26.8.3/).
