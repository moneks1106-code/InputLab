# InputLab v1.6.0 — a USB map that tells chipset from processor by the PCI path, one list on Home, and fixes from your reports

**No change to any score.** A run measured with 1.5.0 and one measured with 1.6.0 are scored the same way.

A tester sent the USB map of an AM4 board with an X570 chipset: InputLab showed all three USB controllers as
"CPU · probably". One is the processor's; two are the chipset's. The X570's own controllers carry the same PCI id as
the Ryzen 3000 / 5000 processor's, and InputLab had looked at that id only. 1.6.0 reads the PCI bridges above each
controller first, so the chipset's controllers are shown as the chipset's, on AM4, AM5 and Intel boards.

The rest: Home opens one list of everything to fix and to look at, **Restore** on System › Power keeps what it could
not put back, a mouse run that could not be saved asks to retry, errors that left no trace reach the log, and the AMD
GPU test run (experimental) now keeps a Radeon busy the way GPU-Z's render test does.

## Added

- **Home: one list of what to fix and to look at.** A tester asked to click "6 to look at" and get one list. The
  lines to fix and to look at sat in five boxes and the BIOS card. A click on the top of Home (the pills "to fix ›" and
  "to look at ›") now opens all of them in one window: what to fix first, then what to look at, in Home's order, each
  with its sentence and source. A line with › closes the window and opens what it opens on Home (System › Power,
  System › Interrupts, Before you measure). Before a reading, or with nothing to fix or to look at, the top does not react to a click.

## Changed

- **AMD GPU test run (experimental): the graphics card is now kept busy without a pause, as GPU-Z's render test keeps
  it.** The run drew one tiny picture a millisecond off every screen. On a PC with a Radeon RX 7900 XT that changed
  nothing: with the AMD GPU test run, as with Start Quick Test, 1,950 to 2,900 reports a second reached InputLab from a
  mouse set to 4,000 and to 8,000 Hz, and Windows' dwm.exe took a whole processor core. With GPU-Z's render test
  drawing beside the run, the same mouse delivered 4,000 and 8,000 a second and scored 9.8 to 10. That test draws
  without a pause and shows what it draws. The AMD GPU test run now does that too, with nothing to see: the second copy
  of InputLab draws small pictures without a pause and shows every sixteenth of them, without waiting for the monitor,
  in a window that lies outside your screens but for one dark pixel in a corner. It takes about one processor core. It
  starts before the countdown, as before, and now ends a second after the run instead of right at its end. Whether
  this does for a Radeon what GPU-Z's test does is still to be shown on such a card. The report says how many pictures
  a second were drawn and how many were shown. Start Quick Test measures as before, with the card left alone. For
  telling apart what a Radeon needs: `IL_GPU_AWAKE=busy` draws without a pause off every screen and shows nothing,
  `IL_GPU_AWAKE=paced` the tiny picture a millisecond as before, `IL_GPU_AWAKE=shown` shows the button on any PC,
  `IL_GPU_AWAKE=off` hides it.
- **The AMD GPU test run's button is on the Mouse page only where a Radeon graphics card draws the desktop.** It was
  also there on a PC whose screen hangs on an AMD processor's own graphics. What an idle card does to mouse reports
  was seen on Radeon cards only (RX 7900 XT, RX 7900 XTX, RX 9070 XT). Which adapter is a processor's own graphics is
  told from its name, as on Home; Home now also knows "Radeon 8060S Graphics" and "Radeon R7 Graphics" as such.
- **README: one table of the environment variables InputLab reads** (ten; they were named in three places or only in
  the code).

## Fixed

- **USB map: the USB controllers of an X570 chipset are no longer shown as the processor's.** On a tester's AM4 board
  (Ryzen 7 5700X, X570) the map showed three controllers as "CPU · probably". One is the processor's; two are the
  chipset's. The map told an AMD controller's place from its own PCI id, and the X570's controllers carry the id of
  the Ryzen 3000 / 5000 processor's (1022:149C). The map now reads the PCI bridges above each controller first, from
  the device tree and its location path: a chipset's bridge above it (the X570's switch, a Promontory port) makes it
  the chipset's; a controller directly behind the processor's internal bridge is the processor's; an AMD controller
  behind any other switch is the chipset's. My own AM5 board reads as before (three in the CPU, one in the
  chipset). On Intel the chipset's and the processor's own controllers are told as before; an Intel controller behind
  PCI bridges (a Thunderbolt controller on the board, on a card or in a dock) is now shown as an add-on controller,
  no longer as the chipset's. For a separate controller (ASMedia, VIA, Renesas, Fresco Logic, Intel Thunderbolt) the
  reason now also says, where the path tells it, whether it hangs on the chipset or on the processor's own PCIe
  lanes. The reason of every controller names the bridge or the path it was told from; "probably" stays.
- **USB map: a device whose port Windows does not name in its location text keeps its port number** from its location
  path ("…#USB(3)#USB(4)" is port 4).
- **System › Power: Restore said "Restored" although a part of the device was not put back.** **Don't allow** switches
  a device and the hubs it sits on, and saves the original of each. When one of them was not connected at the moment
  of the restore (a hub unplugged, the mouse on another port), **Restore** and **Restore all** put back the rest, said
  "Restored" and deleted the whole saved original: the missing part kept "may not switch off", and nothing was left to
  undo it. The step with administrator rights now says for each part whether Windows showed it and kept the state.
  What was put back is taken off the saved original; what was not stays saved and is named in the message, and
  **Restore** and **Restore all** stay on offer until it is back as well. When that step could not say what it did,
  the whole original is kept, as before.
