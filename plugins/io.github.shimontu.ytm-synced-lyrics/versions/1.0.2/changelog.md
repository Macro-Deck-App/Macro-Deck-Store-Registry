## What's New

### Live Offset Controls (Standalone Deck Actions)
Added three deck actions under **YTM Synced Lyrics** to fine-tune lyric timing during playback:
- **Lyrics Offset -0.25s** (`ytm-offset-decrease`) — shifts synced lyrics 0.25 seconds later across active tiles.
- **Lyrics Offset +0.25s** (`ytm-offset-increase`) — shifts synced lyrics 0.25 seconds earlier across active tiles.
- **Lyrics Offset Reset** (`ytm-offset-reset`) — resets the shared runtime offset to `0.00s`.

The runtime offset is thread-safe, updates active tiles immediately, and clamps combined offsets between `-15.00s` and `+15.00s` (any per-tile **Sync Offset** set in widget configuration remains added on top).

### Output Variable & On-Tile Readout
- Added **`ytm_lyric_offset`** alongside `ytm_lyric_prev`, `ytm_lyric_current`, and `ytm_lyric_next`. Bind a button label to `{ytm_lyric_offset}` to display the live shared offset directly on a deck button.
- Added a small, dimmed offset readout beneath the lyric lines on the widget tile (`0.00s`, `+0.25s`, `-0.25s`).

## Review Fixes & Improvements
- **Macro Deck Store badge:** Added the official **Open in the Macro Deck Store** badge near the top of `README.md`.
- **Host-managed token storage:** Moved YTMDesktop token storage in `src/YtmSyncedLyrics/Services/YtmDesktopClient.cs` from `%APPDATA%\YtmSyncedLyrics\token.txt` to `MACRO_DECK_PLUGIN_DATA_DIRECTORY\token.txt` (with an in-memory fallback if unavailable) and updated `README.md` and `INSTALL.md` to match.
- **Manifest & release alignment:** Updated `src/YtmSyncedLyrics/manifest.json` to `1.0.2` to match the `v1.0.2` tag and included the Gemini AI declaration.
- **Wording & SDK fixes:**
  - Corrected **earlier / later** descriptions across the offset actions, `Sync Offset (seconds)` setting, and docs to match playback timing math (positive values show lyrics earlier; negative values show them later).
  - Replaced non-interactive `UiButton` container usage with standalone `IActionDefinition` deck actions.
  - Added null guards in `LyricsTileSession.Dispatch` and `LyricsConfigSession.Dispatch`, clearing the `CS8604` build warning.
  - Updated `README.md` and `INSTALL.md` with the new deck actions, clamping rules, and `ytm_lyric_offset`.

## Requirements
- **Macro Deck 3** (`>=3.0.0-0`)
- **.NET 10 runtime** (`FrameworkDependent`; `win-x64`, `osx-arm64`, and `linux-x64`)
- **YouTube Music Desktop App 2.0.6+** with **Companion Server** enabled (default port `9863`, configurable)

## Installation
Download the `.macroDeckPlugin` file attached to this release, drag it into **Macro Deck 3** (or install via the Extension Manager), and restart Macro Deck 3. Because manually downloaded packages are unsigned, Macro Deck prompts you to confirm the installation. *(If you previously installed a Store-signed build, update through the Macro Deck Store instead.)*
