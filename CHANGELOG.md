# Changelog

## 0.5.0 (2026-12-15)

- The preview draws a rough waveform and spectrogram the moment you select a sound, then sharpens them once the file has loaded
- A quieter volume slider, and Play on a keyboard is now a small keys button next to Play

## 0.4.0 (2026-12-15)

- Cleaner sound details: the values sit in four groups (Sound, Tone, Level, File), and volume is at the end of the play row
- Resizable, hideable side panels: drag an edge to resize, past its minimum to hide, double-click to reset; ⌘/Ctrl \ and ⌘/Ctrl Shift \ toggle them, and the layout is kept between runs
- Buttons have icons and look like desktop buttons, with actions in blue
- Add tag opens a small dialog (or press T): search your tags, most used first, or create a new one
- Medium cards show the category, or Loop / One-shot, under the name
- The table's columns and the toolbar no longer run together or wrap at narrow widths

## 0.3.0 (2026-12-14)

- Reworked sound details: name, waveform and playback at the top, then the actions, then one card per value
- Save edited as…: keep an edited sound as a new file
- Pick sounds from the keyboard: Space picks, Shift+↑↓ picks on the way, Enter keeps only the selected one; P plays
- Basket and Duplicates now sit under Collections in the sidebar, and each duplicate shows its whole folder
- Search: a leading minus leaves a word out (kick -wet), and "choeur" finds "Chœur"
- Search tabs are kept between runs
- Smoother scrolling and resizing in the grid and list
- The list shows the pack's cover art first; the sound map shows the range the sounds span
- Kit is removed, with its step sequencer and its SFZ and Drum Rack export
- Fixes: Space no longer picks sounds hidden by a filter, and restored "Like …" tabs find their sound after a rescan

## 0.2.0 (2026-12-14)

- Free-tier Gumroad keys no longer unlock Premium
- Close the index before deleting the iCloud test's folder (Windows)
- Windows: Drum Rack export (LF checkouts) and library tests' paths
- Portable Windows copy: the update dialog opens the download page
- Fix the Windows index tests that stopped the 0.2.0 release
- E2E: give the play-every-sound test Windows time; failed update uses the new dialog
- Update dialog with notes and Skip; releases and model mirror move to samplibro-public
- End-to-end tests: everyday features, licenses, rescans, watcher, installed release
- End-to-end test: scan, search and play a real sample folder
- README: drop the edition price; point at FREE_LIMIT in code
- Views hand over: one sound menu and sound keys everywhere, clearer labels
- Waveforms shaded by loudness, with a cheaper thumbnail renderer
- Grid cards fill the row's width; play button in the centre
- Start loops at once instead of after decoding them whole

