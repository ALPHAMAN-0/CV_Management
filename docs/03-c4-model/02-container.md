# C4 Level 2: Container, inside the CV Platform

This diagram zooms into the CV Platform box. It shows the two containers that run or store data, and how the people and the external providers reach them. It is for technical readers.

```mermaid
flowchart TB
    candidate(["<b>Candidate</b><br/>[Person]"])
    recruiter(["<b>Recruiter</b><br/>[Person]"])
    administrator(["<b>Administrator</b><br/>[Person]"])
    google["<b>Google Sign-in</b><br/>[External System]"]
    github["<b>GitHub Sign-in</b><br/>[External System]"]
    subgraph boundary ["CV Platform [Software System]"]
        web["<b>Web App</b><br/>[Container: ASP.NET Core 10, Blazor Web App]<br/>Renders pages, runs the services and handles sign-in"]
        db[("<b>PostgreSQL Database</b><br/>[Container: PostgreSQL 17]<br/>Users, roles, profiles, attribute library, data protection keys")]
    end

    candidate -->|"Uses the site<br/>[HTTPS and WebSocket]"| web
    recruiter -->|"Uses the attribute library<br/>[HTTPS and WebSocket]"| web
    administrator -->|"Manages the library and users<br/>[HTTPS and WebSocket]"| web
    web -->|"Reads and writes data using<br/>[SQL via Npgsql]"| db
    web -->|"Redirects sign-in and receives the callback<br/>[OAuth 2.0 over HTTPS]"| google
    web -->|"Redirects sign-in and receives the callback<br/>[OAuth 2.0 over HTTPS]"| github

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class candidate,recruiter,administrator c4person
    class web,db c4container
    class google,github c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Web App | Container | ASP.NET Core 10, Blazor Web App (Interactive Server, prerendering off), MudBlazor | Serves every page, runs the services, enforces roles and signs users in |
| PostgreSQL Database | Container (data store) | PostgreSQL 17, EF Core 10 with Npgsql | Stores identity tables, profiles, the attribute library and the data protection keys |
| Candidate, Recruiter, Administrator | Person | Browser | See [Level 1](01-system-context.md) |
| Google Sign-in, GitHub Sign-in | External system | OAuth 2.0 | See [Level 1](01-system-context.md) |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Candidate, Recruiter, Administrator | Web App | Use the site | HTTPS and WebSocket (Blazor circuit) |
| Web App | PostgreSQL Database | Reads and writes data, one short-lived context per operation | SQL via Npgsql |
| Web App | Google Sign-in | Redirects sign-in and receives the callback at `/signin-google` | OAuth 2.0 over HTTPS |
| Web App | GitHub Sign-in | Redirects sign-in and receives the callback at `/signin-github` | OAuth 2.0 over HTTPS |

The connection string comes from `ConnectionStrings__DefaultConnection`. The web app does not talk to any other container. The deployment of these containers is in [Level +, Deployment](05-deployment.md).

**Evidence:** `src/CvPlatform.Web/Program.cs`, `src/CvPlatform.Web/Data/AppDbContext.cs`, `docker-compose.yml`, `render.yaml`
