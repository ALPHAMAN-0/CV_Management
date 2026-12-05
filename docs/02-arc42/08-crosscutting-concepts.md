# 8. Crosscutting concepts

These concepts apply to many parts of the code. Each one says how it works and where it is.

## Authentication

- Cookies from ASP.NET Core Identity. The default scheme is the Identity application scheme (`src/CvPlatform.Web/Program.cs`).
- Sign-in uses Google or GitHub only. See [ADR-0004](../04-adr/0004-external-sign-in-with-aspnet-identity.md).
- Email trust: Google's `email_verified` claim must be `true`. For GitHub, `VerifiedEmailGitHubHandler` takes only an address that is both primary and verified.
- Sign-in revalidation: the auth state provider checks the security stamp of each connected user every 30 minutes (`RevalidationInterval`).
- Immediate revocation is in the rules ([CLAUDE.md](../../CLAUDE.md) §10). The code has no push event for it yet, so a removed role takes effect within 30 minutes (see [R-02](11-risks-and-technical-debt.md)).

## Authorization

- Roles: Candidate, Recruiter and Administrator. Role names are constants in `AppRoles`.
- Policy `RecruiterOrAdmin` allows Recruiter or Administrator. The attribute library pages and services use it. The user list is for Administrator only.
- Services check the role themselves, not only the page. `AttributeService` and `UserAdminService` do this. Pages use `[Authorize]` as a first guard ([CLAUDE.md](../../CLAUDE.md) §3, rule 5).
- A signed-in user without the role sees an access denied page. An anonymous user goes to sign-in.

## Validation

- Attribute rules are in the Domain: `AttributeValidation` checks name and description lengths, the option labels and the option count.
- Validation returns field names with English messages. The UI looks up the messages as resource keys.
- Enum values are checked with `Enum.IsDefined` before they are used (`AttributeService.cs`).

## Error handling

- Expected failures return results: `SaveResult<T>` has `Saved`, `Conflict`, `Invalid`, `Forbidden` and `NotFound`.
- The list, get and delete methods of `AttributeService` and the list method of `UserAdminService` throw `UnauthorizedAccessException` when the caller lacks the role. The create and save methods return `Forbidden` instead.
- Production errors go to `/Error`, and unknown pages go to `/not-found`. Production also uses HSTS.
- Provider error text from the URL is logged and never shown.

## Logging

- `ILogger` is used for provider errors and for Identity errors. Users see a localized message instead.
- Development turns on EF Core SQL command logging (`Microsoft.EntityFrameworkCore.Database.Command` at Information, in `appsettings.Development.json`) and sensitive data logging (in `Program.cs`). Production does not.

## Persistence

- EF Core 10 with Npgsql. Entities are configured with the Fluent API ([CLAUDE.md](../../CLAUDE.md) §4).
- Enums are stored by name, so reordering enum members changes nothing stored. Set in `AttributeDefinitionConfiguration`.
- Names are unique by their normalized form. A `text_pattern_ops` index serves prefix lookups.
- Each list query runs as one count and one page query, with `Skip` and `Take`.
- Migrations run at startup. There are three: the Initial migration, `AddProfileAndUserPreferences` and `AddAttributeLibrary`, in `src/CvPlatform.Web/Data/Migrations/`.
- Data Protection keys are stored in the database, so redeploys keep users signed in ([DEFENSE.md](../DEFENSE.md)).

## Concurrency

- `Version` is an integer concurrency token on each versioned row. A save with a stale version becomes a conflict. See Flow 2 in the [runtime view](06-runtime-view.md) and [ADR-0007](../04-adr/0007-optimistic-concurrency-with-version-tokens.md).
- A save of attribute options also bumps the version, because EF checks the token only on rows it updates.
- The `UPDATE` statement also uses the version, so a save that lands between the read and the write does not overwrite.

## Localization

- Every UI string is a localizer call with the English text as the key, so English needs no resource file.
- Bengali is in `src/CvPlatform.Web/Resources/SharedResource.bn.resx`. MudBlazor's own texts use the same resource through `SharedMudLocalizer`.
- The supported cultures are `en` and `bn` ([Preferences.cs](../../src/CvPlatform.Web/Infrastructure/Preferences.cs)).
- User content is never translated ([CLAUDE.md](../../CLAUDE.md) §11).

## Preferences

- Language and theme are cookies. Only the first HTTP request of a page can read them, so `src/CvPlatform.Web/Components/App.razor` reads the theme cookie and passes it down.
- Signed-in users also have the choice saved on their account. At sign-in, the saved choice is written back to the cookies.
- The switch is a POST with an antiforgery token. A GET would let another site change a saved setting. The return URL must be local.

## Security headers and transport

- HTTPS is enforced by `UseHttpsRedirection`. HSTS is on outside Development.
- Forwarded headers are read for `X-Forwarded-For` and `X-Forwarded-Proto`. The known-proxy lists are cleared, because the proxy address is not known ([Program.cs](../../src/CvPlatform.Web/Program.cs)).
- Authentication middleware runs after forwarded headers. A test covers this ([UserAdminTests.cs](../../tests/CvPlatform.Web.Tests/UserAdminTests.cs)).
- The repo sets no custom Content-Security-Policy or similar header (inferred from a search of the source).

## Testing

- Domain tests run without a database. A Domain test fails if the Domain project references anything beyond the base class library.
- Web tests use `WebApplicationFactory` with a real PostgreSQL 17 container from Testcontainers. The EF InMemory provider is banned ([CLAUDE.md](../../CLAUDE.md) §1).

**Evidence:** `src/CvPlatform.Web/Program.cs`, `src/CvPlatform.Web/Features/Attributes/AttributeService.cs`, `src/CvPlatform.Web/Features/Admin/UserAdminService.cs`, `src/CvPlatform.Web/Infrastructure/Preferences.cs`, `src/CvPlatform.Web/Data/Configurations/AttributeDefinitionConfiguration.cs`, `src/CvPlatform.Web/appsettings.Development.json`, `tests/`
