# Changelog — tooling-standards

Released versions of this plugin, newest first.

## Unreleased

- `mise` skill: a global task runs in `~` unless it sets
  `#MISE dir="{{cwd}}"`, and loads shared code relative to its own file
  because `$MISE_CONFIG_ROOT` points at `~` there.
- `mise` skill: a task that forwards flags to another CLI takes them
  through one `[cli_args]...` argument instead of redeclaring each flag.
- `mise` skill: `required` goes in `[env]` when the whole project needs
  the value, and in a task's own `env` when only that task does.

## 0.3.0 — 2026-12-07

- New `docker` skill, a complement to Docker's `docker-skills` plugin:
  image tags, Dockerfile and Compose traps, devcontainers and
  development-container risks.
- `mise` skill: a `0.x` tool is pinned to its minor prefix by default.
- `mise` skill: an action may name a task group when its things have no
  other tasks (`update:claude:plugins`).

## 0.2.2 — 2026-12-06

- `mise` skill: check a mise fact against the official docs before stating
  it as certain, test it when the docs are silent, and say what could
  not be verified.
- `mise` skill: the pinning example no longer shows a prefix pin for a
  build runtime (`node` is pinned exactly), and `#MISE confirm="…"` for
  tasks that ask before running, such as deploy.
- `mise` skill: task names keep an extension that mise does not treat as
  a script extension, and `deploy.sh` beside `deploy/` works only without
  `_default`; `[task_config] includes` replaces the default task
  directories; `.toml` files in the task tree load as tasks; and
  `depends=["*:check"]` for a bare-action task.

## 0.2.0 — 2026-12-03

- `mise` skill: exact pins for a language runtime the build depends on,
  `default=` and `choices` in `#USAGE` arguments, shared defaults in
  `[env]` or in the task code, new action words, and list tasks with a
  machine-readable flag; the runtime pinned beside an ecosystem-backend
  tool, and `mise x --` for tools an MCP or editor config starts.
- `mise` skill: every task whose output a command reads is quiet,
  `mise ls <tool>` to see where a tool is declared, and when to remove
  `usage` from a project again; `validate=` for number ranges in
  `#USAGE` arguments.
- `mise` skill: `mise x --` for scripts outside an activated shell, and
  `#USAGE include` for header lines shared by several tasks.

## 0.1.1 — 2026-12-01

- `mise` skill: tool installation and backend choice, version pinning,
  env and hooks, and file-based tasks with `#USAGE` arguments, flags and
  completions, plus notes for Windows and global tasks.
