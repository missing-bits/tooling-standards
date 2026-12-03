# Installing tools

Pick the source in this order, taking the first one that has the tool:

1. A short name from the mise registry: `node`, `gh`, `jq`, `shellcheck`.
   Check with `mise registry | grep <tool>`.
2. `aqua:<owner>/<repo>`.
3. The ecosystem backend for packages of that ecosystem: `npm:`, `pipx:`,
   `cargo:`, `go:`.
4. The system package manager, only for what mise cannot provide. For
   example, the Docker daemon comes from apt, while the client comes from
   mise (`docker-cli`). On Windows the system package manager is winget.
   A tool also belongs there when a mise shim gets in its way, with the
   reason in a comment. For example, a Windows shim is its own process
   and starts the real program as a child, so an app that watches the
   shell's process sees the shim; one terminal app could not follow the
   working directory of a shell installed through mise.

To see where a tool is declared, run `mise ls <tool>`: an active version
shows the config file that asks for it. A version with no file beside
it is installed but not declared anywhere that applies here, so do not
take it for a global declaration.

A tool from an ecosystem backend needs that ecosystem's runtime to run
(`npm:` needs `node`), so pin the runtime in the same `[tools]` block,
with a comment when nothing else in the project uses it. Otherwise the
tool works only on machines that happen to have the runtime in the
global config. The pin also changes which runtime people get inside the
project.

A tool only an MCP or editor config uses is pinned in `[tools]` like any
other, and the config starts it through `mise x --`. It then runs in the
version the project pins, with no global install and no download at
every start:

```json
{ "command": "mise", "args": ["x", "--", "playwright-mcp"] }
```

A script that runs where mise is not activated (CI, an agent's shell)
starts its tools the same way, `mise x -- <command>`, which also gives
it the project's `[env]`. Never hardcode a path under mise's `installs`
directory.

Backend options (`allow_builds`, `trust_policy_excludes`,
`allow_low_downloads`) are added only when an install needs them, each
with a comment saying why:

```toml
# allow_builds: the native addon needs its install-time build.
"npm:@devcontainers/cli" = { version = "latest", allow_builds = true }
```
