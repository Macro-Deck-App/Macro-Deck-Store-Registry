# Workspace Modes for Macro Deck 3

Switch your work context with one button press. A mode is a named set of programs and web pages: activating it
opens the programs that belong to it, closes the other programs you listed (gracefully by default), and shows
the active mode on the deck.

<a href="https://macro-deck.app/store/com.willianquintino.workspace-modes">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png">
    <img alt="Open in the Macro Deck Store" src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Light.png" height="56">
  </picture>
</a>

## Supported platforms and requirements

- Macro Deck 3 on Windows x64, macOS arm64 or Linux x64.
- Windows is tested on a real desktop. macOS and Linux are covered by unit tests and CI only; graceful close on
  those systems uses `osascript` quit (macOS) and `SIGTERM` (Linux).
- English and Portuguese (Brazil).

## What it does

**Programs are user-configured.** The plugin only starts and closes programs that you add on its settings pages.
Programs you did not list are never touched. Nothing is launched until you press a button (or **Activate now**) for
a mode.

When a mode is activated:

1. Every listed program that is running, enabled, not part of the mode and not marked **Never close** is asked to
   close (only when the mode has **Close other programs** on).
2. The programs of the mode that are not running yet are started, each after its optional delay.
3. The mode's web pages open in the default browser (`http` and `https` only).
4. The action waits until each closing program exits, up to that program's close timeout. Programs that are still
   running then are force closed only if force close applies (see below); otherwise they are reported, for
   example `OBS did not close`. A program that is still running shortly after a force close (for example, when
   the system denies the kill) is reported the same way.

### Closing programs

- **Graceful by default.** On Windows the plugin sends a close request (`WM_CLOSE`) to every visible top-level window
  of the program, the same as clicking its close button. Programs can still ask to save work. On macOS it asks the
  app to quit through AppleScript; on Linux it sends `SIGTERM`.
- **macOS Automation permission.** The first time the plugin asks an app to quit, macOS asks whether Macro Deck may
  control that app (Automation, Apple Events). If you deny it, graceful close fails for that app and it is reported
  as still running; allow it later under System Settings, Privacy & Security, Automation. Close arguments for an app
  bundle run the bundle's own executable, so they reach the copy that is already running.
- **Close arguments.** Some programs exit cleanly when started again with a special argument (for example
  `-shutdown`). Set it under **Closing** and the plugin runs the program with that argument instead.
- **Tray apps.** Apps such as Discord or Steam hide to the system tray when their window closes. They need close
  arguments or force close to actually exit; the Programs page shows this hint next to the force close option.
- **Force close** ends the process without letting it save. It is off by default and must be turned on per program
  or per mode (**Force close others**). Both settings ask for confirmation because unsaved work is lost. Importing a
  file that turns force close on names those modes and programs in the import confirmation, and **Activate now**
  warns before a switch that may force close.
- **Confirm before force close** (Overview page, on by default): when a switch would force close a running
  program, the deck shows a dialog naming those programs. **Cancel** changes nothing; **Switch anyway** continues.
  If the dialog cannot be shown, the switch runs with graceful close only.
- **Never close** keeps a program running across every mode switch.

### Matching running programs

