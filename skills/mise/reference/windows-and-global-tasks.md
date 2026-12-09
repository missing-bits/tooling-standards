# Windows and global tasks

Everything in [tasks.md](tasks.md) applies. This file lists what differs.

## Global tasks

File tasks in the global config directory (`~/.config/mise/tasks/`) are
available from any directory, but run in `~`, not in the directory they
were called from. A global task that works on the current project needs
`#MISE dir="{{cwd}}"` (verified on mise 2026.12.4). Use them for tasks about the machine (updates,
backups), not about one project. They show up next to a project's own
tasks, so keep their names clear of project task names.

In a global task `$MISE_CONFIG_ROOT` points at `~`, not at
`~/.config/mise`, so the `$MISE_CONFIG_ROOT/mise-tasks/lib/…` path from
[tasks.md](tasks.md) finds nothing. Load shared code relative to the
task file instead: `source "$(dirname "$0")/../lib/x.sh"` for a task one
directory below `lib/`. A symlink to a single task file keeps `../lib`
beside the link; a symlink to a whole directory moves it beside the
target (verified on mise 2026.12.4).

## Windows

- Windows has no executable bit: every `.ps1` and `.cmd` file in the
  task tree becomes a task, so `tasks/lib/common.ps1` registers as
  `lib:common`. Keep shared code next to the task directory, not in it:

  ```
  mise/
    tasks/wsl/backup.ps1   # wsl:backup
    lib/common.ps1         # dot-sourced: . "$PSScriptRoot\..\..\lib\common.ps1"
  ```

- The extension is not part of the task name: `wsl/backup.ps1` runs as
  `wsl:backup`.
- Headers use the comment syntax of the script's language: `#MISE` and
  `#USAGE` in PowerShell, `::MISE` and `::USAGE` in cmd.
- `#USAGE` works in PowerShell tasks. Values arrive as environment
  variables (`$env:usage_environment`), and mise validates required
  arguments and completes arguments and flags.
- Completion works in PowerShell only after the profile loads the
  script: `mise completion powershell | Out-String | Invoke-Expression`.
  No separate `usage` tool is needed.
- A PowerShell task may take native parameters instead
  (`param([string]$Name, [switch]$Fast)`, called as
  `mise run report:export -- -Name x -Fast`). mise then neither validates
  nor completes them, so prefer `#USAGE` when the task has arguments
  worth completing.
- Write a task in cmd only when it must not run inside PowerShell, and
  say why in a comment.
