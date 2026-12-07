---
ticket: none
date: 2026-12-07
---

# tooling-standards — domain glossary

Standards for working with developer tools, one skill per tool.

## Language

**Development container**:
A container you work inside, on mounted code, with a shell or an agent,
started through `devcontainer.json` ("devcontainer") or Compose alone. A
development database is not one.
_Avoid_: dev container, agent container

**Development-container risk**:
One of the grants the `docker` skill lists for a Development container, such as
passwordless sudo or the Docker socket. Anything off that list is not one.
_Avoid_: security issue

**Unusual pin**:
A mise tool version that departs from the default for its config (a major
prefix in a project, the minor one for a `0.x` tool; `latest` globally), or
one coupled to another tool's version. It carries a comment with the reason.
