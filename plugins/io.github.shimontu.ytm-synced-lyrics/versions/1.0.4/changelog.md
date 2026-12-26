## YTM Synced Lyrics v1.0.4

What's new since **v1.0.2**:

- **More accurate lyric matches:** Improved matching for multilingual and dual-script titles, remasters, collaborations, instrumental tracks, and bands with symbols in their name (such as *Simon & Garfunkel* and *Tyler, The Creator*), with fewer covers, live/remix mismatches, and broken or out-of-range lyrics.
- **Faster, smoother playback:** The active lyric line updates faster on variable-bound buttons, rapid track skipping stays responsive without redundant reloads, and recently played songs load from cache without extra requests.
- **Better error recovery:** Temporary network failures and LRCLIB rate limits automatically wait and retry instead of getting stuck or mislabeling songs as instrumental.
- **YTMDesktop re-pairing:** Your pairing token now lives in Macro Deck's plugin data folder instead of `%APPDATA%\YtmSyncedLyrics`, so you may need to re-approve the connection in YTMDesktop once after updating.
- **Updated data sent to LRCLIB:** Lookups now include track **album** and **duration** (alongside title and artist) on `/api/get` and `/api/search` to improve match accuracy.
