# Tasks

Write tasks as file tasks in `mise-tasks/` or `.mise/tasks/`, never as
`[tasks]` entries in `mise.toml`. A project may git-ignore `.mise/tasks/`
when its tasks are local only. For tasks about the machine instead of a
project, and for Windows, see
[windows-and-global-tasks.md](windows-and-global-tasks.md).

## Layout

- A task is an executable file. A subdirectory makes a group:
  `deploy/push` runs as `deploy:push`.
- A group's own task is `deploy/_default`. A file named after the group
  next to its directory (`deploy.sh` beside `deploy/`) also runs as
  `deploy`, but only when there is no `_default`: with both, `deploy.sh`
  stays a separate task. Use one form per group.
- mise drops a script extension (`.sh`, `.py`, `.js`, `.ps1`) from the
  task name and keeps any other (`gen.proto` stays `gen.proto`).
- Shared shell code is a non-executable file, since mise registers only
  executable files as tasks (on Windows it must sit outside the task
  tree instead). A `.toml` file in the task tree is not a helper either:
  mise loads it as TOML tasks. Where shared code lives depends on who
  uses it:
  - only tasks use it: a `lib/` directory inside the task tree, either
    one group's (`deploy/lib/`) or a top-level `mise-tasks/lib/`;
  - scripts that run without mise use it too (on a remote host, or
    before mise is installed): it stays with those scripts
    (`scripts/lib/`), and tasks source it from there.
- When the logic must run without mise, keep it in a script and make the
  task a thin wrapper: the script says what is done, the task says where
  and how to call it (arguments, completion, transport).
- In a repo with several apps, pick what fits the project:
  - one task directory at the root with a subdirectory per app
    (`mise-tasks/api/check` runs as `api:check`);
  - task directories next to the apps, listed in
    `[task_config] includes`. The list replaces the default task
    directories, so add `mise-tasks` to it if the root still has tasks
    there. Tasks from all included directories share one namespace and run
    from the repo root, and a later directory in the list silently
    replaces a task of the same name, so keep the names unique.

## Naming and structure

Place a new task by these rules:

- A group names the thing acted on (an app, a target, a resource) and
  the task names the action: `api:check`, `db:backup`, `deploy:push`.
  Thing first, then action, so `api:check` and not `check:api`.
  Exception: when the things have no other tasks, the action may be the
  group, and deeper levels narrow the target: `update:env`,
  `update:claude`, `update:claude:plugins`. Once a thing gets a second
  action, name it thing first.
- Use the same action words across groups and projects: `setup`,
  `check`, `lint`, `test`, `update`, `backup`, `restore`, `list`, `stop`.
  When none of them fits, pick one new word and use it in every group
  that has the action.
- A top-level task with a bare action name runs that action in every
  group: `check` depends on `api:check` and `web:check`, or on every
  group at once with `#MISE depends=["*:check"]`.
- Use `_default` when the group is itself the main action and its tasks
  are variants or companions: `server` with `server:stop`, `db:setup`
  with `db:setup:seed`.
- When two or more tasks share a prefix, make a group: `test`,
  `test:integration`, not `test-integration`. A single hyphenated task
  stays flat.
- A task that only lists values (`db:list`) is quiet and prints one
  value per line, so completions and other tasks can read it. A list
  task that prints a table for people offers that plain form behind a
  flag (`server:list --names`), and completions call it with the flag.
- Any task whose output a command or a completion reads is quiet
  (`#MISE quiet=true`), whether it lists, computes or changes something,
  so callers do not have to pass `-q`.
- Keep names at three levels or fewer (`db:setup:seed`).

```
mise-tasks/
  check                 # check: depends on api:check, web:check
  api/check             # api:check
  web/check             # web:check
  db/list               # db:list (quiet)
  db/setup/_default     # db:setup
  db/setup/seed         # db:setup:seed
  lib/common.sh         # shared code, not executable
```

## Headers

Metadata, arguments and flags go in header comments, not in hand-written
parsing:

