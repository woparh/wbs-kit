# WBS Kit

[Русский](README.md) · **English**

**Everything for your screen, text and voice — in one Windows window.** Area screenshots and screen recording, a markup editor, text recognition, translation, voice input and a "smart typing" engine that fixes keyboard layout.

A [WopBlockStudio](https://wopblockstudio.ru) (WBS) product · version **1.5.6** · Windows 10/11 x64

[![Download](https://img.shields.io/badge/download-WBS%20Kit-7c5cff?style=for-the-badge&logo=windows)](https://github.com/Woparh/wbs-kit/releases/latest)
[![License](https://img.shields.io/badge/license-free%20for%20everyone-22d3ee?style=for-the-badge)](#license)
[![Status](https://img.shields.io/badge/status-beta-ffb020?style=for-the-badge)](#beta-testing-and-feedback)

> [!IMPORTANT]
> **The app is in beta testing.** Everything essential already works, but some rough edges may still break — especially after Windows updates.
> Found a bug or have an idea? [Tell us](#beta-testing-and-feedback) — it really helps.

---

---

## Screenshots

| | |
|-|-|
| **Update window** — pops up by itself when a new version is out | **Overview** — what the app can do and engine status |
| ![Update window](docs/screens/08-update.webp) | ![Overview](docs/screens/01-overview.webp) |
| **Window video recording** — "Settings → Video → Default source: Window" | **Screenshots** — gallery with editor and copy button |
| ![Settings → Video](docs/screens/09-windowrec.webp) | ![Screenshots](docs/screens/02-shots.webp) |
| **Translator** — text and selected fragment | **Smart typing** — layout, typos, custom replacements |
| ![Translator](docs/screens/03-translator.webp) | ![Smart typing](docs/screens/04-typing.webp) |
| **What's new** — human-readable changelog | **Settings** — folders, format, video, hotkeys |
| ![What's new](docs/screens/05-changelog.webp) | ![Settings](docs/screens/06-settings.webp) |
| **About** — versions, components, updates | |
| ![About](docs/screens/07-about.webp) | |

---

## What it does

### Screenshots

- **Area** `Alt+Shift+A` — drag a frame; the editor opens right after you release it. Edges as well as corners can be dragged — even past the window border; `Esc` cancels, the frame freezes the moment you press.
- **Active window** `Alt+Shift+W`, **whole screen** `Alt+Shift+F`.
- **Repeat last area** `Alt+Shift+D` — captures the same region again with one key.
- **PrintScreen** — opens the area frame right away. **Ctrl+Shift+PrintScreen** — window list: screenshot the chosen window or record a video of it. PrintScreen can be taken over from Windows Snipping Tool in "Settings → Hotkeys".
- Files are saved to the chosen folder as lossless PNG; the name follows the template `Screenshot #{nnn} - {DD}.{MM}.{YYYY} - {hh}h{mm}m{ss}`.
- When copied, the shot goes to the clipboard and a tray notification appears.

### Screenshot gallery

The "Screenshots" section shows everything in the folder: thumbnails, date and size, **Copy**, **Editor** and "show in folder" buttons.

### Area video recording

`Alt+Shift+R` — select an area and recording starts. Frames are captured by the GPU with headroom in frame rate and no extra repeats, and encoded as **HEVC (H.265)** — 60 fps by default, a smooth stream without stutters. In "Settings → Video" you can pick hardware capture, codec (Auto / HEVC / AV1 / H.264), quality (CQ 16–22), minimum resolution (by default the clip is recorded as is, without upscaling; if you want, small areas can be upscaled to 1080p/2K/4K) and bitrate. During recording only a compact control panel stays on screen — pause, stop and timer; its buttons do not steal focus from the active window. The area frame is hidden by default and appears when you hover over its edge, and you can move the area by the size badge. The frame and panel never get into the picture. The file only appears in the folder when it is fully ready — the clip is written to a temporary `.part` file and renamed once assembled. System audio is recorded, plus the microphone if you want it. Audio stays in sync with video before and after pauses; short sounds mark start and stop and never get into the recording. You can drag the compact control panel — its position is remembered. In "Settings → Video" you can enable a mini pill (a 44×44 dot that expands on hover) and keep the frame always visible as a thin line. The start panel for choosing the area is more compact and fits on one row even at 1366×768. Controls: the panel or hotkeys — start `Alt+Shift+S`, pause `Alt+Shift+P`, stop `Alt+Shift+X`.

### Window video recording — no Windows frame

Source **"Window"** (in the source picker before recording or "Settings → Video → Default source") records only the content of the chosen window via Windows Graphics Capture: no title bar, no minimize/maximize/close buttons, no taskbar and no shadow. Minecraft, a game or a browser end up in the clip exactly as they are.

- Only the chosen window gets into the frame: other windows, pop-up notifications and overlays are never recorded, even when the window is covered or in the background.
- Move, maximise or drag the window to another monitor — the frame and the video follow; frames are encoded in hardware (NVENC / QSV / AMF) through the same pipeline as screen recording.
- Minimise the window and recording pauses by itself; bring it back and it continues.

### Screenshot editor

Pencil, line, marker, rectangle, ellipse, arrow, text, step numbering, blur, eyedropper (HEX to clipboard), magnifier, move. Undo and redo (`Ctrl+Z` / `Ctrl+Y`), clear marks.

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

The phrases live in `electron/voice-commands.js`.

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

Lives in the tray and closes there too. Configurable: accent palette (Pistachio, Amethyst, Coral, Amber, Ice, Steel, Fuchsia — snow falls in each one), window background material, file name templates, save folders, shutter sound and notifications. The "Appearance" block in settings is collapsed by default.

### Updates

WBS Kit checks **GitHub Releases** of this repository (`Woparh/wbs-kit`) for a newer version. It reads a light manifest `updates/kit.json` first; if GitHub is unreachable it falls back to `wopblockstudio.ru`. Checks run on their own: on app start, when the window is opened and every 5 minutes while the app is running (including while in the tray). If a new version is out, you get a notification.

Starting with version 1.5.2 the update installs itself, no installer needed: the app downloads only the changed files (usually a couple of megabytes instead of hundreds), verifies the checksum, shows a panel for every step — download, verify, install — then closes, replaces its files and reopens as the new version. After the restart you get an "Update installed" window with what's new. Settings, dictionaries, screenshots and the licence stay intact. Version 1.5.3 made it more reliable (SHA-256 checks, rollback on failure, clear error messages), and 1.5.4 fixes the update helper launch — in 1.5.2 and 1.5.3 it might not start on some PCs. So from 1.5.1 and older, as well as from 1.5.2 and 1.5.3, you need the 1.5.4 installer once; starting with 1.5.4 future versions arrive via the button inside the app. Version 1.5.5 is a video recording update (smoother and lighter, a compact panel, a hidden frame) and installs via that button from 1.5.4. Version 1.5.6 records only the chosen window via Windows Graphics Capture (no other windows, notifications or taskbar) and brings a reliable window picker. Details: [docs/UPDATES.md](docs/UPDATES.md).

### Crash reports

In "Settings → Diagnostics" you can turn technical crash reports on or off (on by default) and view the log. Only failure details are sent: what broke, the stack trace and the version. **Never collected:** screen images, screen recordings, clipboard contents, OCR or translator text, file names and paths, addresses and accounts. Turn it off and everything collected is erased immediately.

---

## Installation

Ready builds live in [Releases](https://github.com/Woparh/wbs-kit/releases/latest):

| file | what it is |
|---|---|
| `WBS-Kit-Setup-1.5.6-x64.exe` | installer: desktop and Start menu shortcuts, uninstall via "Apps & features" |
| `WBS-Kit-Portable-1.5.6-x64.exe` | portable build: a single file that unpacks into a folder you choose, no installation |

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
| PrintScreen | `PrintScreen` (area) |
| Active window screenshot | `Alt+PrintScreen` |
| Window list (shot or video) | `Ctrl+Shift+PrintScreen` |

All keys are changed in settings: click a field and press the combination you want.

---

## Building from source

You need Node.js 20+, Python 3.11+ and .NET Framework 4.8 (the `csc.exe` compiler ships with Windows).

```bash
npm install
npm run build          # UI → dist/
npm start              # build + launch Electron
```

## Structure

```
electron/     main process, preload, IPC channels, windows, update and diagnostics helpers
src/          UI (React + Vite): hub, overlay (frame + editor), pin, recorder, translator, voice, frame
helper/       C# helper: smart typing, OCR glue, clipboard, dictionaries (compiled into wk-helper.exe)
installer/    WPF installer and portable launcher (C#)
engine/       whisper.cpp — local speech recognition (binaries and model ship in the release)
docs/         screenshots and the overview video
```

Heavy parts — `ffmpeg`, whisper binaries and the speech model — are not in the repository: they ship in the ready builds.

## Releases and updates

Ready builds and the changelog live in [Releases](https://github.com/Woparh/wbs-kit/releases/latest).

## Beta testing and feedback

WBS Kit is in **beta testing** right now: we keep adding features and fixing what breaks. If something is wrong — write to us, we read everything.

- **Found a bug or have a suggestion** — [GitHub Issues](https://github.com/Woparh/wbs-kit/issues) (best with your version from "About" and what you were doing)
- **Telegram** — [@woparh_official](https://t.me/woparh_official)
- **Discord** — [discord.gg/woparh](https://discord.gg/woparh)
- **VK** — [vk.com/woparh_official](https://vk.com/woparh_official)
- **YouTube** — [@woparh](https://www.youtube.com/@woparh)

What helps in a report: what you clicked, what you expected, what actually happened, the app and Windows version, a screenshot or a short video.

Crash reports can also be sent automatically — the switch is in "Settings → Diagnostics".

---

## License

The app is distributed under the WopBlockStudio license agreement — full text in [LICENSE.txt](LICENSE.txt).
Use is free, including commercial use; resale, renaming and claiming it as your own product are prohibited.
The source code is open for transparency: usage rights are defined by the agreement, not by an open-source license.

© 2026 WopBlockStudio (WBS) · https://wopblockstudio.ru
