# InputLab v1.7.0 — updates from inside the app, "During this run" for controllers, and a DualSense tried on hardware

**No change to any score.** A run measured with 1.6.0 and one measured with 1.7.0 are scored the same way.

A tester asked: "is there a way to update without having to install a whole new zip file". From 1.7.0 on there
is: at each start InputLab looks whether a newer release is out, and when there is one a window says so. **Update**
downloads it, checks it and replaces the program files; **Later** leaves everything as it is until the next start.
Versions up to 1.6.0 cannot update themselves, so this one is one more zip.

That look is the one connection InputLab makes itself: a question to GitHub that carries the program's name and
nothing about you, your PC or your runs. Until now InputLab made none at all, and the README said so; it now says
what holds.

The rest: a controller run now shows what else was busy on the PC, System › Interrupts names the USB controller your
gamepad hangs on, a DualSense over a USB cable was tried on hardware, and four fixes came out of an audit and of that
test.

## Added

- **Update from inside InputLab.** A tester asked for a way to update without downloading and unpacking a new zip.
  At each start InputLab now asks GitHub for the latest release. When a newer one is out, a window says so, with
  **Update** and **Later**; otherwise nothing appears. The version number stands at the bottom right of the window,
  and a click on it looks at once. **Update** downloads that release's zip, checks it against the SHA-256 GitHub
  holds for the file and every file in it against the zip's own `SHA256SUMS.txt`, closes InputLab, replaces its
  program files and starts it again as the new version. When a file cannot be replaced, the old files are put back
  and the version you had starts again. Runs and settings are not in the program's folder and are not touched; a
  file you put into that folder yourself stays too. The window never opens while a test runs: then the version
  number reads "Update to …" once the test has ended. A copy built from the sources, or one in a folder Windows does
  not let it write to, says so and opens the release page instead. `IL_UPDATE_CHECK=off` switches off the look at
  the start. Versions up to 1.6.0 cannot update themselves: for them it is one more zip.
- **Controller: "During this run" under the result.** The Mouse tab has shown since 1.3.0 what else was busy on the
  PC during a run and what InputLab itself took; a controller run showed and saved nothing of it. A controller quick
  test now reads the same: Windows' counters are opened during the countdown, read right before the pre-roll and
  right after the stop, never inside the measured window. The Basic page shows it on a card under the
  recommendation — one line in a small window, its lines where there is room, every sentence in the tooltip — and
  the run is saved with it. A run saved before says that it was not recorded. Context only: no score reads it.
- **System › Interrupts names the USB controller your gamepad hangs on.** Only the mouse's USB controller was marked;
  a pad's read "USB controller" like any other, so a layout could move it without a word. Its chip now reads
  "USB · your gamepad" (with the mouse on the same one: "USB · mouse + gamepad"), the layout editor adds the pad's
  name, and the table names it under its USB controller. Only the names change: a suggested layout places every
  device as before, and the measurement is still made with the mouse.

## Changed

- **A DualSense over USB is now tried on hardware.** The PlayStation profile was built but never verified. On
  2026-12-06 a DualSense on a USB cable was recognised, drawn with the PlayStation labels, every button and both
  sticks showed where they belong, and a Stick Motion run measured 250 reports a second, 4.000 ms apart, without a
  gap. The README says so, and what is still untested: its other four tests, Bluetooth, the DualShock 4.
- **Leftovers removed.** A page for a tab without content (every tab has had its own page since 1.3.0), a
  recommendation across several rates that no part of the app ever called, five analysis scripts of the benchmark that
  test builds before 1.5 had, and the last comments that pointed to a planning file that is gone. Nothing you see or
  measure changes.
- **One copy of the steps both quick tests share.** The countdown, the wait of the pre-roll, the check that a capture
  is as long as the run asked for and the colour rule of the headline were written twice, once for the mouse and
  once for the controller, and had begun to differ. Both levels now run the same ones. The measured window itself was
  shared before and is untouched.
- **"No network code" no longer holds; the README says what holds now.** Until now InputLab made no connection of
  its own. The update is the one exception: the question to GitHub which release is the latest (once at each start,
  and on a click on the version number) and the download on a click on **Update**. The question carries the
  program's name and nothing about you, your PC or your runs; InputLab makes no other connection, and with the
  internet blocked it works as before. The release README ("Is it safe?", what it writes, what it never does), the
  notices and the Support window say this now. The notices also no longer name the test packets of the benchmark
  that test builds before 1.5 had.

## Fixed

- **No prompt is announced where Windows does not ask.** USB timing, the interrupt measurement, a fix or a layout,
  Undo, and Restore all for a device said "Windows asks for administrator rights". Where InputLab has those rights
  already — started as administrator, or on a PC whose User Account Control is switched off — Windows asks nothing,
  and the sentence promised a prompt that never came. There InputLab now says that it has the rights.
- **Controller: after a scan the top right names the controller again.** With one controller connected InputLab
  selects it by itself. A click on **Scan** then wrote "Press a button or move a stick on the controller you want to
  use…" over the controller's line at the top right, found that same controller, and left the yellow hint there
  until another controller was picked. The line now shows the controller as soon as the scan has found it.
- **Mouse: a run no longer waits without a limit for the readings beside it.** Before the countdown a mouse run reads
  the PC's state for the report and opens the counters of "During this run". It waited for both as long as they
  took, so one that hung kept the run from ever starting. The controller level gave its reading 5 seconds; the mouse
  level now does the same: a reading that is not there by then is named in the log and the run starts without it.
- **The steps with administrator rights refuse a path that leads through a link.** USB timing, the interrupt
  recording and the step that writes an interrupt layout work in InputLab's own folders and checked a file's path by
  its text. A link placed inside such a folder by another program kept the text and led the write elsewhere, with
  administrator rights. Now the file, every folder on the way and InputLab's folder above them must be real folders
  and files; a link is refused before anything starts. The folder of the saved interrupt settings now also belongs
  to the administrators when another program had made it first. What this does not change: InputLab's own program
  folder is as writable as the place you unpacked it to.

## Honest limits

The update was checked with the real 1.6.0 zip downloaded from GitHub and with a complete replacement of an
unpacked folder, on one PC. A real update from one published version to the next has not happened yet: 1.7.0 is
the first version that can update. If a step fails, the old files are put back and the version you had starts again,
and the zip on the Releases page works as it always did. InputLab is unsigned, as before: the update trusts GitHub
over HTTPS and the SHA-256 GitHub holds for the file, the same trust as a download by hand. The folder keeps its
name after an update, so a folder called `InputLab-v1.6.0-win-x64` may hold a newer version; the version number
at the bottom right is what counts. With the internet blocked for InputLab the look finds nothing, and everything
else works as before.

"During this run" on the controller side was seen with one DualSense and is on the Basic page only. The DualSense
was tried over a USB cable, in the live view and with Stick Motion; its other four tests, Bluetooth and the
DualShock 4 are still unverified. System › Interrupts only names the gamepad's USB controller: a suggested layout and
the measurement are still about the mouse.

The steps with administrator rights were run on one PC after the change, and the refusal of a path through a link is
covered by automated tests with real links. Everything from 1.6.0 still applies — see the README (**Known
limitations**, **Is it safe?**).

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
  `Get-FileHash .\InputLab-v1.7.0-win-x64.zip -Algorithm SHA256`
- Inside the zip, `SHA256SUMS.txt` lets you check every file — in git-bash or WSL: `sha256sum -c SHA256SUMS.txt`
- `BUILDINFO.txt` names the source commit, the .NET SDK, the bundled .NET runtime and the pinned obfuscation-tool
  version.
