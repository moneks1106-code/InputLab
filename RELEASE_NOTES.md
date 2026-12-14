# InputLab v2.2.0 — 4-State USB Map Diagnostics, Experimental AMD Modes A–D, Pre-Countdown Graphics Snapshot & Two-Barrier Isolation

**No change to valid-run scores.** Delivery scoring formulas (`mouse-delivery-score-v3` and `controller-delivery-score-v1`) and existing CSV export schemas remain unchanged.

With **v1.7.0–v2.1.0** you do not need a new zip: InputLab checks for `v2.2.0` at startup (or immediately when you click the version number at the bottom left) and upgrades your folder in place while keeping all your sessions and settings in `Documents\InputLab` untouched.

## What's New in 2.2.0

- **4-State USB Map Port Diagnostics (`ACTIVE`, `AVAILABLE`, `INTERNAL`, `UNMAPPED`) & All Ports Toggle:** System › USB Map keeps its clean Compact view by default and adds a toolbar toggle to show every logical root-hub and hub port (making empty or firmware-hidden CPU-direct controllers diagnostically visible). Failed IOCTL queries are strictly classified as `UNMAPPED` (never `INTERNAL`), companion-port pairing respects hub boundaries and multi-companions, the Inspector shows the full PCI `Bus:Device:Function` address, and ACPI `_PLD` panel/location hints are clearly labelled as firmware-reported metadata rather than verified physical port assignments.
- **Four AMD GPU Test Modes (`AMD A–D`) — `AMD D – Legacy` Default, `AMD A/B/C` Experimental:** Shown exclusively on AMD GPU systems via a compact mode selector while leaving the normal Mouse Motion test unchanged. `AMD D – Legacy` remains the default continuous render loop. Three new experimental diagnostic modes — `AMD A – Cursor` (native OS cursor hiding via `NativeHide` without GPU load), `AMD B – Present` (blank mask + visible 120 FPS timer-paced rendering), and `AMD C – Hybrid` (`NativeHide` + 120 FPS visible paced rendering) — are included to collect community feedback for deciding which modes to keep, refine, or remove in `v2.3.0`.
- **Universal Pre-Countdown Graphics & Display Snapshot & `RunId`-Linked `.meta.json` Sidecars:** Captures GPU model, driver version, PCIe link speed/width, HAGS, MPO, Windows build, active power plan, reliable vendor clocks/load/power (NVML/ADL where available), driver VSync/Enhanced Sync state, and every active monitor (connector, resolution, exact refresh rate, color depth/format, HDR, FreeSync/G-Sync/VRR, DSC, primary flag, GPU assignment, and active test monitor) in an isolated short-lived subprocess strictly before the 3-second countdown. Separates `Supported`, `Enabled`, and `Active` strictly, outputs `Unknown` for unreliable values, omits serial numbers and personal data, and exports an immutable `.meta.json` sidecar linked by `RunId` alongside every Mouse Run, AMD Run, and USB Timing export (including effective mode, cursor mode, render mode, target FPS, 10 s-window `SwapBuffers/s`, and offscreen-fallback state).
- **Strict Two-Barrier Temporal Isolation & Pre-ETW Game Guard:** Enforces `PRE-READING → BARRIER → 3s WARM-UP → 10s MEASUREMENT → BARRIER → POST-READING` so snapshot helpers, pre-readings, and side-readings finish completely before the 3 s countdown begins (refusing to start a Mouse run if the snapshot helper cannot exit cleanly) and post-readings/export calculations start only after capture finishes completely. ETW recordings (`USB Timing` and `Interrupts`) now also block up front while a game process is running.
- **10-Language Updates & Consistent `2.2` Version UI:** Updates all 10 translation catalogs (`de`, `es`, `fr`, `it`, `ja`, `ko`, `pl`, `pt-BR`, `ru`, `zh-Hans`) for the new USB Map, AMD mode, and ETW guard controls, and derives the Cockpit logo badge and status footer short version (`2.2`) directly from `2.2.0`.

## System requirements & Verification

- Windows 11 or Windows 10, 64-bit (x64). Self-contained: unzip the folder and run `InputLab.exe`.
- **Unsigned (closed-source obfuscated binary, Microsoft-signed runtime DLLs inside `runtime\`).** On first run Windows SmartScreen may show "Windows protected your PC" — click **More info → Run anyway**. With Windows 11 Smart App Control enforced, unsigned apps are blocked without a "Run anyway" button.
- Verify integrity after unzipping: `sha256sum -c SHA256SUMS.txt`.
- Release zip SHA-256 (InputLab-v2.2.0-win-x64.zip, 73.1 MB):
  ```
  e0bc8b597b060755b001074bf117dc6711f93362f07ab61254723b5167503b65  InputLab-v2.2.0-win-x64.zip
  ```
