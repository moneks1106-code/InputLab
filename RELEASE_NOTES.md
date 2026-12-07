# InputLab v1.8.0 — now in ten more languages: German, Spanish, French, Italian, Polish, Portuguese (Brazil), Russian, Japanese, Korean and Chinese (Simplified)

**No change to any score.** A run measured with 1.7.0 and one measured with 1.8.0 are scored the same way, in every
language.

Many of you asked for InputLab in your own language. From 1.8.0 on it comes in eleven: English, Deutsch, Español,
Français, Italiano, Polski, Português (Brasil), Русский, 日本語, 한국어 and 简体中文. It starts in Windows' display
language when it has that one, otherwise in English, so after the update it may greet you in your own language. The
language button at the bottom right of the window, left of the version number, or the one on Home's top row picks
another, English included.

The translations are machine translations. If a sentence reads wrong or strange in your language, tell me on the
InputLab Discord or in an issue here (a screenshot is enough), and it gets fixed in the next version. What you send
me stays readable for me: the log, exported files, the .md report and Home's **Copy summary** stay English in every
language.

With 1.7.0 you need no zip for this one: InputLab offers the update at its next start, or at once on a click on the
version number at the bottom right. With 1.6.0 or older, download the zip one more time.

## Added

- **InputLab in ten more languages.** Testers asked for InputLab in their own language. The interface now comes in
  English, Deutsch, Español, Français, Italiano, Polski, Português (Brasil), Русский, 日本語, 한국어 and 简体中文.
  The default is "Same as Windows": Windows' display language where InputLab has it, otherwise English. The
  language button at the bottom right of every level, left of the version number, and the one on Home's top row
  ("Language: English") pick another; a pick applies after a restart, which InputLab offers, and nothing is picked
  while anything measures. The translations are machine translations, made with a glossary per language and a
  check of what the important sentences mean; no native speaker has read them yet, and corrections are welcome.
  The names of the tests (Mouse Motion, Stick Motion, …) stay English, and so do the log, exported files, the .md
  report and Home's **Copy summary**, so a result sent for help reads the same in every language. What InputLab
  saves is saved as before: a run measured in one language opens in every other with the same numbers. Chinese,
  Japanese and Korean draw with Windows' own font for their script (Microsoft YaHei UI, Yu Gothic UI, Malgun
  Gothic). `IL_LANGUAGE` sets the language for every start while it is set, without saving it.

## Changed

- **Buttons and labels make room for longer words.** A button or label of fixed width grows where a translation
  needs it, and lines that put an English word into a sentence became whole sentences, one per case. Apart from the
  two language buttons, InputLab in English looks and reads as in 1.7.0.

## Honest limits

The translations were made by machine, with a glossary per language and a check of what the important sentences
mean. No native speaker has read them yet: some wording will be stiff, and a term may differ from the one you are
used to. A few texts are still English in a translated interface: rare error messages of USB timing and of System ›
Interrupts, some notes under a controller result, some labels inside the charts, month names in dates ("6 Dec"),
numbers above a thousand (written 2,000, as in English), and the comparison line and tooltips on **Compare**. In
Korean a long line can break inside a word, and in the smallest window a few translated texts are cut off.

This is the first update from one published version to the next. Before the release, the new version replaced an
unpacked copy of the real 1.7.0 zip and started as 1.8.0. If a step fails on your PC, the old files are put back and
the version you had starts again, and the zip on the Releases page works as it always did. The folder keeps its
name, so a folder called `InputLab-v1.7.0-win-x64` holds 1.8.0 after the update: the version number at the bottom
right is what counts.

Everything from 1.7.0 still applies — see the README (**Known limitations**, **Is it safe?**).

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
  `Get-FileHash .\InputLab-v1.8.0-win-x64.zip -Algorithm SHA256`
- Inside the zip, `SHA256SUMS.txt` lets you check every file — in git-bash or WSL: `sha256sum -c SHA256SUMS.txt`
- `BUILDINFO.txt` names the source commit, the .NET SDK, the bundled .NET runtime and the pinned obfuscation-tool
  version.
