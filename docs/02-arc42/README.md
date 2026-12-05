# 2. arc42: the architecture of the CV Platform

The CV Platform is a Blazor Web App (ASP.NET Core 10, Interactive Server mode with prerendering off) with MudBlazor for the user interface. It stores data in PostgreSQL 17 through EF Core, and signs users in with Google or GitHub through ASP.NET Core Identity. The code is one web project, `src/CvPlatform.Web`, and one dependency-free rules project, `src/CvPlatform.Domain`. It runs as one Docker container on Render.

The current code covers sign-in, roles, the user list, the attribute library, the language and theme choices and a health check. The profile, positions, CVs, search, discussions and the home page are planned and not yet built. Each section says which parts are real and which are planned.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the platform is for, the features built so far, quality goals and stakeholders. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Fixed technical choices (.NET 10, Blazor, PostgreSQL, Render), the single-instance rule and the coding conventions. |
| 3 | [Context and scope](03-context-and-scope.md) | The three roles, the two sign-in providers, the database and the deploy hook, and what is in and out of scope. |
| 4 | [Solution strategy](04-solution-strategy.md) | The main technology and structure choices, each with its ADR where one exists. |
| 5 | [Building block view](05-building-block-view.md) | The projects, the folders of the web project and what each block is responsible for. |
| 6 | [Runtime view](06-runtime-view.md) | Four flows from the code: sign-in, a save with a conflict, the user list and the language switch. |
| 7 | [Deployment view](07-deployment-view.md) | CI, the Docker image, Render, local Docker Compose, and the environment variable names. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Authentication, authorization, validation, errors, persistence, concurrency, localization and security headers. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The index of ADRs, with the section of this document that each one shapes. |
| 10 | [Quality requirements](10-quality-requirements.md) | A quality tree and eight quality scenarios, with the test or code that backs each one. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known risks from the code and configuration, with suggested mitigations. |
| 12 | [Glossary](12-glossary.md) | Project and architecture terms, in alphabetical order. |

## Quick tour

For a ten-minute overview, read §1 (what the system is for), §3 (its context), §4 (its main choices) and §5 (its building blocks). The C4 diagrams that these sections refer to are in [the C4 model](../03-c4-model/README.md). The decisions are in [the ADR index](../04-adr/README.md). Requirements and their status are in the [RTM](../05-rtm/README.md).
