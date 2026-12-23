## What's New

### More Accurate Lyric Matching (Tiered LRCLIB Cascade)
Replaced the single free-text `q=` lookup with a sequential cascade that checks stricter matches first and stops at the first reliable synced lyric hit:
1. **Exact `/api/get` with album and duration** (`get-album`)
2. **Exact `/api/get` without album** (`get-no-album`)
3. **Structured `/api/search`** using `track_name` and `artist_name` (`search-structured`)
4. **UGC & collaboration fallbacks:** splits `Artist - Song` / `Artist-Song` uploads (and reversed spaced `Song - Artist` titles) while leaving hyphenated titles like `Anti-Hero` and `Blink-182` intact, and retries with the primary artist for multi-artist credits
5. **High-confidence broad `q=` fallback:** reserved final step (up to 2 calls) to recover tracks missed by structured matching without letting unrelated covers slip in

### Stricter Candidate Scoring & Cover/Version Protection
- Added `LyricMatcher` with Unicode/apostrophe/ampersand normalization, token + Levenshtein similarity, word-boundary version-tag checks (rejecting mismatches on `live`, `acoustic`, `remix`, `slowed`, `sped up`, `nightcore`, `cover`, `karaoke`, `demo`, `instrumental`, `unplugged`, `orchestral`, `reprise`, `a cappella`, and `mashup`), and tribute/karaoke artist filtering.
- Kept `(Live - 2011 Remaster)` and `(Official Live Video)` intact when stripping YouTube upload noise so version tags are not accidentally erased.
- Enforced hard acceptance gates on the strict cascade (duration diff `<= 10.0s`, title `>= 0.70`, artist `>= 0.60`, score `>= 65.0`) and tighter gates on the broad fallback (synced lyrics only, known duration within `<= 6.0s`, title `>= 0.85`, artist `>= 0.75`, score `>= 85.0`, plus strict rejection of `radio edit`/`extended` mismatches).
- Allowed un-hyphenated embedded-artist recovery only on the broad fallback when the full candidate artist name (`>= 4` chars) appears verbatim in the title with remaining title similarity `>= 0.90` and duration within `<= 3.0s`.

## Fixes & Reliability
- Added `Album` support to `YtmPlaybackState` in `YtmDesktopClient.cs` (reading `video.album` from YTMDesktop Socket.IO and REST payloads) and passed it into `LyricsEngine.LoadTrackAsync`.
- Added duration-bucketed cache keys, a `12s` HTTP timeout, `250ms` inter-request pacing, and HTTP `429` / `503` `Retry-After` backoff (stopping the cascade immediately when throttled).
- Treated exact `/api/get` instrumental hits as authoritative so the cascade does not fall through to vocal covers.
- Added `tests/YtmSyncedLyrics.Tests/LyricMatcherTests.cs` covering title cleaning, UGC splitting, version-tag/tribute rejection, broad fallback thresholds, and mocked HTTP cascade behavior.

## Requirements & Privacy
- **Macro Deck 3** (`>=3.0.0-0`), **.NET 10 runtime**, and **YouTube Music Desktop App 2.0.6+** with **Companion Server** enabled (default port `9863`).
- Connects only to `127.0.0.1:<port>` locally and `https://lrclib.net` (`/api/get` and `/api/search`) for synced lyrics; pairing tokens remain stored only in `MACRO_DECK_PLUGIN_DATA_DIRECTORY\token.txt`.
