# 2. Architecture constraints

These constraints limit the design. Technical ones come from the manifests and the project rules. Organisational ones come from the assignment and the phase plan.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| .NET 10 LTS, C# with nullable types on and warnings treated as errors | [Directory.Build.props](../../Directory.Build.props), [global.json](../../global.json) |
| Blazor Web App, global Interactive Server mode, prerendering off. Only the sign-in pages stay static. See [ADR-0002](../04-adr/0002-blazor-server-without-prerendering.md). | `src/CvPlatform.Web/Components/App.razor`, [CLAUDE.md](../../CLAUDE.md) §1 |
| PostgreSQL 17 with EF Core 10 and Npgsql. See [ADR-0003](../04-adr/0003-postgresql-with-ef-core-dbcontext-factory.md). | `src/CvPlatform.Web/Data/AppDbContext.cs`, [Directory.Packages.props](../../Directory.Packages.props) |
| ASP.NET Core Identity with cookies, Google and GitHub as the only external providers. See [ADR-0004](../04-adr/0004-external-sign-in-with-aspnet-identity.md). | `src/CvPlatform.Web/Program.cs`, [CLAUDE.md](../../CLAUDE.md) §1 |
| MudBlazor 9.10.0 for all UI | [Directory.Packages.props](../../Directory.Packages.props), [CLAUDE.md](../../CLAUDE.md) §1 |
| The Domain project has no package references | `src/CvPlatform.Domain/CvPlatform.Domain.csproj`, `tests/CvPlatform.Domain.Tests/DomainDependencyTests.cs` |
| Migrations run at startup, so the app runs as a single instance | `src/CvPlatform.Web/Program.cs` (comment), [DEFENSE.md](../DEFENSE.md) |
| Data Protection keys are stored in the database, because containers are ephemeral | `src/CvPlatform.Web/Program.cs`, `src/CvPlatform.Web/Data/AppDbContext.cs` |
| Hosting on Render as a Docker web service, with WebSockets. See [ADR-0006](../04-adr/0006-render-docker-hosting-with-ci-deploy-hook.md). | [render.yaml](../../render.yaml), [DEFENSE.md](../DEFENSE.md) |
| Banned: MediatR, AutoMapper, generic repositories or units of work over EF, lazy-loading proxies, the EF InMemory provider, Newtonsoft.Json, raw SQL except parameterized SQL with a comment | [CLAUDE.md](../../CLAUDE.md) §1 |
| Blazor Server rules: one short-lived DbContext per operation, no DbContext in components, lists paged and sorted in the database | [CLAUDE.md](../../CLAUDE.md) §3 |

## Organisational constraints

- One author maintains the project. The author must explain and change every line during a live defense ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §0).
- Work runs phase by phase. Each phase ends deployed, with [DEFENSE.md](../DEFENSE.md) updated ([CLAUDE.md](../../CLAUDE.md) §0, §13).
- The free hosting tier limits sleep time and database lifetime ([render.yaml](../../render.yaml), [DEFENSE.md](../DEFENSE.md)).
- The assignment lists 23.09.2026 as the submission date ([REQUIREMENTS.md](../REQUIREMENTS.md)).

## Conventions

- File-scoped namespaces, `sealed` classes by default, primary constructors for dependency injection, `record` types for data transfer ([CLAUDE.md](../../CLAUDE.md) §14).
- Expected failures are returned as results (`SaveResult<T>`), not thrown ([CLAUDE.md](../../CLAUDE.md) §14).
- Comments explain why, not what ([CLAUDE.md](../../CLAUDE.md) §14).
- Every UI string goes through the localizer ([CLAUDE.md](../../CLAUDE.md) §11).
- Commit messages use Conventional Commits, one concern per commit ([CLAUDE.md](../../CLAUDE.md) §14).
- Feature code lives in vertical slices under `src/CvPlatform.Web/Features/` ([CLAUDE.md](../../CLAUDE.md) §2).

**Evidence:** `Directory.Build.props`, `global.json`, `Directory.Packages.props`, `render.yaml`, `src/CvPlatform.Web/Program.cs`, `CLAUDE.md`, `docs/REQUIREMENTS.md`
