<img src="bandbox-logo.svg" alt="BandBox" width="420">

A chiptune music maker that runs in your browser. BandBox is an unofficial mod of [UltraBox](https://github.com/ultraabox/ultrabox_typescript).

- `index.html` is the whole app. You can use it online or download it and open it offline.
- `player.html` is the song player, used by shared players and embeds. It loads built-in samples from `index.html`, so keep them in the same folder.
- `help.html` has questions, answers and patch notes.
- `manifest.json`, `icon.png` and `preview.png` are for the Home Screen icon and link previews. `bandbox-logo.svg` is the logo.

## What's different from UltraBox

- **Studio layout:** tracks and clips on top, with the note editor docked below
- **Clips** that show their notes and can be dragged to move or copy
- **Track mixer:** volume, pan, mute and solo for each track
- **Section labels** above the timeline, like "verse" and "chorus"
- **My Instruments**, for saving your own sounds and using them in any song
- **Chord helper** that builds progressions in the key you pick
- **Metronome** with a count-in
- **Track export**, with every track as its own .wav file
- **Humanize** to make notes sound less mechanical
- **Its own BandBox theme**, plus 12 more new themes
- **AbyssBox presets**, plus phaser and ring modulation effects
- **Main volume up to 200%**, which can also be used when exporting

## Sharing songs

Song links open in this copy of BandBox. Links from UltraBox can be opened with **File > Open Song Link...**

**File > View in Song Player** opens a song in a simple player, and **File > Copy HTML Embed Code** gives you a player to put on another website.

## Credits

- [BeepBox](https://www.beepbox.co) by John Nesky
- [UltraBox](https://ultraabox.github.io) by Neptendo, Main and community members ([full credits](https://ultraabox.github.io/credits.html))
- Presets and effects from [AbyssBox](https://choptop84.github.io/abyssbox-app/) by choptop84 and contributors

See `LICENSE.txt` for license details.
