# InputLab v2.1.0 — Motion Run Validity, Multi-Pad Link Protection, Instant Compare & Controller Startup Speedup

**No change to valid-run scores.** Valid runs measured with 1.8.1, 2.0.0, and 2.1.0 use the exact same delivery scoring formulas (`mouse-delivery-score-v3` and `controller-delivery-score-v1`). Sparse or zero-interval Motion runs without a sufficient positive timing basis are now rejected consistently across Auto-Hz, fixed Target Hz, saved reloads, and Compare.

With **v1.7.0–v2.0.0** you do not need a new zip: InputLab checks for `v2.1.0` at startup (or immediately when you click the version number at the bottom left) and upgrades your folder in place while keeping all your sessions and settings in `Documents\InputLab` untouched.

## What's New in 2.1.0

- **Improved Validity Check for Motion Runs (`Mouse Motion` & `Stick Motion`):** Enforces positive (`dt > 0`) host-timing intervals and a minimum timing basis regardless of Auto-Hz or fixed Target Hz so sparse or zero-interval runs never receive a score or enter Compare rankings, and displays `—` neutrally when timing basis is absent.
- **Protected Two-Pad XInput Slot Links & Pre-Run Selection:** Keeps HID ↔ XInput slot links intact across rapid `A → B → A` switches and overlapping ~6 ms two-pad presses, applies delayed matching XInput reports cleanly, updates the Controller selector on 1-for-1 `A → C` swaps, and preserves a manual Mouse selection (`B`) at test start after recent UI clicks with Mouse `A`.
- **Instant Compare Cohort Updates & Strict File Verification:** Changing device, protocol, regime, or Compare mode immediately updates the ranking (including during Stage 1 preview loading), and clicking a saved run verifies the file on disk and exact `RunId` before opening.
- **~20× Faster First Controller View Open & Near-Zero Live Overhead:** Exact AABB-culled lazy silhouette route tables eliminate the cold first-switch pause when opening the Controller tab, alongside ~0 % idle CPU without a pad, ~0.04 MiB/s live allocations, and ~3.3 ms median UI time on 1,000-session Compare.
- **Live Buttons, Power, Wireless & Capture Reliability:** Resets held mouse buttons on hot-unplug in "All mice" while keeping click history, excludes `DecodeError` reports on the decoded Controller live path, guards late Raw Input callbacks after join timeout and immediate restart, discards superseded System Power reads, and treats a stopped WLAN AutoConfig service or `TooShort` run as missing Wireless basis instead of an all-clear.
- **Translations, 820 × 500 Layout & Consistent 2.1 Version UI:** Completes remaining UI translations across all 10 language catalogs, wraps long chart headers cleanly at `820 × 500`, and derives the Cockpit logo badge and footer short version (`2.1`) directly from `2.1.0`.

## System requirements & Verification

- Windows 11 or Windows 10, 64-bit (x64). Self-contained: unzip the folder and run `InputLab.exe`.
- **Unsigned (closed-source obfuscated binary, Microsoft-signed runtime DLLs inside `runtime\`).** On first run Windows SmartScreen may show "Windows protected your PC" — click **More info → Run anyway**. With Windows 11 Smart App Control enforced, unsigned apps are blocked without a "Run anyway" button.
- Verify integrity after unzipping: `sha256sum -c SHA256SUMS.txt`.
- Release zip SHA-256 (InputLab-v2.1.0-win-x64.zip, 73,1 MB):
  ```
  ed8f34eecf6018c70869ad559987aa3e61f8f830a96258d6848bbc4615169699  InputLab-v2.1.0-win-x64.zip
  ```
