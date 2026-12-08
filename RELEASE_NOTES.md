# InputLab v1.8.1 — fixes for the updater, saved runs, reports and comparisons

**No change to any score.** A run measured with 1.8.0 and one measured with 1.8.1 are scored the same way.

Three reviews of 1.8.0 found places where the updater could lose files, and places where a screen, a report or a
comparison said more than the measurement holds. This release fixes them. The window title now names the version,
so a screenshot says which one you run.

With 1.7.0 or 1.8.0 you need no zip for this one: InputLab offers the update at its next start, or at once on a click
on the version number at the bottom right. With 1.6.0 or older, download the zip one more time.

## Fixed

- **The updater empties only its own folder.** With `IL_LOG_ROOT` set, the update folder sits beside the log folder,
  where a folder named `update` may be someone else's: InputLab now empties it only when its marker file is in it (or
  it is the usual place under `%LOCALAPPDATA%\InputLab`), and refuses to download into a foreign one. The clean-up
  after a start stops once a download begins (1.8.0 could delete a download started in its first seconds).
- **Each update attempt keeps its own backup.** The old files go to `update-backup-<date>-<time>` in the program
  folder; a backup an earlier attempt left, which may hold the only copy of files it could not put back, is never
  deleted.
- **A language that could not be saved** is said so, and no restart is offered (1.8.0 restarted into the old
  language).
- **The report's interrupt lines belong to their own run.** They come from the measurement saved with the run's id;
  1.8.0 took the nearest one in time, which could be another run's. A run measured before 1.8.1 leaves them out.
- **Saved runs show what they hold.** A saved controller graph counts its reports per second from the whole run
  (1.8.0 drew a steady 1,000 reports/s as 538 or 1,469) and draws no 0 % trigger lines for a pad without analog
  triggers. A saved mouse run's plot draws no process marks: they are in the "During run" card, because the plot's
  time axis is the valid intervals added up. A Legacy run's four tiles stay grey, and the mouse CSV keeps the reasons
  an invalid run was saved with.
- **Home** checks the mouse's USB port against its Target Hz, as the USB map does. It says that memory runs faster
  than its rating, or above its type's standard, without calling it XMP/EXPO: a setting by hand gives the same speed,
  and DDR5-6400 is a standard speed. **Copy summary** works only after Home has read the PC.
- **Comparisons judge like with like.** Wireless sets the dropout gaps of runs of different lengths side by side per
  10 s. USB timing's check takes no run saved as invalid as its baseline. Compare keeps runs with USB timing and runs
  with the interrupt trace apart, and re-reads the controller recommendation when another controller is picked.
- **The import** takes the newest runs by when they were measured, not by when their files were last written.

## Honest limits

- A controller run saved before 1.8.1 that kept only part of its reports shows no **Reports per second** graph: it
  does not hold what the graph needs. Every other graph of it is as before.
- A report of a run measured before 1.8.1 shows no interrupt figures, because no saved measurement can be tied to that
  run for sure.
- The five new texts of this release are machine translations, like the rest.
- The update replaces the program files only in a folder that still holds `InputLab.exe` under that name; a renamed
  program is not updated (no message yet). Use the zip then.
- Before the release, 1.8.1 replaced an unpacked copy of the real 1.8.0 zip and started as 1.8.1.

Everything from 1.8.0 still applies — see the README (**Known limitations**, **Is it safe?**).

## System requirements

- Windows 11 or Windows 10, 64-bit (x64); tested on Windows 11 only. Self-contained: the .NET 10 runtime is
  included — unzip the whole folder and run `InputLab.exe`.
- **Unsigned.** On the first run Windows SmartScreen may say "Windows protected your PC" — click **More info → Run
  anyway**. With Smart App Control switched on, Windows blocks the app (there is no "Run anyway").
- USB timing, the interrupt measurement, the interrupt fix, writing a layout and changing or restoring a device's
  power-off permission need administrator rights (Windows asks each time); everything else runs without. Start
  InputLab normally, not as administrator.
- Looking for a new version and updating need the internet, and only they do.

## Verify the download

- The zip's **SHA-256** is on the release page. Check it in PowerShell:
  `Get-FileHash .\InputLab-v1.8.1-win-x64.zip -Algorithm SHA256`
- Inside the zip, `SHA256SUMS.txt` lets you check every file — in git-bash or WSL: `sha256sum -c SHA256SUMS.txt`
- `BUILDINFO.txt` names the source commit, the .NET SDK, the bundled .NET runtime and the pinned obfuscation-tool
  version.
