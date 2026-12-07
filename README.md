# tooling-standards

Standards for working with developer tools. Each tool gets its own skill
once there is real practice to record.

## Skills

| Skill | Scope |
|---|---|
| `mise` | installing tools and choosing a backend, version pinning, env and hooks, file-based tasks |
| `docker` | image tags, Dockerfile and Compose traps, devcontainers, development-container risks |

## Install

From the Missing Bits marketplace:

```
/plugin marketplace add missing-bits/claude-plugins
/plugin install tooling-standards@missing-bits
```

Straight from this repository, through its development marketplace:

```
/plugin marketplace add missing-bits/tooling-standards
/plugin install tooling-standards@tooling-standards-dev
```

## Versioning

Semver in `.claude-plugin/plugin.json`. Changes land under
`## Unreleased` in `CHANGELOG.md`; a release renames that heading to
`## <version> — <date>` and bumps the version. Installed copies update
only when the version changes.

## License

MIT
