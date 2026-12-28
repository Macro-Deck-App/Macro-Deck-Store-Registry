# Usage Meter for Gemini (Macro Deck 3)

<a href="https://macro-deck.app/store/com.sroff.gemini-usage-meter"><img alt="Open in the Macro Deck Store" src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png" height="56"></a>

Out-of-process Macro Deck 3 plugin that tracks your Gemini **5-hour** and **weekly** usage quotas via the local Antigravity CLI (`agy usage --json`), along with reset countdowns, burn rate, estimated runway, Claude/GPT 3rd-party quotas, and local session count.

## Prerequisites

- **Macro Deck 3.1.2+**
- **Antigravity CLI (`agy`)** installed and signed in (`agy login`). No separate API key is required; the plugin invokes `agy usage --json` locally.

## Features

- **Gemini Quota Widget (`gemini-quota`)**
  - Responsive layout for `1x1`, `2x1`, `1x2`, and `2x2` tiles.
  - Visual styles: **Bars** or **Rings**.
  - Percentage mode: **Used %** (default) or **Remaining %**.
  - Automatic color thresholds (green `< 60%`, yellow `60-84%`, red `>= 85%`, customizable).
  - Optional Claude/GPT 3rd-party quota display on `2x2` tiles.
  - Short-press opens a **Quota Details** modal with live reset timers, burn rate, and a manual Refresh button.
- **Variables**
  - `gemini_5h_used_percent`, `gemini_5h_remaining_percent`, `gemini_5h_reset_minutes`, `gemini_5h_reset_text`
  - `gemini_5h_burn_rate_per_hour`, `gemini_5h_runway_hours`
  - `gemini_weekly_used_percent`, `gemini_weekly_remaining_percent`, `gemini_weekly_reset_minutes`, `gemini_weekly_reset_text`
  - `gemini_3p_5h_used_percent`, `gemini_3p_weekly_used_percent`
  - `gemini_local_sessions_count`, `gemini_quota_connected`, `gemini_quota_status`
- **Actions & Events**
  - Actions: `refresh-quota`, `show-quota-details`
  - Events: `quota-refreshed`, `quota-threshold-reached` (triggers at 80% used by default)

## Data & Privacy

The plugin runs `agy usage --json` locally on your machine and counts directories under `~/.gemini/antigravity/brain` to report `gemini_local_sessions_count`. No credentials are stored or transmitted by this plugin.

## Building

```bash
dotnet build -c Release -warnaserror
dotnet test -c Release --no-build
macrodeck-plugin build --source src/GeminiUsageMeter --output ./artifacts
```

## License

MIT
