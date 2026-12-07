# Pinning versions

| Config | Versions |
|---|---|
| Global `~/.config/mise/config.toml` | General-purpose tools, mostly `latest` |
| Project `mise.toml` | The project pins its own: a major prefix by default (`gh = "2"`), the minor one for a `0.x` tool (`"0.5"`); an exact version only when something depends on it |

Every unusual pin carries a comment with its reason. That covers an exact
version, `latest` in a project, and two tools whose versions are coupled.
Do not add `mise.lock`.

A language runtime the build depends on is such a case: pin it exactly
(`node = "24.11.1"`).
A prefix pin picks up every new patch release, and a release that
changes what the build needs then breaks the install. Some version
strings also name a second tool (`elixir = "1.20.5-otp-29"`): pin the
whole string, and pin the tool it names (`erlang`) to match.
