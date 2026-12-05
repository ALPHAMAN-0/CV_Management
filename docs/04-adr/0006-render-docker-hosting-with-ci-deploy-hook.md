---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Hosting on Render as a Docker service, deployed by CI

## Context and Problem Statement

The app needs Docker, WebSockets (Blazor Server uses them) and a managed PostgreSQL database. The project needs a free tier and a deployable `main` branch at all times ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §0). A broken commit must never reach the live site ([render.yaml](../../render.yaml), [DEFENSE.md](../DEFENSE.md), P0). Where and how should the app be hosted and deployed?

## Decision Drivers

* A free tier with native Docker, WebSockets and a managed PostgreSQL database.
* A commit that fails the tests or the image check must not deploy.

## Considered Options

* Render as a Docker web service with a managed PostgreSQL database, deployed by a CI deploy hook
* Azure App Service
* Fly.io
* Render automatic deploys on every push

## Decision Outcome

Chosen option: "Render as a Docker web service, deployed by a CI deploy hook", because it offers the required parts on a free tier, and the deploy hook lets CI start a deploy only after the build, the tests and the image check pass on `main`. The blueprint is [render.yaml](../../render.yaml).

### Consequences

* Good, because deploys wait for the tests and the image check.
* Good, because the host and the database are defined in code.
* Bad, because the free web service sleeps when idle. [DEFENSE.md](../DEFENSE.md) gives a cold start of about one minute.
* Bad, because the free database has a limited lifetime.

### Confirmation

`autoDeploy: false` in `render.yaml`. The `deploy` job in `.github/workflows/ci.yml` needs `build-test` and `docker` and runs only on `main`. The deploy hook is read from the `RENDER_DEPLOY_HOOK_URL` secret.

## Pros and Cons of the Options

### Azure App Service

* Good, because it is a mature host.
* Bad, because it needs more setup, and an always-on plan costs money. [DEFENSE.md](../DEFENSE.md) rejects it.

### Fly.io

* Good, because it runs native Docker.
* Bad, because it needs a credit card and more operations work. [DEFENSE.md](../DEFENSE.md) rejects it.

### Render automatic deploys on every push

* Good, because no CI step is needed for deploys.
* Bad, because a commit that fails the tests would still deploy. `autoDeploy: false` exists so that broken commits never deploy.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `render.yaml` and `Dockerfile` (both added 2026-09-23), `.github/workflows/ci.yml` (added 2026-09-23), `docs/DEFENSE.md`. The date is corrected from "unknown" to 2026-09-23, the earliest git evidence. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: `render.yaml` sets `PORT`, but the `Dockerfile` sets `ASPNETCORE_HTTP_PORTS`. The code does not read `PORT` directly (inferred). Check the port before any change to either file.
