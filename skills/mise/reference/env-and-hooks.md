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
