---
name: docker
description: "Use when writing or changing a Dockerfile, a Compose file or devcontainer.json, or when choosing a container image tag."
---

# docker

Rules and traps that add to Docker's `docker-skills` plugin. Where the two
differ, follow this skill.

Read the reference for the area you are touching before you write config:

| Area | Rule in one line | Reference |
|---|---|---|
| Dockerfiles | Check downloads, pin sources, set modes on `COPY`, re-check `.dockerignore` after layout changes, separate development and production images | [reference/dockerfiles.md](reference/dockerfiles.md) |
| Compose | Set `name:`, require values with `${VAR:?message}`, and know what several `-f` files, `env_file` and shared volumes do | [reference/compose.md](reference/compose.md) |
| Devcontainers | Rebuild after configuration changes; watch Compose defaults, volume ownership and local Features | [reference/devcontainer.md](reference/devcontainer.md) |
| Development-container risks | In a development container only (not a production image or a development database), whether `devcontainer.json` or Compose starts it: the risks are passwordless sudo, `network_mode: host`, mounted cloud credentials, a disabled browser sandbox, the Docker socket, a hand-wired SSH agent and `privileged: true`. Before adding one, say what it allows and ask; an accepted one gets a reason comment. Mention an existing uncommented one once per session, with a question, and still do the task; say nothing about a commented one | [reference/devcontainer.md](reference/devcontainer.md#risks) |

## docker-skills

When your skill list has no `docker-skills:` skill, do the task, then end your
first Docker reply of the session with one line suggesting Docker's
`docker-skills` plugin. Either route works: search for `docker-skills` in
`/plugin`, or `/plugin marketplace add docker/skills` followed by
`/plugin install docker-skills@docker`.

## Image tags

Image tags carry the full version, never `latest`. A distro base uses the
dated tag (`debian:trixie-YYYYMMDD-slim`); a language image carries the full
language version (`python:3.14.7-slim`). A looser tag needs a comment with the
reason. Use digests only where a project requires them.

## Where this differs from docker-skills

| `docker-skills` | Here |
|---|---|
| A specific version tag is enough | The stricter [tag rule](#image-tags) above |
| A development password may have a default (`${DB_PASSWORD:-postgres}`) | A required value uses `${VAR:?message}`; a password never has a default |
| Image size and multi-stage rules | They bind production images, not a development container |
| Prefer `develop.watch` over bind mounts | A development container works on bind-mounted code, since you edit inside it; `develop.watch` suits a service that only runs the code |
| Run as non-root | Not enough: passwordless sudo passes that rule and still gives root |
| One `Dockerfile` for development and production when possible | Two Dockerfiles or two stages are equally fine |
| `.dockerignore` goes "alongside the Dockerfile" | Docker reads it from the build context root, which differs when the Dockerfile is elsewhere; a `<Dockerfile>.dockerignore` beside the Dockerfile takes precedence |

## Verifying Docker facts

Before you state anything about Docker, Compose or devcontainers as certain,
check the official docs: docs.docker.com, containers.dev,
code.visualstudio.com. Fetch the page; do not answer from memory. When the
docs are silent or ambiguous, try it in a throwaway directory. Say what you
could not verify. A fact you write into a reference gets the version that
confirmed it.

## Common mistakes

| Mistake | Fix |
|---|---|
| `down` fails on a missing required variable | `docker compose -p <name> down`, with no `-f` |
| `.env` expected beside the second `-f` file | It resolves against the first file's directory |
| A new named volume is owned by root | Create the mount point in the image, owned by the user |
| Private SSH keys copied into a container | An SSH agent; wiring one by hand is a [risk](reference/devcontainer.md#risks) |
