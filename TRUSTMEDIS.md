# Hermes Agent for Trustmedis

This public source fork tracks upstream stable releases. Do not commit company data,
credentials, deployment manifests containing environment-specific information, or logs.

- Candidate upstream: v1.0.4 (3158e0779add50282a6fa69e16e4eb2a26a9a623).
- Candidate patch: Google Chat thread isolation, based on NousResearch/hermes-agent#24997
  (7a5d14b2a7fffd70fae5065148ae306cf9b03917). Group replies must preserve the originating
  thread and group attachments use the sending identity bound to the gateway turn.
- Patch retirement: remove the backport in a reviewable PR once an equivalent upstream
  implementation passes the same regression checks.

## Validate a candidate

Use Python 3.14 and the upstream lockfile:
```console
uv sync --locked --no-default-groups --group dev --extra google-chat --python 3.14
uv run --no-sync pytest -q tests/gateway/test_google_chat*.py
docker build -t hermes-validation .
docker run --rm --network=none hermes-validation --version
```

Validate both amd64 and arm64 and review source attribution, DM behavior, and scoped
attachment credentials before release. The validation workflow does not publish.
There is no released image from this candidate yet.

## Deployment and rollback

After a validated image has been published privately, use an immutable GHCR digest.
In a separate, authorized deployment, replace only the `image:` value in the
existing Compose or Swarm service definition, e.g.
`ghcr.io/trustmedis/hermes-agent@sha256:<verified-manifest-digest>`.
Retain existing volumes, profiles, secrets, health checks and start command.
Do not deploy a branch name or use a mutable tag for rollback. Restore the last
validated manifest digest using the existing deployment procedure. Preserve
persistent data and review compatibility before changing versions.
