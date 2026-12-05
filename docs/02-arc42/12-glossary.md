# 12. Glossary

Terms are sorted alphabetically. Terms marked "planned" are in the project rules but not yet in the code.

| Term | Meaning in this project |
|------|-------------------------|
| ADR | Architecture Decision Record. A short, numbered file that records one decision ([ADR index](../04-adr/README.md)). |
| Access rule | A rule that decides who can see a position, based on attribute values. Planned ([CLAUDE.md](../../CLAUDE.md) §5). |
| Administrator | A role that maintains the attribute library and the users. The planned rule that it passes every owner check is not built yet ([CLAUDE.md](../../CLAUDE.md) §10). |
| Attribute | A named field in the library, such as "First name". It has a type and a category. |
| Attribute option | One choice of a Dropdown attribute, with a label and a sort order. |
| Attribute type | One of eight kinds of value: String, Text, Number, Date, Period, Boolean, Dropdown or Image. |
| Blazor Server | Blazor mode where UI logic runs on the server and the browser gets updates over a WebSocket. |
| Bootstrap administrator | The administrator given by `Admin__BootstrapEmails`, while no administrator exists. |
| Candidate | The default role. A candidate builds a profile and CVs (planned). |
| Circuit | The live server-side connection that a Blazor Server user keeps open for the session. |
| Conflict | The result when a save uses a version that is no longer current. |
| CV | A view built from a profile and a position. Planned ([CLAUDE.md](../../CLAUDE.md) §7). |
| Data Protection keys | Keys that encrypt the auth and antiforgery cookies. Stored in the database here. |
| DbContext factory | `IDbContextFactory<AppDbContext>`. Creates one short-lived database context per operation. |
| Deploy hook | A URL that starts a Render deploy when it receives a POST. |
| EF Core | Entity Framework Core. The data access library. |
| External login | Sign-in with a provider account, such as Google or GitHub. |
| Forwarded headers | Headers from the proxy that tell the app the original scheme and client address. |
| Health check | The endpoint at `/health`. It reports whether the app can reach the database. |
| Interactive server rendering | Blazor render mode with events handled on the server. Prerendering is off here. |
| MudBlazor | The component library used for all UI. |
| Npgsql | The .NET driver for PostgreSQL. |
| Optimistic concurrency | Saves check a version number instead of taking locks. A stale save is a conflict. See [ADR-0007](../04-adr/0007-optimistic-concurrency-with-version-tokens.md). |
| Positions | Roles that recruiters define, with an attribute template. Planned ([CLAUDE.md](../../CLAUDE.md) §4). |
| Prerendering | Rendering a page on the server before the interactive part starts. Off here. |
| Profile | The one-to-one record for a user. It holds a version. Values and projects are planned. |
| Recruiter | A role that maintains the attribute library now. Browsing positions and CVs, and discussing positions, are planned. |
| RTM | Requirements traceability matrix. Maps each requirement to its design, code, tests and status. |
| System attribute | A seeded attribute that cannot be deleted: First name, Last name, Location or Photo. |
| Testcontainers | A library that starts real services, such as PostgreSQL, in Docker for tests. |
| Three-way merge | Merging a field from the user's copy, the copy the user loaded and the server copy. Only a field changed on both sides is a conflict. |
| Verified email | An email address that the provider marks as verified. Only these are used. |
| Version token | The integer `Version` on a versioned row, used as the EF concurrency token. |
