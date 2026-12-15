# Super Productivity Integration for Macro Deck 3

View and manage [Super Productivity](https://super-productivity.com/) tasks, time tracking, and Focus/Pomodoro timers directly from Macro Deck 3.

<a href="https://macro-deck.app/store/com.willianquintino.super-productivity">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png">
    <img alt="Open in the Macro Deck Store" src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Light.png" height="56">
  </picture>
</a>

> This is an independent third-party integration and is not affiliated with or endorsed by Super Productivity.

## Supported platforms and requirements

- **Macro Deck:** 3.0.0 or newer on **Windows (x64)**, **macOS (arm64)**, and **Linux (x64)**. Runs framework-dependent on Macro Deck's bundled .NET 10 runtime.
- **Super Productivity:** Desktop build with the Local REST API enabled (`Settings -> Misc -> Local REST API`).
- **Languages:** English (`en`) and Portuguese (Brazil, `pt-BR`).

## Setup

1. Open Super Productivity and go to **Settings -> Misc -> Local REST API**.
2. Enable the Local REST API server (default address: `http://127.0.0.1:3876`).
3. In Macro Deck, open **Integrations -> Super Productivity Integration** and run the setup flow:
   - **Auto-read local Super Productivity token file (loopback only):** Opt-in mode that reads Super Productivity's `local-rest-api-token` file on demand from your user profile. Restricted strictly to `http://127.0.0.1` and `http://localhost`.
   - **Manual API token:** Copy the access token from Super Productivity (**Settings -> Misc -> Local REST API -> Access Token**) and paste it into the setup flow. Macro Deck stores it encrypted in the host secret store.
4. Optionally expand **Advanced configuration** to customize the **Due soon window (minutes)** (default `60`, range `5` to `1440`).

### Linux Snap and Flatpak note

Sandboxed Super Productivity installations (Snap or Flatpak) store `local-rest-api-token` inside the sandbox container directory rather than `$XDG_CONFIG_HOME/superProductivity/local-rest-api-token`. If you run Super Productivity via Snap or Flatpak, choose **Manual API token** during setup.

## Features

### Deck widgets

All three widgets adapt to `1x1`, `2x1`, `1x2`, and `2x2+` tiles, follow Macro Deck's dark/light theme and standard appearance settings (background color including transparent, accent color, label color, border), and keep stale data dimly visible with an orange `!` indicator if Super Productivity goes offline.

- **Super Productivity Tasks (`sp-tasks-readonly`):** Displays open tasks from `Today`, `All open tasks`, `Inbox`, a specific project, or a specific tag. Tapping `1x1`, `2x1`, or `1x2` tiles opens the interactive Task List modal. `2x2+` tiles include both touch swipe pagination and a clickable `1/N >` header button alongside an `Open` button.
- **Super Productivity Checklist (`sp-tasks-checklist`):** Interactive task list with checkable circles that mark tasks done immediately across all widgets. Supports the same source, sort order (`Today first`, `Due date`, `Priority`, `Newest`), status filter (`All`, `Due`, `Overdue`, `Due or overdue`), text/row scaling (`50%` to `200%`), and pagination options.
- **Super Productivity Active Task (`sp-active-task`):** Shows the currently tracked task, project badge, live client-ticking elapsed timer and progress bar, and active Focus/Pomodoro countdown. Tapping a `1x1` tile (or when inline controls are disabled) runs `toggle-tracking`; `2x1` and `2x2+` tiles with inline controls enabled expose explicit `Stop`/`Start` and `Done` buttons.

### Task list modal (`sp-task-list`)

Opened from a widget tap or the `Open task list` action. Provides:
- **Today**, **Open**, and **Completed** tabs with live counts.
- Inline quick-add bar with a **Today** toggle and duplicate-submit protection.
- Complete/reopen toggle, start/stop time tracking toggle, and two-tap delete confirmation per row.
- In-place edit pane for title, notes, due date (with `Today`, `Tomorrow`, `Next week`, `No date` presets and `-1d`/`+1d` plus `-1h`/`+1h` shifts for timed tasks), priority (`None`, `Low`, `Medium`, `High`), and project (including `Inbox`).

### Actions (9)

| Action ID | Description | Key parameters |
| --- | --- | --- |
| `create-task` | Creates a new task (`isIgnoreShortSyntax: true`). | `title` (required), `notes`, `dueDate` (`YYYY-MM-DD`, `YYYY-MM-DD HH:mm`, `today`, `tomorrow`, `next week`, `+Nd`, `+Nh`), `projectId`, `tagIds` (multi-select), `priority`, `timeEstimateMinutes`, `addToToday` |
| `complete-task` | Completes the selected task, active tracked task, or next open task. | `taskId` (optional) |
| `reopen-task` | Reopens a completed task. | `taskId` (required) |
| `delete-task` | Permanently deletes a task. | `taskId` (required) |
| `open-task-list` | Opens the interactive task list modal on the pressing client. | `initialTab` (`today`, `open`, `completed`) |
| `start-tracking` | Starts time tracking on the selected or next open task. | `taskId` (optional) |
| `stop-tracking` | Stops the currently running timer. | None |
| `toggle-tracking` | Stops if tracking, else starts the selected, last tracked, or next open task. | `taskId` (optional) |
| `sync-now` | Immediately refreshes tasks, projects, tags, status, and focus state. | None |

### Variables (16)

| Variable | Type | Unit / Format | Notes |
| --- | --- | --- | --- |
| `sp_today_open_count` | Numeric | 0 dp | Open tasks matching Today |
| `sp_open_count` | Numeric | 0 dp | Total open tasks |
| `sp_completed_count` | Numeric | 0 dp | Total completed tasks |
| `sp_due_count` | Numeric | 0 dp | Open tasks due today or within the due-soon window |
| `sp_overdue_count` | Numeric | 0 dp | Open tasks past due date or deadline |
| `sp_total_count` | Numeric | 0 dp | All tasks |
| `sp_next_title` | Text | - | Earliest dated or next open task title (`Unavailable` if none) |
| `sp_next_due_at` | Text | Local ISO | Earliest open due date/timestamp (`Unavailable` if none) |
| `sp_next_due_in_minutes` | Numeric | `min` | Floor minutes until earliest due instant; day-only tasks use `23:59` local time (`Unavailable` if none) |
| `sp_current_task_title` | Text | - | Active tracked task title (`Unavailable` when idle) |
| `sp_current_task_project` | Text | - | Active tracked task project or `Inbox` (`Unavailable` when idle) |
| `sp_is_tracking` | Boolean | - | `true` when time tracking is active |
| `sp_current_task_time_spent` | Numeric | Duration (`s`) | Live elapsed time on active task |
| `sp_focus_status` | Text | - | Current Focus/Pomodoro timer status (`Unavailable` when inactive) |
| `sp_focus_remaining` | Numeric | Duration (`s`) | Remaining Focus/Pomodoro time (`Unavailable` when inactive) |
| `sp_connected` | Boolean | - | `true` when connected and authenticated |

### Events (10)

All task and tracking events accept an optional `projectId` trigger filter and emit `taskId`, `title`, `notes`, `dueDay`, `projectId`, and `status`:
- `task-created`, `task-updated`, `task-completed`, `task-reopened`, `task-deleted`
- `task-due`, `task-overdue` (fired at most once per task deadline; notified keys are stored in Macro Deck integration storage)
- `tracking-started`, `tracking-stopped`
- `connection-changed` (emits `connected` and `status`)

## Network communication, privacy, and local file access

- **Network:** The plugin communicates exclusively with the Super Productivity Local REST API URL configured by the user (default `http://127.0.0.1:3876`) with system proxies disabled (`UseProxy = false`) and sends Macro Deck's configured `User-Agent`. No telemetry, analytics, or external cloud calls are made.
- **Opt-in local token file (`fs:user-files`):** Only when the user explicitly selects **Auto-read** mode in setup does the plugin read Super Productivity's `local-rest-api-token` file (`%APPDATA%\superProductivity\local-rest-api-token` on Windows, `~/Library/Application Support/superProductivity/local-rest-api-token` on macOS, or `$XDG_CONFIG_HOME/superProductivity/local-rest-api-token` / `~/.config/superProductivity/local-rest-api-token` on Linux). Auto-read refuses non-loopback hosts, IPv6 `::1`, symlinks/reparse points, files over 1 KiB, and malformed tokens.
- **Secrets:** Manual API tokens are stored encrypted via Macro Deck's host secret store and are never written to logs or plain settings files.

## Local development

Requires the .NET 10 SDK and `MacroDeck.Plugin.Cli` (`3.1.2`):

```bash
dotnet build WillianQuintino.SuperProductivity.slnx -c Release -warnaserror
dotnet test WillianQuintino.SuperProductivity.slnx -c Release --no-build
macrodeck-plugin test --project src/WillianQuintino.SuperProductivity
macrodeck-plugin build --source src/WillianQuintino.SuperProductivity --output ./artifacts
macrodeck-plugin validate --level publication --artifact ./artifacts/com.willianquintino.super-productivity-1.0.0.macroDeckPlugin
```

To regenerate `THIRD-PARTY-NOTICES` after changing dependencies, publish one target with `macrodeck-plugin build` and run the dependency inventory script against `src/WillianQuintino.SuperProductivity/bin/publish/win-x64`.

## Support

If this plugin helps your workflow, you can support ongoing development:

- [Sponsor on GitHub](https://github.com/sponsors/WillianQuintino)
- [Support on Ko-fi](https://ko-fi.com/willianquintino33618)

## License

Licensed under the [MIT License](LICENSE). Third-party software notices are listed in [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES).
