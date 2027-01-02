## AI Usage Hub for Macro Deck 3 - 1.13.1

### Store review fixes

- Codex CLI usage now starts `codex app-server` with the documented argument (the 1.13.0 build started `codex` without it). The handshake was also checked against the real Codex CLI `0.180.0` app-server.
- Claude Code, Codex and Grok CLIs now start in a fresh private empty working directory per command (owner-only on Unix, removed after the run), never the shared temp folder.
- Generic HTTP/JSON connector: removed the unusable "Cookie header" authentication option, and `Cookie` is rejected as an authentication header name.
- Recaptured the Graph slide with AI Usage Hub 1.13.1: the chart now shows local date/time ticks from Dec 20 to Jan 20 and the "Local time (window start to reset)" caption; slide text and alt text describe the date/time axis.
- Re-rendered the names slide with the corrected **17 providers** count.
- Store copy uses **17 providers** throughout (22 API-key/CLI methods); Portal summary should use "17 providers".

### Providers

- 17 providers with 22 API-key and CLI methods: 2 tested providers (OpenCode Go, Generic HTTP/JSON) and 15 experimental providers with 20 methods.
- Added Grok CLI usage (`grok usage --json`) and Codex CLI usage (`codex app-server` `account/rateLimits/read`) alongside Claude Code CLI usage and Antigravity CLI; removed OAuth-token-reading sign-ins.
- Package `1.13.1` validates with 0 errors / 0 warnings; unit tests: 332 passed.

### Requirements

- Macro Deck 3.0 or newer.
- Builds for Windows x64, macOS arm64 and Linux x64 (framework-dependent on the .NET 10 runtime Macro Deck ships).
