# Requirements traceability matrix

**Last updated:** 2026-12-05

## 1. Sources and status legend

**Sources.** [REQUIREMENTS.md](../REQUIREMENTS.md) holds the assignment text. It has no numbered feature list. The functional scope is in [CLAUDE.md](../../CLAUDE.md) §4 to §13, so most rows cite that file and its section. A row cites `docs/REQUIREMENTS.md` only where the assignment says the thing itself. Other rows cite [README.md](../../README.md), [DEFENSE.md](../DEFENSE.md), a config file, or the code.

**IDs.** `FR-NN` are functional requirements. `NFR-NN` are non-functional requirements.

**Status legend.**
- **Implemented**: the code does what the row says.
- **Partial**: part of the requirement is in the code.
- **Not implemented**: the docs describe it, but the code does not have it.
- **Unverified**: static reading cannot tell whether it holds.

## 2. Matrix

### Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Users sign in with a Google or GitHub account. | `CLAUDE.md` §10 | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-external-sign-in-with-aspnet-identity.md) | `src/CvPlatform.Web/Components/Account/Pages/Login.razor`, `src/CvPlatform.Web/Components/Account/Pages/ExternalLogin.razor`, `src/CvPlatform.Web/Program.cs` | `tests/CvPlatform.Web.Tests/SignInPageTests.cs` (error path only) | Implemented |
| FR-02 | A new user gets the Candidate role and a profile row on first sign-in. | `CLAUDE.md` §4, §10 | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-external-sign-in-with-aspnet-identity.md) | `src/CvPlatform.Web/Features/Account/UserOnboarding.cs`, `src/CvPlatform.Web/Features/Account/AppRoles.cs` | `tests/CvPlatform.Web.Tests/UserOnboardingTests.cs` | Implemented |
| FR-03 | Emails listed in `Admin:BootstrapEmails` become Administrator while no administrator exists. | `README.md` (Configuration), `CLAUDE.md` §10 | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-external-sign-in-with-aspnet-identity.md) | `src/CvPlatform.Web/Features/Account/UserOnboarding.cs` | `tests/CvPlatform.Web.Tests/UserOnboardingTests.cs` | Implemented |
| FR-04 | Administrators see a paged, sorted and searchable list of users, with role and blocked flags. | `CLAUDE.md` §10 | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/CvPlatform.Web/Features/Admin/Users.razor`, `src/CvPlatform.Web/Features/Admin/UserAdminService.cs` | `tests/CvPlatform.Web.Tests/UserAdminTests.cs` | Partial (view only, with no block, delete or role actions) |
| FR-05 | Administrators block and unblock users, delete users, and add or remove roles. | `CLAUDE.md` §10, §13 (P7) | [§11](../architecture/11-risks-and-technical-debt.md) (R-02 covers revocation) | None | None (no automated test) | Not implemented |
| FR-06 | Recruiters and administrators add, edit, rename, sort, filter and delete attributes, with their options and categories. | `CLAUDE.md` §4, §13 (P2) | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-attribute-types-in-one-domain-catalog.md) | `src/CvPlatform.Web/Features/Attributes/AttributeService.cs`, `src/CvPlatform.Web/Features/Attributes/Attributes.razor`, `src/CvPlatform.Web/Features/Attributes/AttributeEditor.razor`, `src/CvPlatform.Domain/AttributeDefinition.cs`, `src/CvPlatform.Domain/AttributeOption.cs` | `tests/CvPlatform.Web.Tests/AttributeServiceTests.cs` | Implemented |
| FR-07 | Attribute names, descriptions and options follow fixed rules: length limits, at least one option for Dropdown, and unique option labels. | `CLAUDE.md` §4 | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-attribute-types-in-one-domain-catalog.md) | `src/CvPlatform.Domain/AttributeValidation.cs`, `src/CvPlatform.Domain/AttributeDefinition.cs` | `tests/CvPlatform.Domain.Tests/AttributeValidationTests.cs`, `tests/CvPlatform.Domain.Tests/AttributeDefinitionTests.cs` | Implemented |
| FR-08 | The library supports eight attribute types: String, Text, Number, Date, Period, Boolean, Dropdown and Image. | `CLAUDE.md` §4, §5 | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-attribute-types-in-one-domain-catalog.md) | `src/CvPlatform.Domain/AttributeType.cs`, `src/CvPlatform.Domain/AttributeTypeCatalog.cs` | `tests/CvPlatform.Domain.Tests/AttributeTypeCatalogTests.cs` | Partial (types and catalog exist; no value editors or operators yet) |
| FR-09 | Four system attributes (First name, Last name, Location, Photo) are seeded at startup. They can be renamed but not deleted. | `CLAUDE.md` §4, §12 (5) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-postgresql-with-ef-core-dbcontext-factory.md) | `src/CvPlatform.Web/Data/Seed/SystemAttributes.cs`, `src/CvPlatform.Domain/SystemAttributeKey.cs`, `src/CvPlatform.Web/Features/Attributes/AttributeService.cs` | `tests/CvPlatform.Web.Tests/SystemAttributeSeedTests.cs`, `tests/CvPlatform.Web.Tests/AttributeServiceTests.cs` | Implemented |
| FR-10 | A save with a stale version is reported as a conflict. Changed fields are merged one by one, and the user chooses only where both sides changed the same field. | `CLAUDE.md` §6 | [§6](../architecture/06-runtime-view.md) | `src/CvPlatform.Web/Features/Attributes/AttributeService.cs`, `src/CvPlatform.Web/Features/Attributes/AttributeEditor.razor`, `src/CvPlatform.Web/Features/Attributes/AttributeConflictResolution.cs`, `src/CvPlatform.Web/Shared/ConflictDialog.razor`, `src/CvPlatform.Domain/ThreeWayMerge.cs` | `tests/CvPlatform.Web.Tests/AttributeServiceTests.cs`, `tests/CvPlatform.Web.Tests/AttributeConflictResolutionTests.cs`, `tests/CvPlatform.Domain.Tests/ThreeWayMergeTests.cs` | Implemented |
| FR-11 | Profile autosave every 7 seconds, with a status indicator and a save on navigation. | `CLAUDE.md` §6, §13 (P3) | [§6](../architecture/06-runtime-view.md) | None | None | Not implemented |
| FR-12 | Candidates enter values for attributes and add projects with tags on their profile. | `CLAUDE.md` §4, §13 (P3) | [§5](../architecture/05-building-block-view.md) | `src/CvPlatform.Domain/Profile.cs` (only an empty profile row exists) | None | Not implemented |
| FR-13 | Recruiters create, duplicate, edit and delete positions. A position has a title, an ordered attribute template, tags and a maximum number of projects. | `CLAUDE.md` §4, §13 (P4) | [§5](../architecture/05-building-block-view.md) | None | None | Not implemented |
| FR-14 | Each position has access rules. Candidates see only the positions whose rules they meet. Anonymous users see public positions only. | `CLAUDE.md` §5, §12 (2) | [§5](../architecture/05-building-block-view.md) | None | None | Not implemented |
| FR-15 | Candidates generate a CV per position from their profile, and publish or unpublish it. Recruiters see published CVs and like them. | `CLAUDE.md` §7, §13 (P5) | [§5](../architecture/05-building-block-view.md) | None | None | Not implemented |
| FR-16 | Full-text search over positions and CVs, from the app bar search box. | `CLAUDE.md` §8 | [§5](../architecture/05-building-block-view.md) | `src/CvPlatform.Web/Components/Layout/AppBar.razor` (search box only), `src/CvPlatform.Web/Features/Search/Search.razor` (placeholder page) | None | Not implemented |
| FR-17 | Real-time discussion posts per position, ordered by post id. Anonymous users can read discussions of public positions. | `CLAUDE.md` §9 | [§5](../architecture/05-building-block-view.md) | None | None | Not implemented |
| FR-18 | The home page shows the latest positions, the top CVs, a tag cloud and statistics. | `CLAUDE.md` §13 (P6) | [§5](../architecture/05-building-block-view.md) | `src/CvPlatform.Web/Components/Pages/Home.razor` (welcome text only) | None | Not implemented |
| FR-19 | The interface is available in English and Bengali. Signed-in users keep their choice. | `CLAUDE.md` §11, §12 (9) | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/CvPlatform.Web/Infrastructure/Preferences.cs`, `src/CvPlatform.Web/Infrastructure/SharedMudLocalizer.cs`, `src/CvPlatform.Web/Resources/SharedResource.bn.resx`, `src/CvPlatform.Web/Components/Layout/AppBar.razor` | `tests/CvPlatform.Web.Tests/PreferenceEndpointTests.cs`, `tests/CvPlatform.Web.Tests/SignInPageTests.cs` | Implemented |
| FR-20 | Light and dark themes, switched from the app bar. Signed-in users keep their choice. | `CLAUDE.md` §11 | [§8](../architecture/08-crosscutting-concepts.md) | `src/CvPlatform.Web/Infrastructure/Preferences.cs`, `src/CvPlatform.Web/Components/App.razor`, `src/CvPlatform.Web/Components/Layout/AppBar.razor` | `tests/CvPlatform.Web.Tests/PreferenceEndpointTests.cs` | Implemented |
| FR-21 | Every page has an app bar with the logo, search, language, theme and account menu. The navigation drawer shows only the links the user's role allows. | `CLAUDE.md` §11 | [§5](../architecture/05-building-block-view.md) | `src/CvPlatform.Web/Components/Layout/MainLayout.razor`, `src/CvPlatform.Web/Components/Layout/AppBar.razor`, `src/CvPlatform.Web/Components/Layout/NavMenu.razor` | None | Implemented |

### Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Lists load one page at a time, with sorting and filtering done in the database. | `CLAUDE.md` §3 (rules 3 and 4) | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `src/CvPlatform.Web/Features/Attributes/AttributeService.cs`, `src/CvPlatform.Web/Features/Admin/UserAdminService.cs` | `tests/CvPlatform.Web.Tests/AttributeServiceTests.cs`, `tests/CvPlatform.Web.Tests/UserAdminTests.cs` | Implemented |
| NFR-02 | Only provider-verified emails are used to create or link accounts. | `CLAUDE.md` §10, `docs/DEFENSE.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-external-sign-in-with-aspnet-identity.md) | `src/CvPlatform.Web/Program.cs`, `src/CvPlatform.Web/Infrastructure/VerifiedEmailGitHubHandler.cs`, `src/CvPlatform.Web/Components/Account/Pages/ExternalLogin.razor` | None (no automated test) | Implemented |
| NFR-03 | Services check the caller's role. Hiding a page is not enough. | `CLAUDE.md` §3 (rule 5), §5 | [§8](../architecture/08-crosscutting-concepts.md) | `src/CvPlatform.Web/Features/Attributes/AttributeService.cs`, `src/CvPlatform.Web/Features/Admin/UserAdminService.cs` | `tests/CvPlatform.Web.Tests/AttributeServiceTests.cs`, `tests/CvPlatform.Web.Tests/UserAdminTests.cs` | Implemented |
| NFR-04 | Behind the Render proxy, the app redirects to HTTPS and builds correct OAuth callback URLs. | `docs/DEFENSE.md`, `CLAUDE.md` §10 | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/CvPlatform.Web/Program.cs` | `tests/CvPlatform.Web.Tests/UserAdminTests.cs` | Implemented |
| NFR-05 | Sign-in cookies stay valid after a redeploy, because the Data Protection keys are in the database. | `docs/DEFENSE.md`, `CLAUDE.md` §10 | [§7](../architecture/07-deployment-view.md), [ADR-0003](../adr/0003-postgresql-with-ef-core-dbcontext-factory.md) | `src/CvPlatform.Web/Program.cs`, `src/CvPlatform.Web/Data/AppDbContext.cs` | None | Implemented |
| NFR-06 | The health endpoint at /health checks the database connection. | `README.md` (Run locally), `docs/DEFENSE.md` | [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-render-docker-hosting-with-ci-deploy-hook.md) | `src/CvPlatform.Web/Program.cs`, `render.yaml` | `tests/CvPlatform.Web.Tests/HealthEndpointTests.cs` (healthy case only) | Implemented |
| NFR-07 | Every push to `main` builds, runs the tests and checks the image before it deploys. | `docs/REQUIREMENTS.md` ("always keep a deployable version ready"), `CLAUDE.md` §0 | [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-render-docker-hosting-with-ci-deploy-hook.md) | `.github/workflows/ci.yml`, `Dockerfile`, `render.yaml` | `tests/CvPlatform.Web.Tests/HealthEndpointTests.cs` (run by the CI test step) | Implemented |
| NFR-08 | The Domain project has no package references and no framework references. | `CLAUDE.md` §2 | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-attribute-types-in-one-domain-catalog.md) | `src/CvPlatform.Domain/CvPlatform.Domain.csproj` | `tests/CvPlatform.Domain.Tests/DomainDependencyTests.cs` | Implemented |
| NFR-09 | Tables work on phones. They scroll sideways and do not turn into cards. | `CLAUDE.md` §11 | [§5](../architecture/05-building-block-view.md) | `src/CvPlatform.Web/Features/Attributes/Attributes.razor`, `src/CvPlatform.Web/Features/Admin/Users.razor` | None | Unverified (the code turns the card breakpoint off, but no one has checked a phone) |
| NFR-10 | Use ready-made libraries, and keep custom code small. | `docs/REQUIREMENTS.md` ("Use libraries as much as possible"), `CLAUDE.md` §1 | [§4](../architecture/04-solution-strategy.md) | `Directory.Packages.props` | None | Unverified (code size cannot be measured by reading) |
| NFR-11 | Services create one short-lived DbContext per operation. Components never use a DbContext. | `CLAUDE.md` §3 (rule 1) | [§4](../architecture/04-solution-strategy.md), [ADR-0003](../adr/0003-postgresql-with-ef-core-dbcontext-factory.md) | `src/CvPlatform.Web/Features/Attributes/AttributeService.cs`, `src/CvPlatform.Web/Features/Admin/UserAdminService.cs`, `src/CvPlatform.Web/Program.cs` | None | Implemented |

