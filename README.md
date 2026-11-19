# GSH configuration

This independent repository holds settings intended for quick customization.
Keep it alongside `gsh-core` and `gsh-customization`.

Edit `shell.ini` and run `reload` inside GSH:

| Key | Meaning |
| --- | --- |
| `title` | Window title, 1-255 bytes; default `GSH` |
| `prompt` | Prompt text, 1-127 bytes; default `gsh>` (shell appends a space) |
| `icon_file` | Optional `.ico` path; empty restores the host's original icon |
| `theme_file` | Required path to a theme preset |
| `saver_file` | Required path to a screensaver preset |
| `idle_seconds` | 0-86400; default 300; 0 disables idle activation |
| `history_size` | 0-1000 unique commands per session; default 20; 0 disables history |
| `execution_backend` | `powershell` in the supplied config; omitted keys retain legacy `native` |
| `powershell_executable` | Installed executable name/path; default `powershell.exe`; `pwsh.exe` selects installed PowerShell 7 |
| `powershell_profile` | 0/1; default 0; opt in to loading normal PowerShell profiles at startup |

PowerShell mode delegates ordinary commands and language syntax to one persistent
PowerShell session. Variables, functions, modules, environment settings and
locations survive between commands. GSH still owns appearance, input history,
screensavers and its custom tools; use `gsh help` / `gsh alias` / `gsh reload`
for native GSH commands. `ll` is initialized as a normal, replaceable PowerShell
alias for `Get-ChildItem`.

Backend/executable/profile changes require **restarting GSH**. `reload` refuses
such changes rather than losing the current PowerShell session. Appearance and
history settings still reload normally. `--backend native` or
`--backend powershell` overrides the configured backend for a single launch,
including with `--window`.

PowerShell mode needs the bundled `powershell-host.cs` next to `gsh.exe`.
The helper is compiled by the installed PowerShell runtime once per startup;
there is no package download, system execution-policy change or automatic
elevation. Available cmdlets/language features follow that installed version.

Up/Down recalls commands in most-recently-used order. Exact command text is
deduplicated, and Down past the newest entry restores the draft. History is held
only in memory, not persisted between sessions. Reducing `history_size` with
`reload` discards older entries; setting it to 0 clears history.

Paths are relative to **shell.ini**, not the directory entered with `cd`.
Absolute paths and UNC paths are also accepted. Values are unquoted; spaces
within a path are preserved. Blank lines and full-line comments beginning with
`#` or `;` are allowed. Unknown and duplicate keys fail with an error.

For a personal icon, place it in `assets\my-shell.ico` (create the directory)
and set `icon_file=assets\my-shell.ico`. Window-icon control depends on the
console host: use Windows Console Host for a classic standalone window;
Windows Terminal owns its own application icon.

Runtime theme/saver commands do not modify this repository. `reload` explicitly
applies edited settings; files are not polled or auto-reloaded. GSH does not
run a screensaver while an external command is active.

Avoid committing secrets or machine-specific private paths. No GitHub repository
or remote is required to use these files.
