---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# PostgreSQL with EF Core and a DbContext factory

## Context and Problem Statement

The data is relational. It has unique names, optimistic version checks and planned full-text search over generated `tsvector` columns ([CLAUDE.md](../../CLAUDE.md) §4, §8). Blazor Server keeps a scope alive for the whole browser session, so a scoped `DbContext` would be shared by concurrent event handlers ([CLAUDE.md](../../CLAUDE.md) §3). Which data store and access layer should the app use?

## Decision Drivers

* Unique names and version checks must be enforced by the database.
* A context must not outlive one operation in a Blazor Server circuit.
* The host offers a managed PostgreSQL database on its free plan ([render.yaml](../../render.yaml)).

## Considered Options

* PostgreSQL 17 with EF Core 10, Npgsql and `IDbContextFactory<AppDbContext>`
* Scoped `AppDbContext` injected into components
* EF Core InMemory provider for tests
* Separate migration job or an EF bundle

## Decision Outcome

Chosen option: "PostgreSQL 17 with EF Core 10, Npgsql and `IDbContextFactory<AppDbContext>`", because the database enforces the constraints the code relies on, services create one short-lived context per operation, and the host offers PostgreSQL.

### Consequences

* Good, because the database enforces unique names, the version checks and the sort order that the code relies on.
* Good, because integration tests run the real migrations on PostgreSQL.
* Bad, because a failing migration stops the app at startup.
* Bad, because migrations must move to a separate step before the app runs on more than one instance.

### Confirmation

Services take `IDbContextFactory<AppDbContext>` (`src/CvPlatform.Web/Features/Attributes/AttributeService.cs`). The factory is registered in `src/CvPlatform.Web/Program.cs`. The web tests use `PostgresWebAppFactory`, which starts a real PostgreSQL 17 container with Testcontainers.

## Pros and Cons of the Options

### Scoped AppDbContext injected into components

* Good, because dependency injection is simpler.
* Bad, because concurrent use errors and stale tracked entities occur within one circuit ([DEFENSE.md](../DEFENSE.md), P0).

### EF Core InMemory provider for tests

* Good, because tests are fast and need no container.
* Bad, because it does not enforce constraints, transactions or SQL translation. [CLAUDE.md](../../CLAUDE.md) §1 bans it.

### Separate migration job or an EF bundle

* Good, because it is safer when several instances start together.
* Bad, because it adds a deploy step. The app runs as a single instance, so startup migration is enough ([DEFENSE.md](../DEFENSE.md), P0).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/CvPlatform.Web/Data/Migrations/20260923100939_Initial.cs` (added 2026-09-23), `src/CvPlatform.Web/Program.cs`, `render.yaml`, `docs/DEFENSE.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: the free PostgreSQL plan has a limited lifetime ([DEFENSE.md](../DEFENSE.md)). Data on an expired plan is lost unless the plan is upgraded or the data is backed up first.
