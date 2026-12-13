# InputLab v2.0.0 — 2026 Digital Telemetry Cockpit, Exclusive 10 s Fullscreen Quiet Zone & Clean Folder Layout

**No change to any score.** A run measured with 1.8.1 and one measured with 2.0.0 are scored with the exact same delivery scoring engines and thresholds.

With **v1.7.0, v1.8.0 or v1.8.1** you do not need a new zip: InputLab checks for `v2.0.0` at startup (or immediately when you click the version number at the bottom right) and upgrades your folder in place — automatically cleaning up the ~470 old root DLLs into the new `runtime\` subfolder while keeping all your sessions and settings in `Documents\InputLab` untouched.

## What's New in 2.0.0

- **2026 Digital Telemetry Cockpit (`Windows 11 Dark` default + 14 live themes):** Native PerMonitorV2 vector WPF UI on `.NET 10` (Windows 10 & Windows 11) with brushed-bezel polling-rate & stability tachometers, interactive Xbox / DualSense / M1–M5 visualizers, authentic 1.8.1 interval band graphs + 0–10 score bars for both Mouse and Controller, unified Mouse & Controller timelines, 3-lane USB Timing, Bezier USB Topology Map, and drag-and-drop CPU Core Interrupts.
- **Clean Root Folder (`runtime\` subfolder):** Unzipping `InputLab-v2.0.0-win-x64.zip` shows only `InputLab.exe`, `InputLab.dll`, docs, and a single `runtime\` folder — no scrolling through 470 framework DLLs to find `InputLab.exe`. Still 100 % self-contained (no `.NET` installation required).
- **10-Second Exclusive Fullscreen Measurement Shield:** Hides taskbar, second monitors, and window chrome (`X` close button) during every 10 s test so nothing can disturb high-Hz circular mouse motion or trigger Windows 11 Snap Layouts.
- **Calm 2-Second Stillness Hover Info Boxes:** Tooltips explain every metric and technical term across all tabs, appearing only after the cursor rests still for 2.0 seconds (never popping up or trailing while moving the mouse).
- **Automatic Active Device Detection & Auto-Jump to Result:** Automatically locks onto the moving mouse or active controller without requiring manual `Scan` clicks and jumps straight to the `Result` view after completing a 10 s test.
- **2026 Gaming Hardware & Native COM WMI:** Zero `powershell.exe` spawning (`IWbemLocator` COM), expanded 2026 CPU/USB/mouse/controller tables, SMBIOS 3.7/3.8 (`LPDDR5X`/DDR5), and faster cold startup.

## System requirements & Verification

- Windows 11 or Windows 10, 64-bit (x64). Self-contained: unzip the folder and run `InputLab.exe`.
- **Unsigned (closed-source obfuscated binary, Microsoft-signed runtime DLLs inside `runtime\`).** On first run Windows SmartScreen may show "Windows protected your PC" — click **More info → Run anyway**. With Windows 11 Smart App Control enforced, unsigned apps are blocked without a "Run anyway" button.
- Verify integrity after unzipping: `sha256sum -c SHA256SUMS.txt`.
- Release zip SHA-256 (InputLab-v2.0.0-win-x64.zip, 72,7 MB):
  ```
  29d1188609541b3f3f65c7a61740636a90c605961c9ea1c0cd9f61b5e04caa85  InputLab-v2.0.0-win-x64.zip
  ```