## 3. Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 32 (21 FR, 11 NFR) |
| Requirements with an automated test (test path in the Verification column) | 17 of 32 (11 FR, 6 NFR) |
| Implemented | 19 (10 FR, 9 NFR) |
| Partial | 2 (FR-04, FR-08) |
| Not implemented | 9 (FR-05, FR-11 to FR-18) |
| Unverified | 2 (NFR-09, NFR-10) |

Some tests cover only part of a requirement. Those cases are noted in the Verification column and in the gaps below.

## 4. Gaps

### Requirements without automated tests
- Implemented, with no test: FR-21, NFR-02, NFR-05, NFR-11.
- Unverified, with no test: NFR-09, NFR-10.
- Tested in part only: FR-01 (error path only), FR-04 (listing only), FR-10 (the conflict dialog is not tested), NFR-06 (healthy case only), FR-08 (catalog only).

### Documented features missing from the code
- User blocking, deletion and role changes (FR-05). Immediate revocation of roles is also missing. The code revalidates the sign-in every 30 minutes ([CLAUDE.md](../../CLAUDE.md) §10; see [risk R-02](../architecture/11-risks-and-technical-debt.md)).
- Profile autosave, profile values and projects (FR-11, FR-12).
- Positions, access rules, CVs, publish and likes (FR-13 to FR-15).
- Search results and the search page (FR-16). The page is a placeholder.
- Discussions (FR-17).
- Home page statistics and tag cloud (FR-18).
- Not yet in the RTM as rows: Cloudinary image uploads, the Markdown editor and renderer, the demo seed, PDF and QR output, CSV or Excel export, and email confirmation ([CLAUDE.md](../../CLAUDE.md) §1, §13 P3, P7, P8). Each one needs a row when its phase starts.

### Other open points
- The bootstrap administrator check is not atomic ([risk R-01](../architecture/11-risks-and-technical-debt.md)). It has no row of its own. FR-03 is marked Implemented on the basis of the code and the onboarding test.
- The OAuth round trip is not tested from start to finish ([risk R-06](../architecture/11-risks-and-technical-debt.md)).
