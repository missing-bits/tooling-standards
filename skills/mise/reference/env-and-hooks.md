# Env and hooks

- `mise.toml` is committed. `mise.local.toml` is personal, so add it to
  `.gitignore`. Secrets, per-person values and hooks go in
  `mise.local.toml`.
- The global config has the same pair: `config.toml` and a personal
  `config.local.toml`.
- When a local file needs values before the project works, commit a
  template beside it (`mise.local.toml.example`) and ignore the real
  file. One pattern covers every such pair:

  ```gitignore
  *.local.*
  !*.example
  ```
- `required` makes mise fail when a variable has no value; a process
  variable or a later file such as `mise.local.toml` supplies it
  (verified on mise 2026.12.4). Put it where the need is:
  - in `[env]` (`REGION = { required = true }`) when the whole project
    fails without the value: `mise run`, `exec`, `env` and `set` all
    stop;
  - in the `env` of the one task that needs it, as a file-task header
    (`#MISE env={DEPLOY_TOKEN={required=true}}`), with the value in the
    developer's `mise.local.toml`. Only that task fails. A secret that
    one task needs does not belong in `[env]`, where it would block
    every `mise run`.
- Load a `.env` file with `[env] _.file = ".env"`. Never write a secret
  into `mise.toml`.
- Before writing a secret or token into a file (`mise.local.toml`,
  `.env`, any file `_.file` loads), and whenever you meet such a file in
  a repo, check that git cannot pick it up:

  ```bash
  git check-ignore -v mise.local.toml .env   # prints the rule that ignores each file
  git ls-files mise.local.toml .env          # prints files that are already tracked
  git log --all --oneline -- mise.local.toml .env   # prints commits that ever held them
  ```

  Any source of the ignore rule counts: the project's `.gitignore`, the
  global excludes file or `.git/info/exclude`. Then:
  - a file `check-ignore` does not list could be committed by accident:
    suggest adding it to `.gitignore`;
  - a file that is tracked or shows up in the history has already
    leaked: suggest adding it to `.gitignore`, untracking it with
    `git rm --cached`, and rotating every secret in it. Removing the
    file, or even rewriting history, does not make a pushed secret safe
    again.
- To keep a project's tools current on entry, add the hook in
  `mise.local.toml`:

  ```toml
  [hooks]
  # Upgrade this project's mise tools (within their pins) whenever a shell enters it.
  enter = "mise up --quiet"
  ```
