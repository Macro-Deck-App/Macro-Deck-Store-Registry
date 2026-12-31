<a href="https://macro-deck.app/store/com.sarti2004.musedeck"><img alt="Open in the Macro Deck Store" src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png" height="56" align="right"></a>

# MuseDeck

An unofficial extension to control MuseScore Studio 4.7+ from Macro Deck 3.

## Actions

| Action |  |
|---|---|
| Run command | Runs a MuseScore command, e.g. `note-input`, `pad-note-4` or `action://undo`. |
| Run plugin | Runs a MuseScore plugin chosen by name. The list shows the plugins enabled in MuseScore under Home → Plugins. |
| Open recent file | Opens the score at a position (1–10) in MuseScore's recent files list. |
| Show palettes | Opens the **MuseScore palettes** profile on the deck the button was pressed on. |

## Palettes Profile

The **MuseScore palettes** profile mirrors the Palettes panel of the MuseScore window in use, including your own palettes and items, and leaving out hidden ones. Open a palette, then press an item to apply it to the selection in the score. **Exit** returns to where the deck was before.

## Widget

**MuseScore score** shows the active window's score: title, composer, duration, page and bar counts, with Play, Stop, Note input and Palettes buttons. Palettes opens the **MuseScore palettes** profile on the deck it was pressed on.

## Variables

Note: Variables follow  cursor during note input and selection. With nothing selected they keep the last position (except `musescore_selected_duration` and `musescore_selected_dots`, which need selected notes or rests). They don't follow playback.

## Settings

**Bridge port** (default `8094`): the port MuseDeck listens on. After changing it, MuseDeck rewrites the installed bridge; reopen MuseScore.

## Credits

The palette use symbols of [MuseScore Studio](https://github.com/musescore/MuseScore), and contains images made with the following fonts:  Leland, Bravura, Edwin, MusescoreIcon and FreeSans, not the font itself. They keep those fonts' licences; see [CREDITS.md](CREDITS.md).

## License

MIT License, except for the palette icons. See [LICENSE](LICENSE).
