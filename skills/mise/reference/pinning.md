# Pinning versions

| Config | Versions |
|---|---|
| Global `~/.config/mise/config.toml` | General-purpose tools, mostly `latest` |
| Project `mise.toml` | The project pins its own: a major prefix by default (`node = "24"`, `gh = "2"`); an exact version only when something depends on it |

Every unusual pin carries a comment with its reason. That covers an exact
version, `latest` in a project, and two tools whose versions are coupled.
Do not add `mise.lock`.
