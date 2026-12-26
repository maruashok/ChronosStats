# Chronos Stats

A lightweight **Windhawk** mod for Windows 11 that displays a clean **Clock & Date** widget and **circular CPU & RAM ring gauges** (with built-in vector icons and automatic high-usage alert glow) on **both** the **Lock Screen** and the **Desktop**.

## Features
- **Both Screens:** Works on the Windows 11 Lock Screen (`LockApp.exe`) and Desktop (`explorer.exe`).
- **Separate 9-Point Positioning:** Independent `top` / `middle` / `bottom` × `left` / `center` / `right` selectors for Lock Screen and Desktop. Groups sharing the same anchor stack cleanly.
- **Per-Module Toggles:** Enable or disable **Time**, **Date**, **CPU**, **RAM**, **Lock Screen**, and **Desktop** individually.
- **Circular CPU & RAM Gauges:** Crisp built-in vector microchip (CPU) and memory stick (RAM) icons with rounded progress arcs and automatic highlight glow when usage exceeds your threshold (default `75%`).
- **Windows Font Picker:** Dropdown of built-in Windows fonts plus a `Custom` option for any font installed on your system.
- **Custom Colors:** Hex color codes (`#RGB`, `#RRGGBB`, `#AARRGGBB`) for text/pill, accent, pill ink, and alert highlight.
- **Date Formats:** 8 presets (`Default`, `Uppercase Spaced`, `Weekday + Month Day`, `Day Month, Year`, `DD/MM/YYYY`, `MM/DD/YYYY`, `ISO`, and `Custom`).
- **Low Overhead:** Pauses automatically when the display is off, asleep, or (on Desktop) when a fullscreen app/game is running.

## Security & Compatibility
- Exclusively targets `LockApp.exe` (Lock Screen UI) and `explorer.exe` (Desktop). It **never** injects into `LogonUI.exe` or `winlogon.exe` (Secure Desktop), keeping sign-in untouched.
- The Desktop overlay is click-through and owned by `Progman`, so it stays visible on `Win + D` and strictly below normal application windows.
- Disabling the mod cleanly restores the default Windows Lock Screen clock and widgets.

## Installation
1. Install [Windhawk](https://windhawk.net/).
2. Click **Create a new mod**.
3. Copy the contents of [`chronos-stats.wh.cpp`](chronos-stats.wh.cpp) into the editor.
4. Click **Compile Mod**, exit editing mode, and enable **Chronos Stats**.

> **Tip:** Disable other lock-screen clock mods (such as `Lock Screen Clock Styler`) to avoid conflicts.

## Font Note for Lock Screen
`LockApp.exe` runs in an AppContainer and can only load fonts installed system-wide in `C:\Windows\Fonts`. Per-user fonts work on the Desktop immediately and on the Lock Screen once installed system-wide.

## License
MIT License — see [LICENSE](LICENSE).
