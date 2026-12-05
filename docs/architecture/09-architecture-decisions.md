# 9. Architecture decisions

Each decision is an ADR in [docs/adr](../adr/README.md). Decisions without an ADR are listed in section 4 and in [DEFENSE.md](../DEFENSE.md).

| ADR | Title | Status | Date | Section |
|-----|-------|--------|------|---------|
| [ADR-0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 | This section |
| [ADR-0002](../adr/0002-blazor-server-without-prerendering.md) | Blazor Web App in Interactive Server mode without prerendering | accepted | 2026-09-23 | [4](04-solution-strategy.md), [6](06-runtime-view.md) |
| [ADR-0003](../adr/0003-postgresql-with-ef-core-dbcontext-factory.md) | PostgreSQL with EF Core and a DbContext factory | accepted | 2026-09-23 | [4](04-solution-strategy.md), [8](08-crosscutting-concepts.md) |
| [ADR-0004](../adr/0004-external-sign-in-with-aspnet-identity.md) | External sign-in only, with ASP.NET Core Identity | accepted | 2026-09-23 | [6](06-runtime-view.md), [8](08-crosscutting-concepts.md) |
| [ADR-0005](../adr/0005-attribute-types-in-one-domain-catalog.md) | Attribute types described once in a Domain catalog | accepted | 2026-09-24 | [4](04-solution-strategy.md), [5](05-building-block-view.md) |
| [ADR-0006](../adr/0006-render-docker-hosting-with-ci-deploy-hook.md) | Hosting on Render as a Docker service, deployed by CI | accepted | unknown | [7](07-deployment-view.md) |

Dates are the earliest dated evidence in the repo, or `unknown`. See each ADR's "Backfilled" line.
