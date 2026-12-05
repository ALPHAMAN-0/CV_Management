# 5. Building block view

The building blocks are the projects of the solution and, inside the web project, its folders. The C4 diagrams with the same names are in [the C4 model](../03-c4-model/README.md).

## Level 1: the solution

The solution has two source projects and two test projects. The web project refers to the Domain project. The web tests exercise the web project against PostgreSQL; the Domain tests exercise the Domain project alone. The [C4 container view](../03-c4-model/02-container.md) shows the same system at the container level.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Web App (`CvPlatform.Web`) | Pages, services, data access, sign-in, the deployment entry point | `src/CvPlatform.Web/` |
| Domain Rules (`CvPlatform.Domain`) | Attribute definitions and types, the type catalog, validation, save results, three-way merge, the profile version row. No package references. | `src/CvPlatform.Domain/` |
| Web tests (`CvPlatform.Web.Tests`) | Integration tests against a real PostgreSQL 17 container | `tests/CvPlatform.Web.Tests/` |
| Domain tests (`CvPlatform.Domain.Tests`) | Unit tests for the Domain project | `tests/CvPlatform.Domain.Tests/` |

## Level 2: inside the web project

The components of the web project are described in [C4 Level 3: Component](../03-c4-model/03-component.md). The table below lists the same blocks with their source paths.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Root components | Root HTML document, render mode, route table, role check for routes | `src/CvPlatform.Web/Components/App.razor`, `src/CvPlatform.Web/Components/Routes.razor` |
| Layouts and navigation | Main layout with drawer, static account layout, app bar with search, language and theme forms, role-aware menu | `src/CvPlatform.Web/Components/Layout/MainLayout.razor`, `src/CvPlatform.Web/Components/Layout/AccountLayout.razor`, `src/CvPlatform.Web/Components/Layout/AppBar.razor`, `src/CvPlatform.Web/Components/Layout/NavMenu.razor` |
| Home and error pages | Welcome text, not found page, error page | `src/CvPlatform.Web/Components/Pages/Home.razor`, `src/CvPlatform.Web/Components/Pages/Error.razor`, `src/CvPlatform.Web/Components/Pages/NotFound.razor` |
| Sign-in pages and endpoints | Lists providers, finishes the provider callback, links and creates accounts, starts sign-in and sign-out | `src/CvPlatform.Web/Components/Account/Pages/Login.razor`, `src/CvPlatform.Web/Components/Account/Pages/ExternalLogin.razor`, `src/CvPlatform.Web/Components/Account/IdentityComponentsEndpointRouteBuilderExtensions.cs` |
| Auth state provider | Revalidates the sign-in every 30 minutes | `src/CvPlatform.Web/Components/Account/IdentityRevalidatingAuthenticationStateProvider.cs` |
| Account feature | Sign-in onboarding (role, profile), role names, policies, access denied and lockout pages | `src/CvPlatform.Web/Features/Account/UserOnboarding.cs`, `src/CvPlatform.Web/Features/Account/AppRoles.cs`, `src/CvPlatform.Web/Features/Account/AppPolicies.cs`, `src/CvPlatform.Web/Features/Account/AccessDenied.razor`, `src/CvPlatform.Web/Features/Account/Lockout.razor` |
| Admin feature | Paged, sorted and searchable user list (view only) | `src/CvPlatform.Web/Features/Admin/UserAdminService.cs`, `src/CvPlatform.Web/Features/Admin/Users.razor` |
| Attributes feature | Attribute library: list, create, edit, delete, conflict-aware save | `src/CvPlatform.Web/Features/Attributes/AttributeService.cs`, `src/CvPlatform.Web/Features/Attributes/AttributeEditor.razor`, `src/CvPlatform.Web/Features/Attributes/Attributes.razor`, `src/CvPlatform.Web/Features/Attributes/AttributeConflictResolution.cs`, `src/CvPlatform.Web/Features/Attributes/AttributeModels.cs` |
| Search feature | Placeholder page. No search yet. | `src/CvPlatform.Web/Features/Search/Search.razor` |
| Shared components | Dialog for choosing between the user's edit and the server version | `src/CvPlatform.Web/Shared/ConflictDialog.razor` |
| Infrastructure | Language and theme cookies and endpoints, connection string conversion, verified-email GitHub handler, localizer for MudBlazor texts | `src/CvPlatform.Web/Infrastructure/Preferences.cs`, `src/CvPlatform.Web/Infrastructure/PostgresConnectionString.cs`, `src/CvPlatform.Web/Infrastructure/VerifiedEmailGitHubHandler.cs`, `src/CvPlatform.Web/Infrastructure/SharedMudLocalizer.cs` |
| Data | DbContext, entity configurations, migrations, system attribute seed, the Identity user class | `src/CvPlatform.Web/Data/AppDbContext.cs`, `src/CvPlatform.Web/Data/ApplicationUser.cs`, `src/CvPlatform.Web/Data/Configurations/`, `src/CvPlatform.Web/Data/Migrations/`, `src/CvPlatform.Web/Data/Seed/SystemAttributes.cs` |
| Startup and wiring | Services, authentication, health check, forwarded headers, migrations at startup | `src/CvPlatform.Web/Program.cs` |
| Domain rules | Attribute definition, options, types and their catalog, validation, save results, three-way merge, profile version row | `src/CvPlatform.Domain/AttributeDefinition.cs`, `src/CvPlatform.Domain/AttributeTypeCatalog.cs`, `src/CvPlatform.Domain/AttributeValidation.cs`, `src/CvPlatform.Domain/SaveResult.cs`, `src/CvPlatform.Domain/ThreeWayMerge.cs`, `src/CvPlatform.Domain/Profile.cs` |

Planned blocks, not in the code yet: profile values and projects, positions with access rules, CVs and likes, discussions with a publish and subscribe bus, and the Cloudinary upload signing ([CLAUDE.md](../../CLAUDE.md) §2, §13).

**Evidence:** the folder listing of `src/CvPlatform.Web/` and `src/CvPlatform.Domain/`, `CvPlatform.slnx`
