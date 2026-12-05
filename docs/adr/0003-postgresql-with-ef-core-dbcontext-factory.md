# ADR-0003: PostgreSQL with EF Core and a DbContext factory

**Date**: 2026-09-23
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-09-23 above is the date of the earliest evidence (the Initial migration).

## Context
The data is relational. It has unique names, optimistic version checks and planned full-text search over generated `tsvector` columns ([CLAUDE.md](../../CLAUDE.md) §4, §8). Blazor Server keeps a scope alive for the whole browser session, so a scoped `DbContext` would be shared by concurrent event handlers ([CLAUDE.md](../../CLAUDE.md) §3.1). The host offers a managed PostgreSQL database on its free plan ([render.yaml](../../render.yaml)).

## Decision
We store data in PostgreSQL 17 through EF Core 10 and the Npgsql provider. Services receive `IDbContextFactory<AppDbContext>` and create one short-lived context per operation. The app applies migrations at startup.

## Alternatives Considered
### Alternative 1: Inject a scoped AppDbContext into components
- **Pros**: simpler dependency injection.
- **Cons**: concurrent use errors and stale tracked entities within one circuit.
- **Why not**: [DEFENSE.md](../DEFENSE.md) rejects it (P0).

### Alternative 2: EF Core InMemory provider for tests
- **Pros**: fast tests with no container.
- **Cons**: it does not enforce constraints, transactions or SQL translation.
- **Why not**: [CLAUDE.md](../../CLAUDE.md) §1 bans it, and [DEFENSE.md](../DEFENSE.md) gives the same reason. The web tests use a real PostgreSQL container.

### Alternative 3: Separate migration job or an EF bundle
- **Pros**: safer when several instances start together.
- **Cons**: one more deploy step.
- **Why not**: the app runs as a single instance, so startup migration is enough ([DEFENSE.md](../DEFENSE.md), P0).

## Consequences
### Positive
- The database enforces unique names, the version checks and the sort order that the code relies on.
- Integration tests run the real migrations on PostgreSQL.

### Negative
- A failing migration stops the app at startup.
- Migrations must move to a separate step before the app runs on more than one instance.

### Risks
- The free PostgreSQL plan has a limited lifetime ([DEFENSE.md](../DEFENSE.md)). Data on an expired plan is lost unless it is upgraded or backed up first.
