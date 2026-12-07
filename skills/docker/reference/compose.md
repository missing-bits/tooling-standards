# Compose traps

Behaviour below was confirmed with Docker Compose 5.7.0. Points marked "docs"
come from the official documentation, read 2026-12-07.

## Project name

Set the top-level `name:` in the Compose file (`name: myapp`). It sets the
project name, which prefixes the containers and networks Compose creates.

## Required variables

Mark a value the project cannot run without with `:?`, so Compose stops with
your message:

```yaml
services:
  db:
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD:?set DB_PASSWORD}
```

Never give a password a default such as `${DB_PASSWORD:-postgres}`.

The trap: a missing value also stops `config`, `ps`, `logs` and `down`. To
remove a project without the value, name it and pass no `-f`:

```sh
docker compose -p myapp down
```

## Several files

With several `-f` files, `.env` and relative paths resolve against the
directory of the first file. With `-f deploy/compose.yaml -f local/override.yaml`,
`./data` in the override means `deploy/data`, and variables come from
`deploy/.env`. `--project-directory` overrides this rule (docs, not tested).

## What env_file passes

`env_file` passes every key in the file into the container, not only the ones
the service uses. Where a file also holds values the service must not see, give
the service its own file.

## Shared volumes

Declare a volume that several projects share as external:

```yaml
volumes:
  cache:
    external: true
    name: shared-cache
```

Compose does not create it and fails if it is missing, so create it first with
`docker volume create shared-cache`.