- **System › Power: restoring two devices on one hub card by card could leave the hub switched.** With a mouse and a
  keyboard on the same hub and **Don't allow** on both, the keyboard's saved original held the hub as the mouse's
  change had left it. **Restore** on the mouse's card and then on the keyboard's wrote that state: the hub stayed
  "may not switch off" although Windows was allowed to switch it off before InputLab's first change. Only
  **Restore all** got this right. Each card's **Restore** now gives a shared hub the state it had before the first
  change, in either order and also with originals saved by 1.5.0, and says so when another changed device sits on that
  hub.
- **System › Power: a second "Don't allow" on a device saved no original for what it switched.** Once an original for
  a device was saved, a later **Don't allow** saved nothing more. After the device had moved behind another hub it
  switched that hub too, and **Restore** did not put it back. A later change now adds the original of every part it
  switches to the saved one; what was saved before is never replaced. A change that Windows did not make for a part
  (it was unplugged in between) leaves no original for that part behind.
- **System › Power: after renaming the PC every saved original was out of reach.** An original is marked as this PC's,
  so that another PC's originals (Documents synced) are left alone. The mark came from the PC's name: after a rename
  **Restore all** was gone and a card's **Restore** said the original belonged to another PC. The mark now comes from
  the id Windows gives the installation, which a rename does not change; the file still carries neither that id nor
  the name. Originals saved by 1.5.0 or earlier are taken over when System › Power is opened on the PC under the name
  they were saved with. If you renamed the PC before this update, they are still in `power-restore.json` and are
  found again once the PC has its old name. Another PC's originals are left alone, as before.
- **Mouse: a run that could not be saved was dropped.** When the save folder was blocked (OneDrive, Controlled Folder
  Access, a full disk), the Mouse page wrote "NOT saved to history" into the status line and the run was gone: not in
  Compare, and its report could not be exported. The controller level has asked "Retry saving this run?" in that
  case for a long time. The Mouse page now asks the same, as often as you choose Retry; saved on a retry, the run is
  in the history and its report can be exported.
- **Mouse: "The mouse delivered about 2,000 reports per second … The target may not match the mouse's polling-rate
  setting" blamed the setting when it was right.** On a PC with a Radeon RX 7900 XT a mouse set to 8,000 Hz sent
  that fast and Windows passed on a quarter of its reports; the text said to lower Target Hz. InputLab sees what
  reaches it, not what the mouse sent. The text now says how many reports a second reached InputLab and names both
  causes, and "What to do" says how to tell them apart: check the polling rate in the mouse's own software, and if it
  is right, run the test from the USB timing tab, which shows whether the reports reached the USB controller.
- **Errors that left no trace are in the log.** In 33 places an error went only to the debugger's window, which a
  released build does not have: a controller quick test that failed, a setting that could not be loaded or saved, a
  report that could not be exported, a saved run that could not be loaded or deleted, and readings of the PC that
  failed (system context, device tree, USB map, device power states). They are now written to
  `%LOCALAPPDATA%\InputLab\logs\inputlab.log`, so a report from a user can be looked into.

## Honest limits

The USB map's new rule was built from the tester's screenshots and the known layout of the X570, and checked in tests
on device trees written for an X570, a B450 / B550, an AM5 board and Intel boards, and on one real AM5 PC. It has not
yet run on the tester's X570 board or on a real Intel PC before this release. Where a controller sits stays an
estimate, and the map still says "probably". If your map shows a controller in the wrong place, please send a
screenshot of System › USB map.

The AMD GPU test run is experimental. Whether it does for a Radeon what GPU-Z's render test does is still to be shown
on such a card; while it runs it takes about one processor core. Start Quick Test measures as before, with the card
left alone.

The fixes on System › Power are covered by automated tests on saved originals; a value that Windows or another program
changed has no saved original and is not touched. Everything from 1.5.0 still applies — see the README (**Known
limitations**, **Is it safe?**).

## System requirements

- Windows 11 or Windows 10, 64-bit (x64); tested on Windows 11 only. Self-contained: the .NET 10 runtime is
  included — unzip the whole folder and run `InputLab.exe`.
- **Unsigned.** On the first run Windows SmartScreen may say "Windows protected your PC" — click **More info → Run
  anyway**. With Smart App Control switched on, Windows blocks the app (there is no "Run anyway").
- USB timing, the interrupt measurement, the interrupt fix, writing a layout and changing or restoring a device's
  power-off permission need administrator rights (Windows asks each time); everything else runs without. Start
  InputLab normally, not as administrator.

## Verify the download

- The zip's **SHA-256** is on the release page. Check it in PowerShell:
  `Get-FileHash .\InputLab-v1.6.0-win-x64.zip -Algorithm SHA256`
- Inside the zip, `SHA256SUMS.txt` lets you check every file — in git-bash or WSL: `sha256sum -c SHA256SUMS.txt`
- `BUILDINFO.txt` names the source commit, the .NET SDK, the bundled .NET runtime and the pinned obfuscation-tool
  version.