A program counts as running when a process with its process name (the executable file name unless you set one; for
a macOS app bundle, the bundle's executable) is running and, where the system exposes it, the process executable path
equals the configured path. When the path cannot be read, the name alone decides.

When you set a process name that differs from the executable's file name, the path is not compared and the name
alone decides. This is the case for launchers such as Discord, configured as `Update.exe --processStart Discord.exe`
with process name `Discord`: the running `Discord.exe` lives in another folder, so any process named `Discord`
counts as that program. On Linux, paths are compared as written; a symbolic link to a directory
(for example `/bin` to `/usr/bin`) is not resolved, so configure the real path.

## Settings pages

- **Overview**: a card per program with one toggle per mode, so you can see and change which programs belong to
  which mode in one place. Also holds **Confirm before force close**.
- **Modes**: create, edit and delete modes (name, color, icon, close other programs, force close other programs,
  web pages). **Test mode** shows what would happen without touching any program. **Activate now** runs the
  switch. **Import modos.json** reads a `modos.json` file from the earlier PowerShell setup.
- **Programs**: create, edit and delete programs (executable with file picker, arguments, working folder, process
  name, start minimized, delay, never close, close arguments, close timeout, force close, enabled).

## Deck integration

### Action

- **Activate mode** (`activate-mode`): parameter `modeId`, a searchable list of your modes. The button shows the
  state **active** while its mode is the current mode and **inactive** otherwise. The action result is a failure
  with a summary when a program is missing, fails to start, or did not close.

### Variables

- `workspace_modes_current`: name of the active mode, empty before the first switch.
- `workspace_modes_last_result`: summary of the last switch, for example `Live is active` or
  `Live is active with problems: OBS`.

## Privacy, network and local files

- No network calls except opening the web pages you configured, which go to the default browser.
- No telemetry or analytics.
- Settings are stored only in the storage Macro Deck provides to the plugin, local to this computer.
- The plugin reads only files you pick: executables for programs and a `modos.json` for import. It does not change
  the registry, startup entries or system settings, and never starts programs with elevation or through a shell.

## Note for Store reviewers

This plugin starts and closes processes (`process:spawn`) by design. Every process it starts or closes is one the
user added on the settings pages; there is no built-in list of programs. Processes start with an argument vector,
without a shell, without hidden windows and without elevation. Force close is opt-in per program or per mode,
confirmed in settings, and confirmed again on the deck by default.

## Screenshots to capture for the Store listing

1. Overview page with several programs and modes (the programs x modes toggles).
2. Modes page with a mode open in the editor and a **Test mode** report.
3. Programs page with a program open, showing the Closing section, tray hint and force close option.
4. A deck with mode buttons, one in the active state, and a label bound to `workspace_modes_current`.
5. The force close confirmation dialog on the deck.

## Local development

Requires the .NET 10 SDK and `MacroDeck.Plugin.Cli` `3.1.2`.

```bash
dotnet build WillianQuintino.WorkspaceModes.slnx -c Release -warnaserror
dotnet test WillianQuintino.WorkspaceModes.slnx -c Release --no-build
macrodeck-plugin test --project src/WillianQuintino.WorkspaceModes
macrodeck-plugin build --source src/WillianQuintino.WorkspaceModes --output ./artifacts
macrodeck-plugin validate --level publication --artifact ./artifacts/com.willianquintino.workspace-modes-1.0.1.macroDeckPlugin
```

### Running against a real Macro Deck

`macrodeck-plugin run` removes the `MACRO_DECK_PLUGIN_*` variables, so the plugin gets no storage. To try it with
persistent settings, build in Debug and start the built assembly directly while Macro Deck is running:

```bash
dotnet build src/WillianQuintino.WorkspaceModes
dotnet src/WillianQuintino.WorkspaceModes/bin/Debug/net10.0/WillianQuintino.WorkspaceModes.dll \
  --MacroDeck:Plugin:Mode=SelfRegistering \
  --MacroDeck:Plugin:HostUrl=http://127.0.0.1:<host-port> \
  --MacroDeck:Plugin:DataDirectory=<repo>/.devdata \
  --MacroDeck:Plugin:StateDirectory=<repo>/.devdata/state
```

`.devdata/` is git-ignored. It holds your settings and the pairing credentials for the local host; never commit or
share it. Stop that process before building again, because it locks the output files.

To regenerate `THIRD-PARTY-NOTICES` after changing dependencies, run `macrodeck-plugin build` and then the dependency
inventory script against `src/WillianQuintino.WorkspaceModes/bin/publish/win-x64`.

## Support

If this plugin helps your workflow, you can support ongoing development:

- [Sponsor on GitHub](https://github.com/sponsors/WillianQuintino)
- [Support on Ko-fi](https://ko-fi.com/willianquintino33618)

## License

Licensed under the [MIT License](LICENSE). Third-party software notices are listed in
[THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES).
