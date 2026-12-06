---
name: mise
description: "Use when installing a developer tool on a machine or in a project, or when writing or changing mise configuration: mise.toml, mise.local.toml, the global ~/.config/mise/config.toml, tool versions and backends, [env], [hooks], or project tasks."
---

# mise

mise is the first choice for installing developer tools and pinning their
versions, both machine-wide and per project. A system package manager
(apt and the like) covers only what mise cannot deliver.

Read the reference for the area you are touching before you write config:

| Area | Rule in one line | Reference |
|---|---|---|
| Installing tools | Registry short name, then `aqua:`, then the ecosystem backend; the system package manager last | [reference/installing.md](reference/installing.md) |
| Pinning versions | Global config on `latest`; a project pins its own versions, with a comment on every unusual pin; no `mise.lock` | [reference/pinning.md](reference/pinning.md) |
| Env and hooks | Secrets, personal values and hooks go in git-ignored `mise.local.toml`; `.env` loads through `_.file` | [reference/env-and-hooks.md](reference/env-and-hooks.md) |
| Tasks | File tasks in `mise-tasks/` or `.mise/tasks/`, never `[tasks]` in `mise.toml`; groups name the thing, tasks the action; arguments and flags through `#USAGE` headers | [reference/tasks.md](reference/tasks.md) |
| Windows and global tasks | On Windows shared code sits outside the task tree; machine-wide tasks live in the global config | [reference/windows-and-global-tasks.md](reference/windows-and-global-tasks.md) |

## Projects that use uv

mise pins `uv`, and uv owns the Python interpreter and the virtual
environment, so neither goes into the mise config (no `python`, no
`_.python.venv`).

## Verifying mise facts

Before you state anything about mise as certain (a config key, a
default, a precedence rule, a command's behaviour), check it against the
official docs at https://mise.jdx.dev. Fetch the page; do not answer
from memory, since mise changes fast.

- When the docs are silent or ambiguous, try it in a throwaway
  directory with the real `mise`.
- What you could not verify, say so instead of presenting it as fact.
- A fact you write into a reference gets the mise version that
  confirmed it, as `validate=` does ("verified on mise 2026.12.0").

## Common mistakes

| Mistake | Fix |
|---|---|
| `[tasks.lint]` in `mise.toml` | `mise-tasks/lint` file task |
| `[hooks] enter` in the committed `mise.toml` | Move it to `mise.local.toml` |
| A secret or personal value in `mise.toml` | `mise.local.toml` or `_.file = ".env"` |
| A secret file git does not ignore, or one already committed | Suggest a `.gitignore` entry; if it was committed, also rotate the secrets |
| A helper only tasks use, kept outside the task tree | Non-executable file in a `lib/` inside the task tree |
| On Windows, a helper `.ps1` inside the task tree | It registers as a task: move it next to the task directory |
| Completion that does nothing | A stale completion script without a working `usage`: regenerate it with a current mise, or install `usage` |
| `apt install` for a tool mise has | Add it to `[tools]` |
| Exact pin with no comment | Major prefix, or add a comment with the reason |
