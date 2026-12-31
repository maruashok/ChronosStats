# Desktop & Lock Screen Clock & Gauges

A lightweight **Windhawk** mod for Windows 11 that displays a clean **Clock & Date** widget, optional **Greeting**, **circular system ring gauges** (`CPU`, `RAM`, `GPU`, `Battery`, and `Disk`) with built-in vector icons and automatic **high-usage / low-battery highlight glow**, and a compact **live network speed readout** on **both** the **Lock Screen** and the **Desktop**.

## Preview

### Default Crimson & Ivory — All 5 Gauges, Greeting, Alert Glow & Network Speed
![Desktop & Lock Screen Clock & Gauges All Features](https://raw.githubusercontent.com/maruashok/ChronosStats/main/screenshots/v1-2-all-gauges.jpg)

### Cyber Cyan — Frosted Card Backdrop, Acrylic / Glass Sheen, Inside Ring % & Single Row
![Desktop & Lock Screen Clock & Gauges Cyber Cyan Frosted Card](https://raw.githubusercontent.com/maruashok/ChronosStats/main/screenshots/v1-2-cyber-cyan-glass.jpg)

### Monochrome White — Uppercase Spaced Typography & Minimal Gauges
![Desktop & Lock Screen Clock & Gauges Monochrome Spaced](https://raw.githubusercontent.com/maruashok/ChronosStats/main/screenshots/v1-2-monochrome-spaced.jpg)

### Theme Presets, Date Formats & Alert States
![Desktop & Lock Screen Clock & Gauges Theme Presets and Layouts](https://raw.githubusercontent.com/maruashok/ChronosStats/main/screenshots/v1-2-presets-showcase.jpg)

### Real Desktop Capture (`v1.0.0`)
![Desktop & Lock Screen Clock & Gauges Desktop Capture](https://raw.githubusercontent.com/maruashok/ChronosStats/main/screenshots/preview.jpg)

## Why a Separate Mod?
Existing mods handle the Lock Screen and Desktop separately, with different styles and settings. **Desktop & Lock Screen Clock & Gauges** combines both screens into one lightweight mod with matching circular vector ring gauges (`CPU`, `RAM`, `GPU`, `Battery`, `Disk`), automatic high-usage and low-battery alert glow, live network speed, shared theme presets/hex colors/fonts/date formats, and independent 9-point placement per screen.

## Features
- **Both Screens:** Works on the Windows 11 Lock Screen (`LockApp.exe`) and Desktop (`explorer.exe`) with independent on/off toggles.
- **Separate 9-Point Positioning:** Independent `top` / `middle` / `bottom` × `left` / `center` / `right` selectors for Lock Screen and Desktop. Groups sharing the same anchor stack cleanly.
- **Per-Module Toggles:** Enable or disable **Time**, **Date**, **Greeting**, **CPU**, **RAM**, **GPU** (PDH 3D engine), **Battery** (charging bolt + auto-hidden on desktops without a battery), **Disk (`C:`)**, and **Network Speed** (`↓ / ↑`) individually.
- **Circular Ring Gauges & Alert Glow:** Crisp built-in vector icons with rounded progress arcs, configurable **ring thickness** (`2–12 px`), **Below Ring (Icon Inside)** or **Inside Ring (Compact)** percentage placement, **Auto / Single Row / 2-Column Grid** layout, high-usage alert highlight (`>75%` default), and low-battery alert (`≤20%` default when discharging).
- **Time-of-Day Greeting / Custom Text:** Optional `Good Morning / Afternoon / Evening / Night` (+ optional name) or custom text line above the time pill.
- **5 Theme Presets + Custom Hex:** `Crimson & Ivory`, `Cyber Cyan`, `Monochrome White`, `Emerald`, `Amber Gold`, or `Custom` (`#RGB`, `#RRGGBB`, `#AARRGGBB`) for primary, accent, pill text, and alert colors.
- **Frosted Cards, Blur & Drop Shadow:** Optional translucent rounded card backdrops using **real `AcrylicBrush` (`HostBackdrop`)** on the Lock Screen and a layered glass sheen + hairline rim on the Desktop, plus optional text drop shadow for bright wallpapers.
- **Fonts & Typography Controls:** Built-in Windows font picker + `Custom` font input, separate **Weekday Font Override**, **Weekday Font Weight** (`Auto`, `Thin`, `Light`, `Normal`, `SemiBold`, `Bold`), **Weekday Letter Spacing** (`Auto` or `0–24 px`), **Clock & Date Line Alignment**, and **Clock Pill Icon Position** (`Auto`, `Left`, `Right`).
- **Time & Date Formats:** 12/24-hour clock, live seconds, `:` or `.` time separator, locale-aware AM/PM marker, English-only ordinal suffix, and 8 date presets (`Default`, `Uppercase Spaced`, `Weekday + Month Day`, `Day Month, Year`, `DD/MM/YYYY`, `MM/DD/YYYY`, `ISO`, and `Custom`).
- **Low Overhead:** Native Lock Screen `DispatcherTimer`, cached Direct2D brushes/text formats, tight bounding-box layered DIB, skipped unchanged frames, and automatic pause when the display is off, asleep, or (on Desktop) when a fullscreen app/game is active.

## Changelog

### `v1.2.0`
- Added optional **Greeting / Custom Text** line above the time pill.
- Added **real `AcrylicBrush` (`HostBackdrop`)** on Lock Screen frosted cards and layered glass sheen + rim on Desktop cards.
- Added **Typography & Ring Style** controls (weekday font weight, letter spacing, ring thickness).
- Replaced the Lock Screen `WH_GETMESSAGE` / `WM_NULL` loop with a native XAML `DispatcherTimer` running only on the Lock Screen UI thread.
- Fixed empty bounding-box edge case and deferred `g_lastRenderKey` until after `EndDraw()` succeeds in `DesktopBackend::RenderDesktop`; added `D2DERR_RECREATE_TARGET` recovery.
- Updated `LockBackend::RebuildOnUiThread` to apply `showSeconds` timer interval changes immediately.

### `v1.1.0`
- Added **GPU** (`PDH`), **Battery** (charging bolt + low-battery alert + desktop auto-hide), **Disk (`C:`)**, and **Network Speed** (`GetIfTable2`).
- Added **Gauge Grid Layout** (`Auto` / `Row` / `Grid`), **Percentage Position** (`Below` / `Inside`), **Theme Presets**, **Frosted Card Backdrop**, **Text Drop Shadow**, **Clock Alignment**, and **Pill Icon Position**.
- Added locale-aware AM/PM marker (`GetTimeFormatEx`) and English-only ordinal suffix.

### `v1.0.0`
- Initial release with Lock Screen & Desktop Clock + Date and circular CPU & RAM ring gauges.

## Security & Compatibility
- Exclusively targets `LockApp.exe` (Lock Screen UI) and `explorer.exe` (Desktop). It **never** injects into `LogonUI.exe` or `winlogon.exe` (Secure Desktop), keeping sign-in untouched.
- The Desktop overlay runs on `Progman`'s own thread (no cross-thread window owner), is click-through, stays visible on `Win + D`, and remains strictly below normal application windows.
- Disabling the mod restores Windows Lock Screen clock and widgets using `ReadLocalValue`/`ClearValue` so Windows' own bindings stay intact.

## Limitations & Notes
- **Primary monitor only:** Desktop layout uses the primary monitor's work area (`SPI_GETWORKAREA`).
- **Above desktop icons (click-through):** The Desktop overlay sits directly above `Progman` so it survives `Win + D`; clicks always pass straight through to desktop icons.
- **GPU in Lock Screen AppContainer:** If `LockApp.exe` restricts PDH counters on a Windows build, GPU gracefully displays `--`.
- **Font tip for Lock Screen:** `LockApp.exe` runs in an AppContainer and can only load fonts installed system-wide in `C:\Windows\Fonts`. Per-user fonts work on the Desktop immediately and on the Lock Screen once installed system-wide.

## Installation
1. Install [Windhawk](https://windhawk.net/).
2. Click **Create a new mod**.
3. Copy the contents of [`desktop-lockscreen-clock-gauges.wh.cpp`](desktop-lockscreen-clock-gauges.wh.cpp) into the editor.
4. Click **Compile Mod**, exit editing mode, and enable **Desktop & Lock Screen Clock & Gauges**.

> **Tip:** Disable other lock-screen clock mods (such as `Lock Screen Clock Styler`) to avoid conflicts.

## Credits & License
Licensed under **GPL-3.0-only** — see [LICENSE](LICENSE).

- `LockApp.exe` UI-thread marshalling, visual-tree scanning, and local-value tracking helpers are adapted from [Lock Screen Clock Styler](https://github.com/ali0zdas/windhawk-mod-lock-screen-clock-styler) by **ali0zdas** (`GPL-3.0-only`).
- `RunFromWindowThread` / `GetCurrentModuleHandle` pattern follows [Desktop Live Overlay](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/desktop-live-overlay.wh.cpp).
