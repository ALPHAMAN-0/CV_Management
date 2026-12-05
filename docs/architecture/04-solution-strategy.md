# 4. Solution strategy

The main technology and structure choices are below. Each choice that has an ADR links to it.

| Area | Choice | Why, in short | Record |
|------|--------|---------------|--------|
| UI model | Blazor Web App, interactive server, prerendering off | One query per page, less code | [ADR-0002](../adr/0002-blazor-server-without-prerendering.md) |
| Data | PostgreSQL with EF Core and `IDbContextFactory` | Constraints enforced; one context per operation | [ADR-0003](../adr/0003-postgresql-with-ef-core-dbcontext-factory.md) |
| Sign-in | ASP.NET Core Identity, Google and GitHub only | No passwords stored; verified emails only | [ADR-0004](../adr/0004-external-sign-in-with-aspnet-identity.md) |
| Attribute behaviour | One catalog in the Domain project | Rules for each type in one place | [ADR-0005](../adr/0005-attribute-types-in-one-domain-catalog.md) |
| Hosting and deploy | Render, Docker, CI deploy hook | Free tier, managed database, gated deploys | [ADR-0006](../adr/0006-render-docker-hosting-with-ci-deploy-hook.md) |
| Structure | Vertical feature slices under `src/CvPlatform.Web/Features/`, pure Domain project | Each feature holds its own pages and services | No ADR (rule in [CLAUDE.md](../../CLAUDE.md) §2) |
| UI library | MudBlazor for all UI | Least custom UI code | No ADR (rule in [CLAUDE.md](../../CLAUDE.md) §1) |
| Concurrency | An integer `Version` on each versioned aggregate, checked on save | No silent overwrites | No ADR ([CLAUDE.md](../../CLAUDE.md) §6; `src/CvPlatform.Web/Features/Attributes/AttributeService.cs`) |
| Language and theme | Cookies set by POST endpoints, saved for signed-in users | Works on static pages without JavaScript | No ADR ([DEFENSE.md](../DEFENSE.md), P1) |
| Authorization | Checks inside services, using policies and roles | Hiding a page is not a security boundary | No ADR ([CLAUDE.md](../../CLAUDE.md) §3, §10) |

## How the choices fit together
The browser opens one long-lived connection to the server. Each page runs in that connection, and its services open short database contexts. The Domain project holds the rules that do not need a framework. The web project holds everything else. Tests cover the Domain on its own, and the web project against a real PostgreSQL container.
