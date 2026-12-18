# InputLab v2.2.2 — High-Res PNG Capture, Auto Hz Default, AMD Cursor Isolation & USB Map Pluggability

**No change to valid-run scores.** Delivery scoring formulas (`mouse-delivery-score-v3` and `controller-delivery-score-v1`) and existing CSV/JSON export schemas remain unchanged.

With **v1.7.0–v2.2.1** you do not need a new zip: InputLab checks for `v2.2.2` at startup (or immediately when you click the version number at the bottom left) and upgrades your folder in place while keeping all your sessions and settings in `Documents\InputLab` untouched.

## What's New & Fixed in 2.2.2

- **Global `Save PNG` & `Copy PNG` on Every Page:** Added `Save PNG` and `Copy PNG` buttons to the bottom-right footer of every Cockpit page (`Home`, `Pad`, `Mouse`, `System`, `Wireless`, `Themes`, `Language`, `Support`). Captures the complete InputLab Cockpit view at ≥ 2× supersampled vector resolution without Windows title-bar chrome, taskbar overlap, or self-capturing the screenshot controls, and copies both PNG and bitmap formats to the clipboard.
- **`Auto Hz` Default on Every Startup:** Both **Mouse** and **Pad (Controller)** Quick Tests now start cleanly on **Auto Hz** at every launch instead of carrying over a previously picked fixed target rate (such as `1000 Hz` or `8000 Hz`) from `settings.json`.
- **Automatic AMD Radeon Cursor Isolation (`AMD Test A`) & Simplified Mouse Toolbar:** Following community AMD testing, discrete AMD Radeon desktop GPUs now automatically use native Win32 cursor hiding (`NativeHide`, zero artificial OpenGL GPU load) during standard 10-second `Mouse Motion` tests while keeping runs in the normal `Regular` Compare cohort (`IL_SHIELD_CURSOR` overrides remain honored). The temporary `AMD A–D` mode selector and separate `AMD Run` button from `v2.2.0` have been retired.
- **Clear Non-Pluggable Port Classification on `System › USB Map`:** Distinguishes pluggable USB sockets and case headers from fixed internal or chip-only ports where you cannot physically plug a mouse in — with dashed card borders and Bezier wires, a 4-state bottom canvas legend, plain-language Inspector notes, and classifying downstream ports of soldered internal motherboard hubs as `INTERNAL` instead of phantom `AVAILABLE` sockets.
- **Cleaned Up `.md` Reports & Updated 10-Language Catalogs:** Exported Markdown reports no longer print a manual `| DPI |` setup row, and all 10 language catalogs (`de`, `es`, `fr`, `it`, `ja`, `ko`, `pl`, `pt-BR`, `ru`, `zh-Hans`) are updated for the new screenshot and USB Map strings.

## System requirements & Verification

- Windows 11 or Windows 10, 64-bit (x64). Self-contained: unzip the folder and run `InputLab.exe`.
- **Unsigned (closed-source obfuscated binary, Microsoft-signed runtime DLLs inside `runtime\`).** On first run Windows SmartScreen may show "Windows protected your PC" — click **More info → Run anyway**. With Windows 11 Smart App Control enforced, unsigned apps are blocked without a "Run anyway" button.
- Verify integrity after unzipping: `sha256sum -c SHA256SUMS.txt`.
- Release zip SHA-256 (InputLab-v2.2.2-win-x64.zip, 73.2 MB):
  ```
  19b19cbc0364f45f763d080b6873904832505b272aed4b6634f1fb72ee0407f2  InputLab-v2.2.2-win-x64.zip
  ```
