<p align="center">
  <img src="docs/icon.png" width="96" alt="WBS Kit">
</p>

<h1 align="center">WBS Kit</h1>

<p align="center">
  <b>Screenshots, screen recording, text and voice — in one Windows window.</b><br>
  Screenshot editor with markup, text recognition, translation, voice input and smart typing.<br>
  <sub>A <a href="https://wopblockstudio.ru">WopBlockStudio</a> (WBS) product · version 1.5.12</sub>
</p>

<p align="center">
  <a href="README.md">Русский</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://github.com/woparh/wbs-kit/releases/latest"><img alt="Download WBS Kit" src="https://img.shields.io/badge/download-WBS%20Kit-7655c6?style=for-the-badge&logo=windows&logoColor=white"></a>
  <a href="#installation"><img alt="Windows 10/11 x64" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-22d3ee?style=for-the-badge&logo=windows&logoColor=0a0e1e"></a>
  <a href="#license"><img alt="License: free" src="https://img.shields.io/badge/license-free-b29aff?style=for-the-badge&logo=opensourceinitiative&logoColor=0a0e1e"></a>
  <a href="#beta-testing-and-feedback"><img alt="Status: beta" src="https://img.shields.io/badge/status-beta--testing-ffb020?style=for-the-badge"></a>
</p>

<p align="center">
  <img src="docs/hero.webp" alt="WBS Kit: overview, screenshots and translator" width="100%">
</p>

