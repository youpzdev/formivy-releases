<p align="center">
  <img src="assets/banner-ru.svg" alt="Formivy. Конвертер прямо у курсора" width="100%">
</p>

<p align="center">
  <a href="https://github.com/youpzdev/formivy-releases/releases/latest/download/Formivy-Setup.exe"><img src="assets/download-ru.svg" alt="Скачать Formivy для Windows" height="60"></a>
</p>

<p align="center">
  <a href="README.md">English</a>&nbsp;&nbsp;|&nbsp;&nbsp;Русский
</p>

Есть видос в `.mov`, а в чат нужен `.mp4`. Обычно ради этого открываешь отдельную прогу, заново ищешь в ней файл и копаешься в настройках экспорта.

С Formivy этого нет. Выделяешь файлы в Проводнике или на рабочем столе, чуть держишь **Ctrl + Alt + Space**, и вокруг курсора раскрываются форматы. Один клик, и новый файл лежит рядом с оригиналом.

<p align="center">
  <img src="assets/ring-ru.png" alt="Форматы вокруг курсора поверх папки с фотографиями" width="49%">
  <img src="assets/tune-ru.png" alt="Настройки видео: обрезка, частота кадров, ширина и качество" width="49%">
</p>

## <img src="assets/icon-stack.svg" width="28" align="absmiddle" alt=""> Что умеет

<table>
  <tr>
    <td width="64"><img src="assets/icon-cursor.svg" width="44" alt=""></td>
    <td><b>Главного окна нет.</b> Formivy сидит в трее. Форматы, прогресс и результат появляются у курсора.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-cut.svg" width="44" alt=""></td>
    <td><b>Настройки, если они нужны.</b> Правый клик по формату, и видео можно обрезать, ускорить, повернуть, задать ему ширину и частоту кадров или уложить в лимит, например в 10 МБ.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-stack.svg" width="44" alt=""></td>
    <td><b>До 100 файлов за раз.</b> Предлагаются только форматы, которые подходят всем выделенным. Пачку сканов можно собрать в один PDF.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-lock.svg" width="44" alt=""></td>
    <td><b>Файлы остаются на компьютере.</b> Всё конвертируется локально, без аккаунта и загрузки на чужой сервер. Интернет нужен только для обновлений, автоматическую проверку можно выключить.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-page.svg" width="44" alt=""></td>
    <td><b>Оригинал не меняется.</b> Если имя занято, новый файл получит номер.</td>
  </tr>
  <tr>
    <td><img src="assets/icon-globe.svg" width="44" alt=""></td>
    <td><b>Русский и английский.</b> Язык берётся из Windows, поменять можно в настройках.</td>
  </tr>
</table>

## <img src="assets/icon-picture.svg" width="28" align="absmiddle" alt=""> Форматы

| | Из чего | Во что |
|:-:|---|---|
| <img src="assets/icon-video.svg" width="32" alt="Видео"> | MOV, MP4, MKV, AVI, WEBM, M4V, MPEG, MPG | MP4, WEBP, GIF, WEBM, MOV, MKV, AVI, MP3, WAV, M4A, OGG |
| <img src="assets/icon-video.svg" width="32" alt="GIF"> | GIF | MP4, WEBP, WEBM, GIF, MOV, MKV |
| <img src="assets/icon-sound.svg" width="32" alt="Звук"> | MP3, WAV, FLAC, OGG, M4A, AAC, OPUS, WMA, AIFF | MP3, WAV, FLAC, M4A, OGG, OPUS |
| <img src="assets/icon-picture.svg" width="32" alt="Картинки"> | PNG, JPG, WEBP, BMP, TIFF, AVIF | PNG, JPG, WEBP, PDF, AVIF, ICO, TIFF, BMP |
| <img src="assets/icon-page.svg" width="32" alt="PDF"> | PDF | PNG, JPG, WEBP, TXT |
| <img src="assets/icon-page.svg" width="32" alt="Документы"> | DOC, DOCX, ODT, RTF, TXT | PDF, DOCX, ODT, RTF, TXT |
| <img src="assets/icon-table.svg" width="32" alt="Таблицы"> | XLS, XLSX, ODS, CSV | PDF, XLSX, ODS, CSV |
| <img src="assets/icon-slides.svg" width="32" alt="Презентации"> | PPT, PPTX, ODP | PDF, PPTX, ODP |

Есть и ограничения. PDF разбирается на картинки или простой текст, а документа для правки из него не выйдет. В CSV попадает только первый лист. Прозрачность в JPG, BMP и AVIF становится белой.

## <img src="assets/icon-download.svg" width="28" align="absmiddle" alt=""> Установка

<p align="center">
  <img src="assets/setup-ru.png" alt="Установщик Formivy" width="360">
</p>

1. Скачай [Formivy-Setup.exe](https://github.com/youpzdev/formivy-releases/releases/latest/download/Formivy-Setup.exe). Он весит 616 МБ, потому что движки для видео и документов уже внутри.
2. Запусти и нажми **Установить**. Права администратора и интернет не нужны. Нужна Windows 10 или 11 x64 и примерно 3,1 ГБ свободного места на время установки, сама программа займёт 2 ГБ.
3. Выдели что-нибудь в Проводнике и удержи **Ctrl + Alt + Space**.

**Windows предупредит о неизвестном издателе.** У установщика пока нет платной цифровой подписи, поэтому SmartScreen покажет синее окно. Нажми **Подробнее**, потом **Выполнить в любом случае**. Чтобы убедиться, что файл настоящий, сравни его хеш с `SHA256SUMS` на [странице релиза](https://github.com/youpzdev/formivy-releases/releases/latest):

```powershell
Get-FileHash .\Formivy-Setup.exe -Algorithm SHA256
```

Удаляется Formivy как обычно, через "Параметры", "Приложения", "Установленные приложения".

## <img src="assets/icon-help.svg" width="28" align="absmiddle" alt=""> Если что-то не так

**Держу клавиши, и ничего.** Скорее всего, это сочетание занято другой программой. Открой настройки Formivy из трея и выбери F8 или F9 вместо Space.

**Нет нужного формата.** Для нескольких файлов видны только общие форматы. Ещё загляни в каплю **Ещё**.

**Другая беда.** [Напиши в Issues](https://github.com/youpzdev/formivy-releases/issues): версия Windows, исходный формат и формат, который хотел получить.

## <img src="assets/icon-lock.svg" width="28" align="absmiddle" alt=""> Лицензия

Formivy распространяется без открытого исходного кода. В этом репозитории лежат только готовые релизы и эта страница. Copyright 2026 [youpzdev](https://github.com/youpzdev), все права защищены.

Программа запускает FFmpeg (GPL v3) и LibreOffice (MPL 2.0) отдельными процессами. У них свои лицензии, их тексты устанавливаются вместе с программой. Исходники FFmpeg приложены к каждому релизу файлом `ffmpeg-9.0.2-sources.zip`, исходники LibreOffice лежат на [сайте The Document Foundation](https://download.documentfoundation.org/libreoffice/src/26.8.3/).
