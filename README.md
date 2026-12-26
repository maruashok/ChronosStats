# Chronos Stats

A lightweight **Windhawk** mod for Windows 11 that displays a clean **Clock & Date** widget and **circular CPU & RAM ring gauges** (with built-in vector icons and automatic high-usage alert glow) on **both** the **Lock Screen** and the **Desktop**.

## Preview
![Chronos Stats Preview](https://raw.githubusercontent.com/maruashok/ChronosStats/main/screenshots/preview.jpg)

## Why a Separate Mod?
Existing mods handle the Lock Screen and Desktop separately, with different styles and settings. **Chronos Stats** combines both screens into one lightweight mod with matching circular vector CPU & RAM ring gauges, automatic high-usage alert glow, shared hex colors/fonts/date formats, and independent 9-point placement per screen.

## Features
- **Both Screens:** Works on the Windows 11 Lock Screen (`LockApp.exe`) and Desktop (`explorer.exe`).
- **Separate 9-Point Positioning:** Independent `top` / `middle` / `bottom` × `left` / `center` / `right` selectors for Lock Screen and Desktop. Groups sharing the same anchor stack cleanly.
- **Per-Module Toggles:** Enable or disable **Time**, **Date**, **CPU**, **RAM**, **Lock Screen**, and **Desktop** individually.
- **Circular CPU & RAM Gauges:** Crisp built-in vector microchip (CPU) and memory stick (RAM) icons with rounded progress arcs and automatic highlight glow when usage exceeds your threshold (default `75%`).
- **Windows Font Picker:** Dropdown of built-in Windows fonts plus a `Custom` option for any font installed on your system.
- **Custom Colors:** Hex color codes (`#RGB`, `#RRGGBB`, `#AARRGGBB`) for text/pill, accent, pill ink, and alert highlight.
- **Date Formats & Time Separator:** 8 date presets (`Default`, `Uppercase Spaced`, `Weekday + Month Day`, `Day Month, Year`, `DD/MM/YYYY`, `MM/DD/YYYY`, `ISO`, and `Custom`) plus a separate **Time Separator** (`:` or `.`).
- **Low Overhead:** Cached Direct2D brushes/text formats, skipped unchanged frames, and automatic pause when the display is off, asleep, or (on Desktop) when a fullscreen app/game is active.

## Security & Compatibility
- Exclusively targets `LockApp.exe` (Lock Screen UI) and `explorer.exe` (Desktop). It **never** injects into `LogonUI.exe` or `winlogon.exe` (Secure Desktop), keeping sign-in untouched.
- The Desktop overlay runs on `Progman`'s own thread (no cross-thread window owner), is click-through, stays visible on `Win + D`, and remains below normal application windows.
- Disabling the mod restores Windows Lock Screen clock and widgets using `ReadLocalValue`/`ClearValue` so Windows' own bindings stay intact.

## Limitations & Notes
- **Primary monitor only:** Desktop layout uses the primary monitor's work area (`SPI_GETWORKAREA`).
- **Above desktop icons (click-through):** The Desktop overlay sits directly above `Progman` so it survives `Win + D` reliably; clicks always pass straight through to desktop icons.
- **Font tip for Lock Screen:** `LockApp.exe` runs in an AppContainer and can only load fonts installed system-wide in `C:\Windows\Fonts`. Per-user fonts work on the Desktop immediately and on the Lock Screen once installed system-wide.

## Installation
1. Install [Windhawk](https://windhawk.net/).
2. Click **Create a new mod**.
3. Copy the contents of [`chronos-stats.wh.cpp`](chronos-stats.wh.cpp) into the editor.
4. Click **Compile Mod**, exit editing mode, and enable **Chronos Stats**.

> **Tip:** Disable other lock-screen clock mods (such as `Lock Screen Clock Styler`) to avoid conflicts.

## Credits & License
Licensed under **GPL-3.0-only** — see [LICENSE](LICENSE).

- `LockApp.exe` UI-thread marshalling, visual-tree scanning, and local-value tracking helpers are adapted from [Lock Screen Clock Styler](https://github.com/ali0zdas/windhawk-mod-lock-screen-clock-styler) by **ali0zdas** (`GPL-3.0-only`).
- `RunFromWindowThread` / `GetCurrentModuleHandle` pattern follows [Desktop Live Overlay](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/desktop-live-overlay.wh.cpp).
