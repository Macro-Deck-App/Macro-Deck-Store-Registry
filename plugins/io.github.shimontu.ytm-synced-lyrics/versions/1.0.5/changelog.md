## YTM Synced Lyrics v1.0.5

What's new since **v1.0.4**:

- **Cycle alternate lyric matches (`ytm-lyrics-next-match`):** Switch between up to 5 retained LRCLIB matches with a deck button (`0.00s · 2/3` badge and `ytm_lyric_match` variable).
- **Per-track saved sync offsets:** Live offset tweaks are automatically remembered per song in Macro Deck's plugin data folder (`track-offsets.json`) and restored next time you play that track; pressing Reset clears the track's saved offset.
- **Auto-scrolling plain lyrics & cover fallback:** Songs without synced LRC (and unindexed covers) fall back to duration-paced plain lyrics (`Plain ~X/Y` / `Plain? ~X/Y`) with live **Lyrics: Scroll Up** / **Lyrics: Scroll Down** nudging and a per-tile **Auto-Scroll Plain Lyrics** toggle. Cover artists' own synced lyrics are always checked first.
- **Local `.lrc` overrides with hot-reload:** Copy your persistent **Local .lrc Override Folder** path right from widget settings and drop `.lrc` files (`Artist - Title.lrc`, `Title - Artist.lrc`, or `Title.lrc`, typo-tolerant) to override lyrics offline without restarting Macro Deck.
- **More accurate matching & cleaner display:** Better handling for `(with Artist)` dual singers, soundtrack/producer tags, `Artist - Title` YouTube uploads, Enhanced LRC `<mm:ss.xx>` stripping, and blank instrumental interludes.
- **New tile options & output variables:** Added **Compact Mode (Current Line Only)**, **Show Offset / Match Badge**, and five new variables (`ytm_lyric_match`, `ytm_track_title`, `ytm_track_artist`, `ytm_is_playing`, `ytm_lyrics_status`).
- **Reliability & localization fixes:** Fixed a rare stuck-loading stall after unexpected errors, fixed late-duration cache reconciliation, hardened shutdown and Socket.IO/REST recovery, and migrated all action, widget, and settings labels to Macro Deck localization resources.