> [!IMPORTANT]
> **WBS Kit is in beta testing.** Everything essential already works, but some rough edges may still break — especially after Windows updates.
> Found a bug or have an idea? [Tell us](#beta-testing-and-feedback) — it really helps.

## Screenshots

| **Overview** — what the app can do and engine status | **Screenshots** — gallery with editor and copy button |
|:---:|:---:|
| ![Overview](docs/screens/01-overview.webp) | ![Screenshots](docs/screens/02-shots.webp) |

| **Window video recording** — "Settings → Video → Default source: Window" | **Translator** — text and selected fragment |
|:---:|:---:|
| ![Window video recording](docs/screens/09-windowrec.webp) | ![Translator](docs/screens/03-translator.webp) |

| **Smart typing** — layout, typos, custom replacements | **What's new** — human-readable changelog |
|:---:|:---:|
| ![Smart typing](docs/screens/04-typing.webp) | ![What's new](docs/screens/05-changelog.webp) |

| **About** — versions, components, updates | **Update window** — pops up by itself when a new version is out |
|:---:|:---:|
| ![About](docs/screens/07-about.webp) | ![Update window](docs/screens/08-update.webp) |

## What it does

### Screenshots

- **Area** `Alt+Shift+A` — drag a frame; the editor opens right after you release it. Edges as well as corners can be dragged — even past the window border; `Esc` cancels, the frame freezes the moment you press.
- **Active window** `Alt+Shift+W`, **whole screen** `Alt+Shift+F`.
- **Repeat last area** `Alt+Shift+D` — captures the same region again with one key.
- **PrintScreen** — area selection: the frame appears over the screen; the last selected area shows up right away, so you can move it, drag its edges or confirm it. Draw a new box and the editor opens right away, with no Enter. **Ctrl+Shift+PrintScreen** — window list: screenshot the chosen window or record a video of it. PrintScreen can be taken over from Windows Snipping Tool in "Settings → Hotkeys".
- Files are saved to the chosen folder as lossless PNG; the name follows the template `Screenshot #{nnn} - {DD}.{MM}.{YYYY} - {hh}h{mm}m{ss}`.
- When copied, the shot goes to the clipboard and a tray notification appears.

### Screenshot gallery

The "Screenshots" section shows everything in the folder: thumbnails, date and size, **Copy**, **Editor** and "show in folder" buttons.

### Area video recording

`Alt+Shift+R` — select an area and recording starts. Frames are captured by the GPU with headroom in frame rate and no extra repeats, and encoded as **HEVC (H.265)** — 60 fps by default, a smooth stream without stutters.

- **Settings** ("Settings → Video"): hardware capture, codec (Auto / HEVC / AV1 / H.264), quality (CQ 16–22), minimum resolution (by default the clip is recorded as is, without upscaling; if you want, small areas can be upscaled to 1080p/2K/4K) and bitrate.
- **Control panel** — compact: pause, stop and timer; its buttons do not steal focus from the active window. You can drag the panel — its position is remembered; a mini pill is available too (a 44×44 dot that expands on hover).
- **Area frame** is hidden by default and appears when you hover over its edge, and you can move the area by the size badge. In "Settings → Video" the frame can stay always visible as a thin line. The start panel for choosing the area fits on one row even at 1366×768.
- **Never in the picture:** the frame and the panel. The file only appears in the folder when it is fully ready — the clip is written to a temporary `.part` file and renamed once assembled.
- **Audio** — system sound and, optionally, the microphone. It stays in sync with video before and after pauses; short sounds mark start and stop and never get into the recording.
- **Hotkeys:** start `Alt+Shift+S`, pause `Alt+Shift+P`, stop `Alt+Shift+X`.

### Window video recording — no Windows frame

Source **"Window"** (in the source picker before recording or "Settings → Video → Default source") records only the content of the chosen window via Windows Graphics Capture: no title bar, no minimize/maximize/close buttons, no taskbar and no shadow. Minecraft, a game or a browser end up in the clip exactly as they are.

- Only the chosen window gets into the frame: other windows, pop-up notifications and overlays are never recorded, even when the window is covered or in the background.
- Move, maximise or drag the window to another monitor — the frame and the video follow; frames are encoded in hardware (NVENC / QSV / AMF) through the same pipeline as screen recording.
- Minimise the window and recording pauses by itself; bring it back and it continues.

### Screenshot editor

Pencil, line, marker, rectangle, ellipse, arrow, text, step numbering, blur, eyedropper (HEX to clipboard), magnifier, move. Undo and redo (`Ctrl+Z` / `Ctrl+Y`), clear marks.

You can move and resize the area right in the editor: drag the size chip at the frame and the area moves together with the shot and the notes you have already drawn; drag any of the eight handles or the edge outside the frame to grow or shrink it. In Select and move (`V`) you can drag on empty space to move the area, or hold `Space` and drag inside with any tool.

From the editor: **copy and close** (`Enter`), **save to file** (`Ctrl+S`), **pin on top of windows**, **recognize text**, **recognize and translate**, **record video of this area**.

### Text recognition (OCR)

Built-in Windows OCR (`Windows.Media.Ocr`) — Russian and English text. Works from the editor and from a hotkey: select an area — the text goes to the clipboard. Nothing is sent anywhere. If the language is not installed in Windows itself, the app honestly says so in "Overview".

### Translator

A separate section: source text on the left, translation on the right, direction "Auto → Russian". You can also translate text selected in any other app — `Ctrl+Alt+T` — and a screenshot of an area — the "Translate" button in the editor. Translation goes through Google, with MyMemory as a fallback. Internet required.

### Voice input

`Ctrl+Alt+V` — dictate, and the text is inserted into the active window. Recognition is **local**, on the whisper.cpp model (`ggml-small-q5_1`, ~190 MB, bundled in the build), Russian language. Audio never leaves your PC.

**Voice commands.** If what you said matches a command entirely, the action runs instead of inserting text. Commands only fire on an exact full-phrase match — normal dictation stays text. Can be turned off in settings.

| Say | What happens |
|---|---|
| снимок · скриншот · снимок области | screenshot of an area |
| снимок экрана · весь экран | screenshot of the whole screen |
| снимок окна | screenshot of the window under the cursor |
| повтори · последняя область | the same area once more |
| запись · начни запись | start video recording |
| пауза · продолжи запись | pause and resume recording |
| стоп · останови запись | stop recording |
| переведи выделенное · переведи это | translate the selected text |
| переводчик · перевод | open the translator |
| распознай текст · текст с экрана | OCR of a screen area |
| включи набор · выключи набор | toggle smart typing |
| панель · настройки | open the control hub |
| отмена · закрой | close voice input |

Voice phrases are built into the app; the main ones are listed above.

### Smart typing

Works in any program (browser, Word, Telegram, Notepad):

- **Layout** — `ghbdtn` + space → `привет`; double Shift switches the layout and fixes the last word. The "word to another layout" key is chosen in settings: `Pause` twice (default), `Pause` once, `Scroll Lock` twice, right `Ctrl` twice or off.
- **Undo a replacement** — click the replaced word and press Backspace: your original text returns and the word is left alone (can be toggled off).
- **Dictionary typos** — `превет` → `привет` and `Ghbdtn` → `Привет`. Dictionaries: 40,000 Russian and 25,000 English words.
- **Capitalization** — a capital letter after a period, `!`, `?` and comma: `привет, мир` → `Привет, Мир`.
- **Lists** — `- item` + Enter → `- `, `1. item` + Enter → `2. `.
- **Custom word and symbol replacements** — e.g. `спс` → `спасибо`, `->` → `→`, `(c)` → `©`.
- **Exceptions** and **words to leave alone** — anything the app must not change. The list grows by itself: if you erase a replacement or press `Ctrl+Z` and type your own version, the word is remembered.
- **Autostart** — "Settings → Startup" → "Launch WBS Kit at Windows startup".

### Window, tray, appearance

Lives in the tray and closes there too. Configurable: accent palette (Pistachio, Amethyst, Coral, Amber, Ice, Steel, Fuchsia — snow falls in each one), window background material, file name templates, save folders, shutter sound and notifications. The "Appearance" block in settings is collapsed by default. Settings → Appearance also has a **WBSGlass** mode — a transparent window with rounded corners: your desktop shows through, panels stay dense, and frost, tint, refraction, saturation and surface fill are tuned with sliders. Off by default — without it Kit looks as before.

### Updates

WBS Kit checks **GitHub Releases** of the `woparh/wbs-kit` repository for a newer version. It reads a light manifest `updates/kit.json` first; if GitHub is unreachable it falls back to `wopblockstudio.ru`. Checks run on their own: on app start, when the window is opened and every 5 minutes while the app is running (including while in the tray). If a new version is out, you get a notification.

Starting with version 1.5.2 the update installs itself, no installer needed: the app downloads only the changed files (usually a couple of megabytes instead of hundreds), verifies the checksum, shows a panel for every step — download, verify, install — then closes, replaces its files and reopens as the new version. After the restart you get an "Update installed" window with what's new. Settings, dictionaries, screenshots and the licence stay intact. Version 1.5.3 made it more reliable (SHA-256 checks, rollback on failure, clear error messages), and 1.5.4 fixes the update helper launch — in 1.5.2 and 1.5.3 it might not start on some PCs. So from 1.5.1 and older, as well as from 1.5.2 and 1.5.3, you need the 1.5.4 installer once; starting with 1.5.4 future versions arrive via the button inside the app. Version 1.5.5 is a video recording update (smoother and lighter, a compact panel, a hidden frame) and installs via that button from 1.5.4. Version 1.5.6 records only the chosen window via Windows Graphics Capture (no other windows, notifications or taskbar) and brings a reliable window picker. Version 1.5.7 is a slimmer build without unnecessary files and with automatic window-list reload. Version 1.5.8 adds the WBSGlass mode: a transparent window with rounded corners, dense panels and glass tuning in Appearance. Version 1.5.9 makes PrintScreen take an instant screenshot: it saves the file to the folder and copies it to the clipboard, with no frame, editor or Enter to confirm. Version 1.5.10 makes PrintScreen select an area again: the last selected area shows up right away, and a newly drawn box opens the editor immediately. Version 1.5.11 lets you move and resize the selected area in the editor: by the size chip, the eight handles and frame edges, or with Space + drag. Version 1.5.12 focuses on power saving: at idle, when minimised and in the tray Kit barely uses the CPU, and hotkeys recover on their own after Windows sleeps or locks. Details: [docs/UPDATES.md](docs/UPDATES.md).

### Crash reports

In "Settings → Diagnostics" you can turn technical crash reports on or off (on by default) and view the log. Only failure details are sent: what broke, the stack trace and the version. **Never collected:** screen images, screen recordings, clipboard contents, OCR or translator text, file names and paths, addresses and accounts. Turn it off and everything collected is erased immediately.

## Installation

Ready builds live in [Releases](https://github.com/woparh/wbs-kit/releases/latest):

| file | what it is |
|---|---|
| `WBS-Kit-Setup-1.5.12-x64.exe` | installer: desktop and Start menu shortcuts, uninstall via "Apps & features" |
| `WBS-Kit-Portable-1.5.12-x64.exe` | portable build: a single file that unpacks into a folder you choose, no installation |

**Requirements:** Windows 10/11 x64. The installer is ~400 MB; after installation the app takes ~750 MB on disk (it bundles `ffmpeg` and the speech recognition model). The whisper model and `ffmpeg` are already inside the build. OCR uses Windows language components (Russian and English).

First launch: a **three-step wizard** — license, interface language and your own hotkeys (if a key is already taken the wizard swaps it with the previous one right away). Until the wizard is done the app stays quiet: no sounds, no autocorrect.

### Default hotkeys

| action | keys |
|---|---|
| Area screenshot | `Alt+Shift+A` |
| Whole screen | `Alt+Shift+F` |
| Active window | `Alt+Shift+W` |
| Repeat last area | `Alt+Shift+D` |
| Area video recording | `Alt+Shift+R` |
| Recording: start / pause / stop | `Alt+Shift+S` / `Alt+Shift+P` / `Alt+Shift+X` |
| Text from area (OCR) | `Alt+Shift+O` |
| Translator (window) | `Ctrl+Alt+Y` |
| Translate selection | `Ctrl+Alt+T` |
| Voice input | `Ctrl+Alt+V` |
| PrintScreen | `PrintScreen` (area screenshot) |
| Window list (shot or video) | `Ctrl+Shift+PrintScreen` |

All keys are changed in settings: click a field and press the combination you want.

## What is in this repository

> [!NOTE]
> **Only information and updates live here.** Source code and heavy components (`ffmpeg`, whisper, the speech model, dictionaries) are not in the public repository — everything needed is already inside the ready builds.

- [CHANGELOG.md](CHANGELOG.md) — what changed from version to version
- [docs/UPDATES.md](docs/UPDATES.md) — how auto-updates work and how a version is released
- [`updates/kit.json`](updates/kit.json) — update manifest
- [docs/screens](docs/screens) — app screenshots
- [LICENSE.txt](LICENSE.txt) — license agreement

## Releases and updates

Ready builds and the changelog live in [Releases](https://github.com/woparh/wbs-kit/releases/latest). How auto-updates work — in [docs/UPDATES.md](docs/UPDATES.md).

## Beta testing and feedback

WBS Kit is in **beta testing** right now: we keep adding features and fixing what breaks. If something is wrong — write to us, we read everything.

- **Found a bug or have a suggestion** — [GitHub Issues](https://github.com/woparh/wbs-kit/issues) (best with your version from "About" and what you were doing)
- **Telegram** — [@woparh_official](https://t.me/woparh_official)
- **Channel chat** — [@wopblockstudio_chat](https://t.me/wopblockstudio_chat)
- **YouTube** — [@woparh](https://www.youtube.com/@woparh)

> [!TIP]
> What helps in a report: what you clicked, what you expected, what actually happened, the app and Windows version, a screenshot or a short video.

Crash reports can also be sent automatically — the switch is in "Settings → Diagnostics".

## License

The app is distributed under the WopBlockStudio license agreement — full text in [LICENSE.txt](LICENSE.txt).
Use is free, including commercial use; resale, renaming and claiming it as your own product are prohibited.
The source code is not published in the public repository; usage rights are defined by the agreement.

<p align="center">
  <sub>© 2026 WopBlockStudio (WBS) · <a href="https://wopblockstudio.ru">wopblockstudio.ru</a></sub>
</p>