```bash
#!/usr/bin/env bash
#MISE description="Export the report for one environment"
#MISE dir="{{config_root}}/tools/report"
#USAGE arg "<environment>" help="Environment name"
#USAGE flag "--dry-run" help="Print what would be written"
#USAGE flag "--color" negate="--no-color" env="REPORT_COLOR" help="Colour the output"
#USAGE complete "environment" run="mise run report:environments"
set -euo pipefail
source "$MISE_CONFIG_ROOT/mise-tasks/lib/report.sh"
export_report "$usage_environment" "${usage_color:-false}"
```

- `#MISE` fields in use: `description`, `depends=[…]`, `dir=` (the
  working directory), `quiet=true` (for tasks whose output another
  command reads) and `confirm="…"` (a Yes/No prompt after `depends`, for
  tasks like deploy; with nobody to answer the task fails unless run
  with `--yes`).
- A task that only passes flags to another CLI declares no flag of its
  own. One variadic argument takes them all, so the caller writes no
  `--` (verified on mise 2026.12.4):

  ```bash
  #USAGE arg "[cli_args]..." help="Flags of `<cli> <cmd>`" double_dash="automatic"
  exec <cli> <cmd> "$@"
  ```

  `mise run <task> -- --help` hands `--help` to the task, not to mise.
- Values arrive as `$usage_<name>`. An optional argument or flag that
  was not given leaves its variable unset, so under `set -u` write
  `"${usage_region:-}"`.
- `env=` gives a flag or an argument its default from a variable
  (`#USAGE arg "[region]" env="DEFAULT_REGION"`); a value on the command line
  wins. Keep a shared default in one place: either `[env]` in
  `mise.toml`, or the task code (`"${APP_PORT:-4000}"`). A person sets
  or overrides it in `mise.local.toml`.
- `default=` gives an optional argument a fixed default, and `choices`
  limits the accepted values. mise rejects any other value before the
  task runs, so the task needs no check of its own:

  ```bash
  #USAGE arg "[level]" default="patch" help="Which part to raise" {
  #USAGE   choices "patch" "minor"
  #USAGE }
  ```
- `validate=` checks a value that `choices` cannot list, such as a number
  range, and `validate_error=` is the message for a value outside it
  (verified on mise 2026.12.0). The value is a string, so convert it; a
  value that does not convert is rejected too, with mise's own error:

  ```bash
  #USAGE arg "<number>" validate="int(value) >= 1 && int(value) <= 99" validate_error="must be 1 to 99"
  ```
- `complete` takes its candidates from a command, usually a quiet list
  task. It works once mise's shell completion is loaded. Which tool
  answers the TAB depends on the completion script:
  - a script from a current mise calls `mise __complete_word__`, so mise
    completes on its own and no extra tool is needed (verified on mise
    2026.10.25 and 2026.12.0);
  - a script generated by an older mise calls the separate `usage` CLI.
    Then `usage` must be installed, and new enough for the spec the
    running mise emits: mise 2026.12.0 needs `usage` 6.12.0 or newer
    (6.11 stops with `unsupported arg child complete`).

  Check which one you have with
  `mise completion bash | grep -c __complete_word__`. On 0, upgrade mise
  and regenerate the script, or add `usage = "latest"` to `[tools]` (the
  project's or the global config) and confirm with `usage --version`
  inside the project. Remove the entry again once the check is not 0 for
  everyone who works on the project.
- Header lines that several tasks repeat go in one `.kdl` file inside the
  task tree, written without the `#USAGE` prefix, and each task includes
  it. The path is relative to the task file:

  ```bash
  #USAGE include file="../lib/host.kdl"
  ```

  When the file is missing, mise only warns (`-q` hides the warning), the
  task still runs, and its `#USAGE` values arrive empty. Check
  `mise run <task> --help` after moving either file.
- `{{config_root}}` expands only in headers. In the script body use
  `$MISE_CONFIG_ROOT` or `$MISE_PROJECT_ROOT`; both point at the project
  root.

## Running in parallel

`mise run a ::: b` runs tasks side by side, each with its own arguments:
`mise run build linux ::: build macos`.
