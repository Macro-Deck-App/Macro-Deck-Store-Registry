Initial release of the Feishin plugin for Macro Deck.

## What's included

- Connects Macro Deck to Feishin's Remote Control server (host, port, username, password configured in the plugin config flow)
- Integrates with Macro Deck's built-in music player: now playing track/artist/album, playback state, and cover art
- Transport actions: play/pause, next/previous, shuffle, repeat, seek, volume
- **Feishin Volume** widget — thick white slider, no knob
- **Feishin Lyrics** widget — previous/current/next line with fade + slide, long lines wrap instead of truncating
- Variables: `feishin_track`, `feishin_artist`, `feishin_album`, `feishin_status`, `feishin_volume`, `feishin_lyric_previous/current/next`
- Music folder controls for play/pause, next, previous, and volume

## Data and privacy

- No credentials are hardcoded; the Feishin password is entered through the config flow and stored as a Macro Deck secret, and the password field is masked
- Lyrics and cover art are loaded from the media server running behind Feishin (e.g. Navidrome or any other Subsonic-compatible server) using the URL Feishin provides — not over the Feishin WebSocket
- Media-server URLs are redacted in logs (scheme/host/path only), so Subsonic auth parameters never appear in log output that users share when asking for support
- The plugin ships no binaries or symbol files beyond its own runtime assemblies, and no PDBs

## AI disclosure

Developed with AI coding assistance; reviewed and tested before release.
No AI runs inside the plugin, and no AI-generated assets are shipped (the icon is Feishin's official icon).

## Notes

- Package ID: `com.molicherry.feishin-support`
- Repository: https://github.com/M0liCherry/MacroDeck-Feishin
- License: MIT

<img width="1282" height="852" alt="Screenshot 2026-12-08 143232" src="https://github.com/user-attachments/assets/74adef28-4755-45cd-a1da-6a7822735dee" />

<img width="1187" height="88" alt="Screenshot 2026-12-08 143251" src="https://github.com/user-attachments/assets/fe058993-694d-4bf6-8ec1-fceb403032c8" />

<img width="1016" height="744" alt="Screenshot 2026-12-08 143207" src="https://github.com/user-attachments/assets/7b54124c-e1be-4d0f-b9f7-4c5b1f2f9ca5" />
