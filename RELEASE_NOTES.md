# InputLab v2.2.1 — Hotfix: Honest SMBIOS Memory-Profile Reporting (Issue #2)

**No change to valid-run scores.** Delivery scoring formulas (`mouse-delivery-score-v3` and `controller-delivery-score-v1`) and existing CSV/JSON export schemas remain unchanged.

With **v1.7.0–v2.2.0** you do not need a new zip: InputLab checks for `v2.2.1` at startup (or immediately when you click the version number at the bottom left) and upgrades your folder in place while keeping all your sessions and settings in `Documents\InputLab` untouched.

## What's Fixed in 2.2.1

- **Fixed False `XMP/EXPO probably off` Warnings on Home (GitHub Issue #2):** SMBIOS Type 17 reports only a module's `Speed` and `Configured Memory Speed`, never whether XMP or EXPO is enabled in the BIOS. Many ASUS, MSI, and Gigabyte boards (both AMD AM5 EXPO and Intel XMP) populate both SMBIOS fields with the active profile speed (such as `6,000 / 6,000 MT/s` or `8,000 / 8,000 MT/s`), and a lower memory clock can also be chosen intentionally for stability.
  - Configured speed above reported SMBIOS module speed (e.g. `4,800 → 6,000 MT/s`): green **`Memory 6,000 MT/s`** (explicitly noting an XMP/EXPO profile or manual setting).
  - Matching SMBIOS fields, unknown module speed, or intentional lower clocks above JEDEC boot defaults (e.g. `6,000 / 6,000`, `8,000 / 8,000`, `8,000 / 6,000`, `unknown / 6,000`): neutral **`Memory <MT/s>`** with zero Readiness penalty and zero false issues (higher clock rates alone are never interpreted as confirmed profile status).
  - Configured speed below reported module speed at base JEDEC boot clocks (e.g. `8,000 → 4,800 MT/s`): neutral **`Below reported module speed`** info notice with zero Readiness penalty and no claim that XMP/EXPO is disabled.
  - Unreadable configured speed: **`Not readable`** (`XMP/EXPO ?`).
- **Updated 10-Language Catalogs:** Added translations for the new neutral memory-profile notices across all 10 languages.

## System requirements & Verification

- Windows 11 or Windows 10, 64-bit (x64). Self-contained: unzip the folder and run `InputLab.exe`.
- **Unsigned (closed-source obfuscated binary, Microsoft-signed runtime DLLs inside `runtime\`).** On first run Windows SmartScreen may show "Windows protected your PC" — click **More info → Run anyway**. With Windows 11 Smart App Control enforced, unsigned apps are blocked without a "Run anyway" button.
- Verify integrity after unzipping: `sha256sum -c SHA256SUMS.txt`.
- Release zip SHA-256 (InputLab-v2.2.1-win-x64.zip, 73.1 MB):
  ```
  e28ab46c2a571da519640f1fda8735915c2720fb5033c94da1d62f8592bdaf07  InputLab-v2.2.1-win-x64.zip
  ```
