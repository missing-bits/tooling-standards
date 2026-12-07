# Dockerfile traps

Behaviour below was confirmed with BuildKit 0.34.2 (Docker 29.9.3). Points
marked "docs" come from the official documentation, read 2026-12-07.

## Downloads

Check every downloaded binary against its SHA-256. Let `ADD` do it:

```dockerfile
ADD --checksum=sha256:<hash> https://example.com/tool.tar.gz /tmp/tool.tar.gz
```

It needs Dockerfile syntax 1.6 (docs), and a wrong sum fails the build. Where
`ADD` cannot do the job, download and check in the same `RUN`
(`sha256sum -c`).

Check an apt repository key against its fingerprint before apt trusts it.
This rule is unverified: no official page was checked.

## Pinned sources

Pin every `git clone` and installer script. `ADD` can pin a Git source to a
commit with `--checksum=<commit SHA>` (docs, not tested).

Never pipe an unchecked download into a shell (`curl | sh`). Fetch the script
with a checksum, then run it.

Versions of tools you fetch by version (downloaded binaries, mise-installed
tools) follow the [mise skill](../../mise/SKILL.md); apt packages stay as they
are. This is deliberately looser than the `FROM` tag rule: helper tools follow
mise's prefix pin, and `latest` needs a comment with the reason. A runtime the
build depends on is pinned exactly, as the mise skill says.

## Permissions after COPY

`COPY` keeps the modes of local files, so a checkout made under umask 077
yields owner-only files that a non-root user cannot read. Set modes on the
`COPY` itself:

```dockerfile
COPY --chmod=a+rX src/ /app/
```

A directory copy such as this one was not tested.

Octal modes need syntax 1.2, symbolic modes such as `a+rX` need 1.14 (docs).
The flag requires BuildKit and does not work on Windows containers (docs);
where it cannot do the job, use `RUN chmod`. A file that `ADD` fetches from a
URL lands as 0600, so set its mode before another user needs it.

## .dockerignore after layout changes

When the directory layout changes and the build context is the whole
repository, re-check `.dockerignore`: a pattern that matched the old paths may
miss the new ones. Docker reads the file from the context root, and a
`<Dockerfile>.dockerignore` beside the Dockerfile takes precedence (docs).

## Development and production images

Keep the development image and the production image separate. Two Dockerfiles
or two stages of one are equally fine.

Whatever the application depends on has the same version in both.
