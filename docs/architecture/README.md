# Architecture (arc42)

This is the architecture documentation for the CV Management Platform, written in the arc42 template. The platform is a Blazor Web App with interactive server rendering, backed by PostgreSQL, with sign-in through Google and GitHub. Candidates build one profile and generate CVs for positions. Recruiters define positions and browse CVs. Administrators manage the attribute library and users. The current code covers sign-in, roles, the user list, the attribute library, language and theme choices, and a health check. The profile, positions, CVs, search and discussions are planned and not yet built. Each section says which parts are real and which are planned.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Related: [ADR index](../adr/README.md), [requirements traceability matrix](../requirements/traceability-matrix.md).
