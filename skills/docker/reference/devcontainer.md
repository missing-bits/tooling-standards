# Development containers

Behaviour below was confirmed with Dev Containers CLI 0.89.0 and 0.91.0 and
Docker 29.9.3. Points marked "docs" come from the official documentation, read
2026-12-07.

## Rebuild

After any change under `.devcontainer/`, run "Rebuild Container". VS Code does
not rebuild by itself (docs).

## Compose services

`overrideCommand` defaults to `true` for an image or a Dockerfile and to
`false` for Compose (docs).

Keep `customizations` in `devcontainer.json` even when Compose builds the
image with `build:`. The CLI adds them to the image's `devcontainer.metadata`
label; a plain `docker compose build` does not. The VS Code extension was not
tested.

## Users and volumes

On Linux, `updateRemoteUserUID` (default `true`) changes the UID and GID of
`containerUser` or `remoteUser` to the local user's (docs). With Compose
`build:`, the CLI does this in an extra image built on top of the service
image. Unverified: that a build already using the host UID needs nothing more.

A new named volume takes the owner of its mount point in the image. On a
directory the image owns as the user, the user can write to it; on a path the
image lacks, it comes up owned by root and a non-root user cannot write. Create
the directory in the image, owned by the user:

```dockerfile
RUN mkdir -p /opt/cache && chown dev:dev /opt/cache
```

## Features

A local Feature lives in a sub-folder of that configuration's `.devcontainer/`
folder, named after the Feature `id`, and is referenced by a path relative to
`devcontainer.json`; absolute paths are not allowed (docs, not tested).

## Risks

A development container is one you work inside, on mounted code, with a shell
or an agent. A production image or a development database is not one.

This section binds every development container, whether `devcontainer.json`
or Compose alone starts it, and whether or not an agent runs in it today. Six
things count as risks:

- passwordless sudo;
- `network_mode: host`;
- mounted cloud credentials, read-only included;
- a disabled browser sandbox;
- the Docker socket;
- a hand-wired SSH agent.

Before adding one, say what it allows and ask. An accepted risk gets a comment
with the reason beside it:

```yaml
# Docker socket accepted: throwaway local container, no credentials mounted.
```

A risk already present without such a comment gets one mention per session,
with a question, while the task still gets done. With the comment, say
nothing.

Passwordless sudo that comes with a stock image counts like any other.
`mcr.microsoft.com/devcontainers/base:trixie` (image 2.2.7) grants it, and so
does the `common-utils` Feature (2.7.2), whose `sudoers` option defaults to
`true`. Other stock images were not checked.

Do not treat a development container as a security boundary. Unverified
third-party reports describe a way out to the host through VS Code IPC
sockets.

## SSH and Git

A container that needs SSH gets it through an agent, never through copied
keys. Wiring the agent by hand is still one of the risks above. Unverified:
that Compose alone always needs this by hand.

VS Code Dev Containers forwards a running host SSH agent by itself, and with a
local Git credential helper it shares Git credentials in both directions
(docs). State this as a fact when it matters; do not ask about it.
