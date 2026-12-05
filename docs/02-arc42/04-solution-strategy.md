# 4. Solution strategy

The main technology and structure choices are below. Each choice that has an ADR links to it. Choices without an ADR cite the project rule that sets them.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Keep each page to one set of queries | Blazor Web App in Interactive Server mode, prerendering off | [ADR-0002](../04-adr/0002-blazor-server-without-prerendering.md) |
| Store relational data with constraints and one short context per operation | PostgreSQL 17 with EF Core 10, `IDbContextFactory<AppDbContext>`, migrations at startup | [ADR-0003](../04-adr/0003-postgresql-with-ef-core-dbcontext-factory.md) |
| Sign users in without storing passwords, and accept only verified emails | ASP.NET Core Identity with cookies; Google and GitHub only; a custom GitHub handler | [ADR-0004](../04-adr/0004-external-sign-in-with-aspnet-identity.md) |
| Describe each attribute type once | One catalog in the Domain project, with types stored by name | [ADR-0005](../04-adr/0005-attribute-types-in-one-domain-catalog.md) |
| Host on a free tier and deploy only after the checks pass | Render as a Docker web service, with a CI deploy hook and `autoDeploy` off | [ADR-0006](../04-adr/0006-render-docker-hosting-with-ci-deploy-hook.md) |
| No silent overwrites (quality goal 2 in [§1](01-introduction-and-goals.md)) | An integer `Version` on each versioned aggregate, checked on save; a field-level merge in the editor | [ADR-0007](../04-adr/0007-optimistic-concurrency-with-version-tokens.md) |
| Keep the Domain free of framework code and the web project organised by feature | Vertical feature slices under `src/CvPlatform.Web/Features/`; a pure Domain project | No ADR (rule in [CLAUDE.md](../../CLAUDE.md) §2) |
| Least custom UI code | MudBlazor for all UI | No ADR (rule in [CLAUDE.md](../../CLAUDE.md) §1) |
| Language and theme without JavaScript on static pages | Cookies set by POST endpoints, also saved for signed-in users | No ADR ([DEFENSE.md](../DEFENSE.md), P1) |
| Authorization that holds even if a page is hidden | Checks inside services, using a policy and roles | No ADR ([CLAUDE.md](../../CLAUDE.md) §3, §10) |
| Fast, bounded lists (quality goal of performance in [§10](10-quality-requirements.md)) | Paging, sorting and filtering in the database, with one count and one page query | No ADR ([CLAUDE.md](../../CLAUDE.md) §3; `src/CvPlatform.Web/Features/Admin/UserAdminService.cs`) |

## How the choices fit together

The browser opens one long-lived connection to the server. Each page runs in that connection, and its services open short database contexts. The Domain project holds the rules that do not need a framework. The web project holds everything else. Tests cover the Domain on its own, and the web project against a real PostgreSQL 17 container.

**Evidence:** `src/CvPlatform.Web/Components/App.razor`, `src/CvPlatform.Web/Program.cs`, `src/CvPlatform.Domain/`, `render.yaml`, `.github/workflows/ci.yml`
