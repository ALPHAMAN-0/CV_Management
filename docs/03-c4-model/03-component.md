# C4 Level 3: Component, inside the Web App

This diagram zooms into the Web App container. It shows the main parts of the web project and of the Domain library it uses. It is for developers. The Web App is the only container with meaningful internal structure, so this is the only section.

## Web App

```mermaid
flowchart TB
    candidate(["<b>Candidate, Recruiter, Administrator</b><br/>[Person]"])
    db[("<b>PostgreSQL Database</b><br/>[Container: PostgreSQL 17]")]
    google["<b>Google Sign-in</b><br/>[External System]"]
    github["<b>GitHub Sign-in</b><br/>[External System]"]
    subgraph webBoundary ["Web App [Container: ASP.NET Core 10]"]
        startup["<b>Startup</b><br/>[Component: Program.cs]<br/>Wires services, migrates the database, sets forwarded headers and the health check"]
        root["<b>Root and Layout Components</b><br/>[Component: Blazor]<br/>App, routes, main layout, app bar, role-aware nav drawer"]
        signin["<b>Sign-in Pages</b><br/>[Component: Blazor page]<br/>Lists providers, finishes the callback, links accounts, shows lockout"]
        identityEp["<b>Identity Endpoints</b><br/>[Component: minimal API]<br/>Starts external sign-in and sign-out"]
        onboard["<b>User Onboarding</b><br/>[Component: C#]<br/>Grants Candidate, the bootstrap Administrator and the profile row"]
        revalidate["<b>Revalidating Auth State</b><br/>[Component: C#]<br/>Checks the security stamp every 30 minutes"]
        ghHandler["<b>Verified-Email GitHub Handler</b><br/>[Component: OAuth handler]<br/>Accepts only the primary, verified GitHub email"]
        attrPages["<b>Attribute Pages</b><br/>[Component: Blazor pages]<br/>Library grid, editor and conflict dialog"]
        attrService["<b>Attribute Service</b><br/>[Component: C#]<br/>Lists, reads, creates and saves with a version check, deletes"]
        userPages["<b>User Admin Pages</b><br/>[Component: Blazor page]<br/>User grid, view only"]
        userService["<b>User Admin Service</b><br/>[Component: C#]<br/>Pages the user list in the database"]
        prefs["<b>Preferences Endpoints</b><br/>[Component: minimal API]<br/>Set the language and theme cookies, save them for signed-in users"]
        homeSearch["<b>Home and Search Pages</b><br/>[Component: Blazor pages]<br/>Welcome text; search is a placeholder"]
        dataCtx["<b>Data Access</b><br/>[Component: EF Core]<br/>AppDbContext, configurations, migrations, system attribute seed"]
        domain["<b>Domain Rules</b><br/>[Component: C# library CvPlatform.Domain]<br/>Attribute types and catalog, validation, save results, three-way merge"]
    end

    candidate -->|"Uses the site<br/>[HTTPS]"| root
    root -->|"Shows the sign-in page to anonymous users"| signin
    signin -->|"Posts the provider choice to<br/>[HTTPS]"| identityEp
    identityEp -->|"Challenges with the provider<br/>[OAuth 2.0]"| google
    identityEp -->|"Challenges with the provider<br/>[OAuth 2.0]"| github
    github -->|"Verified email lookup through<br/>[HTTPS]"| ghHandler
    signin -->|"Creates or links the user through"| onboard
    onboard -->|"Reads and writes users, roles and profiles through"| dataCtx
    revalidate -->|"Checks the user through"| dataCtx
    root -->|"Lists and edits the library through"| attrPages
    attrPages -->|"Calls"| attrService
    root -->|"Lists users through"| userPages
    userPages -->|"Calls"| userService
    root -->|"Sets language and theme through"| prefs
    prefs -->|"Saves preferences through"| dataCtx
    attrService -->|"Applies the rules of"| domain
    attrService -->|"Reads and writes through"| dataCtx
    userService -->|"Reads users through"| dataCtx
    startup -->|"Migrates and seeds through"| dataCtx
    dataCtx -->|"Reads and writes using<br/>[SQL via Npgsql]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class candidate c4person
    class db c4container
    class google,github c4external
    class startup,root,signin,identityEp,onboard,revalidate,ghHandler,attrPages,attrService,userPages,userService,prefs,homeSearch,dataCtx,domain c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Source path | Responsibility |
|---------|------|------------|-------------|----------------|
| Startup | Component | ASP.NET Core startup code | `src/CvPlatform.Web/Program.cs` | Wires services, sign-in providers (only when configured), migrations at startup, forwarded headers, health check at `/health` |
| Root and Layout Components | Component | Blazor | `src/CvPlatform.Web/Components/App.razor`, `src/CvPlatform.Web/Components/Routes.razor`, `src/CvPlatform.Web/Components/Layout/MainLayout.razor`, `src/CvPlatform.Web/Components/Layout/AppBar.razor`, `src/CvPlatform.Web/Components/Layout/NavMenu.razor` | Root HTML, render mode, route table, app bar with search, language and theme forms, role-aware nav |
| Sign-in Pages | Component | Blazor (static SSR) | `src/CvPlatform.Web/Components/Account/Pages/Login.razor`, `src/CvPlatform.Web/Components/Account/Pages/ExternalLogin.razor` | Lists providers; finishes the callback; links or creates accounts; sends blocked users to lockout |
| Identity Endpoints | Component | ASP.NET Core minimal API | `src/CvPlatform.Web/Components/Account/IdentityComponentsEndpointRouteBuilderExtensions.cs` | `PerformExternalLogin` and `Logout` endpoints |
| User Onboarding | Component | C# | `src/CvPlatform.Web/Features/Account/UserOnboarding.cs` | Runs on each external sign-in: Candidate role, bootstrap Administrator, profile row |
| Revalidating Auth State | Component | C# | `src/CvPlatform.Web/Components/Account/IdentityRevalidatingAuthenticationStateProvider.cs` | Revalidates the security stamp every 30 minutes for each connected circuit |
| Verified-Email GitHub Handler | Component | OAuth handler | `src/CvPlatform.Web/Infrastructure/VerifiedEmailGitHubHandler.cs` | Takes only the primary and verified GitHub email |
| Attribute Pages | Component | Blazor and MudBlazor | `src/CvPlatform.Web/Features/Attributes/Attributes.razor`, `src/CvPlatform.Web/Features/Attributes/AttributeEditor.razor` | Library grid with toolbar and selection; editor with Save and the conflict dialog |
| Attribute Service | Component | C# | `src/CvPlatform.Web/Features/Attributes/AttributeService.cs` | List, get, create, versioned save and delete. Checks the Recruiter or Administrator policy |
| User Admin Pages | Component | Blazor and MudBlazor | `src/CvPlatform.Web/Features/Admin/Users.razor` | User grid, view only (block, role and delete actions are phase P7) |
| User Admin Service | Component | C# | `src/CvPlatform.Web/Features/Admin/UserAdminService.cs` | Paged, sorted and searched user list with role flags; Administrator only |
| Preferences Endpoints | Component | ASP.NET Core minimal API | `src/CvPlatform.Web/Infrastructure/Preferences.cs` | Culture and theme POST endpoints; cookies and saved preferences |
| Home and Search Pages | Component | Blazor | `src/CvPlatform.Web/Components/Pages/Home.razor`, `src/CvPlatform.Web/Features/Search/Search.razor` | Welcome text; search page is a placeholder with no results |
| Data Access | Component | EF Core 10, Npgsql | `src/CvPlatform.Web/Data/AppDbContext.cs`, `src/CvPlatform.Web/Data/Configurations/`, `src/CvPlatform.Web/Data/Migrations/`, `src/CvPlatform.Web/Data/Seed/SystemAttributes.cs` | DbContext, Fluent configurations, three migrations, seeding of the four system attributes |
| Domain Rules | Component (library) | C# with no package references | `src/CvPlatform.Domain/AttributeTypeCatalog.cs`, `src/CvPlatform.Domain/AttributeValidation.cs`, `src/CvPlatform.Domain/SaveResult.cs`, `src/CvPlatform.Domain/ThreeWayMerge.cs`, `src/CvPlatform.Domain/Profile.cs` | Attribute types, validation, save results, three-way merge and the profile version row |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Candidate, Recruiter, Administrator | Root and Layout Components | Use the site | HTTPS and WebSocket |
| Sign-in Pages | Identity Endpoints | Post the chosen provider | HTTPS form post with antiforgery token |
| Identity Endpoints | Google Sign-in, GitHub Sign-in | Challenge with the provider | OAuth 2.0 |
| Verified-Email GitHub Handler | GitHub Sign-in | Looks up the verified email | HTTPS |
| Sign-in Pages | User Onboarding | Creates or links the user | C# call |
| User Onboarding, Revalidating Auth State, Preferences Endpoints, Attribute Service, User Admin Service, Startup | Data Access | Read and write | C# call |
| Attribute Pages | Attribute Service | Lists and saves | C# call |
| Attribute Service | Domain Rules | Applies validation and save results | C# call |
| User Admin Pages | User Admin Service | Lists users | C# call |
| Data Access | PostgreSQL Database | Reads and writes | SQL via Npgsql |

**Evidence:** `src/CvPlatform.Web/Program.cs`, the folders under `src/CvPlatform.Web/Components/`, `src/CvPlatform.Web/Features/`, `src/CvPlatform.Web/Infrastructure/`, `src/CvPlatform.Web/Data/` and `src/CvPlatform.Domain/`

## No component diagram for PostgreSQL Database

Not applicable: the database is a data store with no code of its own. Its tables are described in [Level 4](04-code.md).
