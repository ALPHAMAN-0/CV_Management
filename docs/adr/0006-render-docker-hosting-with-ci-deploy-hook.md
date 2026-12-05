# ADR-0006: Hosting on Render as a Docker service, deployed by CI

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repo shows when it was made.

## Context
The app needs native Docker, WebSockets (Blazor Server uses them) and a managed PostgreSQL database. The project also needs a free tier and a deployable `main` branch at all times ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §0). A broken commit must never reach the live site ([render.yaml](../../render.yaml), [DEFENSE.md](../DEFENSE.md), P0).

## Decision
We host the app as a Docker web service on Render, with a managed PostgreSQL database. The blueprint is [render.yaml](../../render.yaml). Automatic deploys are off. After the build, the tests and the image check pass on `main`, the CI workflow calls the Render deploy hook.

## Alternatives Considered
### Alternative 1: Azure App Service
- **Pros**: a mature host.
- **Cons**: more setup, and an always-on plan costs money.
- **Why not**: [DEFENSE.md](../DEFENSE.md) rejects it.

### Alternative 2: Fly.io
- **Pros**: native Docker.
- **Cons**: needs a credit card and more operations work.
- **Why not**: [DEFENSE.md](../DEFENSE.md) rejects it.

### Alternative 3: Render automatic deploys on every push
- **Pros**: no CI step is needed for deploys.
- **Cons**: a commit that fails the tests would still deploy.
- **Why not**: `autoDeploy: false` in [render.yaml](../../render.yaml) is there so that broken commits never deploy.

## Consequences
### Positive
- Deploys wait for the tests and the image check.
- The host and database are defined in code.

### Negative
- The free web service sleeps when idle. [DEFENSE.md](../DEFENSE.md) gives a cold start of about one minute.
- The free database has a limited lifetime.

### Risks
- [render.yaml](../../render.yaml) sets `PORT`, but the [Dockerfile](../../Dockerfile) sets `ASPNETCORE_HTTP_PORTS`. The code does not read `PORT` directly (inferred). Check the port before any change to either file.
