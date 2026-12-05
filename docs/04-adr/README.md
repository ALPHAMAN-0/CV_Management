# Architecture Decision Records

This folder records the significant technical decisions of the CV Platform in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-09-23 |
| [0002](0002-blazor-server-without-prerendering.md) | Blazor Web App in Interactive Server mode without prerendering | accepted | 2026-09-23 |
| [0003](0003-postgresql-with-ef-core-dbcontext-factory.md) | PostgreSQL with EF Core and a DbContext factory | accepted | 2026-09-23 |
| [0004](0004-external-sign-in-with-aspnet-identity.md) | External sign-in only, with ASP.NET Core Identity | accepted | 2026-09-23 |
| [0005](0005-attribute-types-in-one-domain-catalog.md) | Attribute types described once in a Domain catalog | accepted | 2026-09-25 |
| [0006](0006-render-docker-hosting-with-ci-deploy-hook.md) | Hosting on Render as a Docker service, deployed by CI | accepted | 2026-09-23 |
| [0007](0007-optimistic-concurrency-with-version-tokens.md) | Optimistic concurrency with version tokens and a field-level merge | accepted | 2026-09-23 |

Dates are the earliest git evidence for each decision. The [template](template.md) is the blank MADR 4.0 form.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is in `main`, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
