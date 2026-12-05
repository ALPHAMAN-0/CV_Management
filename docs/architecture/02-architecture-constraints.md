# 2. Architecture constraints

## Technical constraints
| Constraint | Source |
|------------|--------|
| .NET 10 LTS, C# with nullable types on and warnings treated as errors | [Directory.Build.props](../../Directory.Build.props), [global.json](../../global.json) |
| Blazor Web App, interactive server rendering, prerendering off | [CLAUDE.md](../../CLAUDE.md) §1, `src/CvPlatform.Web/Components/App.razor` |
| PostgreSQL with EF Core 10 and Npgsql | [CLAUDE.md](../../CLAUDE.md) §1, `src/CvPlatform.Web/Data/AppDbContext.cs` |
| ASP.NET Core Identity with cookies, Google and GitHub as external providers | [CLAUDE.md](../../CLAUDE.md) §1, `src/CvPlatform.Web/Program.cs` |
| MudBlazor 9.10.0 for all UI | [Directory.Packages.props](../../Directory.Packages.props), [CLAUDE.md](../../CLAUDE.md) §1 |
| The Domain project has no package references | `src/CvPlatform.Domain/CvPlatform.Domain.csproj`, `tests/CvPlatform.Domain.Tests/DomainDependencyTests.cs` |
| Migrations run at startup, so the app runs as a single instance | `src/CvPlatform.Web/Program.cs` (comment), [DEFENSE.md](../DEFENSE.md) |
| Data Protection keys are stored in the database | `src/CvPlatform.Web/Program.cs`, `src/CvPlatform.Web/Data/AppDbContext.cs` |
| Hosting on Render as a Docker web service, with WebSockets | [render.yaml](../../render.yaml), [DEFENSE.md](../DEFENSE.md) |
| Banned: MediatR, AutoMapper, generic repositories or units of work over EF, lazy-loading proxies, the EF InMemory provider, Newtonsoft.Json, raw SQL except parameterized SQL with a comment | [CLAUDE.md](../../CLAUDE.md) §1 |
| Blazor Server rules: one short-lived DbContext per operation, no DbContext in components | [CLAUDE.md](../../CLAUDE.md) §3 |

## Organisational constraints
- One author maintains the project. The author must explain and change every line during a live defense ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §0).
- Work runs phase by phase. Each phase ends deployed, with [DEFENSE.md](../DEFENSE.md) updated ([CLAUDE.md](../../CLAUDE.md) §0, §13).
- The free hosting tier sets the limits on sleep time and database lifetime ([render.yaml](../../render.yaml), [DEFENSE.md](../DEFENSE.md)).
- The assignment lists 23.09.2026 as the submission date ([REQUIREMENTS.md](../REQUIREMENTS.md)).

## Conventions
- File-scoped namespaces, `sealed` classes by default, primary constructors for dependency injection, `record` types for data transfer ([CLAUDE.md](../../CLAUDE.md) §14).
- Expected failures are returned as results (`SaveResult`), not thrown ([CLAUDE.md](../../CLAUDE.md) §14).
- Comments explain why, not what ([CLAUDE.md](../../CLAUDE.md) §14).
- Every UI string goes through the localizer ([CLAUDE.md](../../CLAUDE.md) §11).
- Commit messages use Conventional Commits, one concern per commit ([CLAUDE.md](../../CLAUDE.md) §14).
- Feature code lives in vertical slices under `src/CvPlatform.Web/Features/` ([CLAUDE.md](../../CLAUDE.md) §2).
