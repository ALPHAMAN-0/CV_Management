# 9. Architecture decisions

Each decision is an ADR in [the ADR folder](../04-adr/README.md). Decisions without an ADR are listed in [§4](04-solution-strategy.md) and in [DEFENSE.md](../DEFENSE.md).

| ADR | Title | Status | Date | Shapes section |
|-----|-------|--------|------|----------------|
| [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-09-23 | This section |
| [ADR-0002](../04-adr/0002-blazor-server-without-prerendering.md) | Blazor Web App in Interactive Server mode without prerendering | accepted | 2026-09-23 | [4](04-solution-strategy.md), [6](06-runtime-view.md) |
| [ADR-0003](../04-adr/0003-postgresql-with-ef-core-dbcontext-factory.md) | PostgreSQL with EF Core and a DbContext factory | accepted | 2026-09-23 | [4](04-solution-strategy.md), [8](08-crosscutting-concepts.md) |
| [ADR-0004](../04-adr/0004-external-sign-in-with-aspnet-identity.md) | External sign-in only, with ASP.NET Core Identity | accepted | 2026-09-23 | [6](06-runtime-view.md), [8](08-crosscutting-concepts.md) |
| [ADR-0005](../04-adr/0005-attribute-types-in-one-domain-catalog.md) | Attribute types described once in a Domain catalog | accepted | 2026-09-25 | [4](04-solution-strategy.md), [5](05-building-block-view.md) |
| [ADR-0006](../04-adr/0006-render-docker-hosting-with-ci-deploy-hook.md) | Hosting on Render as a Docker service, deployed by CI | accepted | 2026-09-23 | [7](07-deployment-view.md) |
| [ADR-0007](../04-adr/0007-optimistic-concurrency-with-version-tokens.md) | Optimistic concurrency with version tokens and a field-level merge | accepted | 2026-09-23 | [6](06-runtime-view.md), [8](08-crosscutting-concepts.md), [10](10-quality-requirements.md) |

Dates are the earliest git evidence for each decision. Each ADR's "More Information" section says how it was backfilled.
