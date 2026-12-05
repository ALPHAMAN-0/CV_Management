# 3. Context and scope

## Business context
| Actor | Input to the system | Output from the system |
|-------|---------------------|------------------------|
| Candidate | Profile values, projects, CV choices (profile values are planned) | A CV for each position |
| Recruiter | Positions, likes and discussion posts (planned) | Browsing of positions and published CVs |
| Administrator | Attribute library, user changes | Managed library and user list |
| Google and GitHub | Sign-in and verified email address | Identity used to create or link an account |

## Technical context

```mermaid
flowchart LR
    Candidate["Candidate browser"] -->|"HTTPS and WebSocket"| Web["CV Platform web app"]
    Recruiter["Recruiter browser"] -->|"HTTPS and WebSocket"| Web
    Admin["Administrator browser"] -->|"HTTPS and WebSocket"| Web
    Web -->|"Npgsql SQL"| DB["PostgreSQL 17"]
    Web -->|"OAuth sign-in"| Google["Google sign-in"]
    Web -->|"OAuth sign-in"| GitHub["GitHub sign-in"]
    CI["GitHub Actions"] -->|"deploy hook POST"| Render["Render web service"]
    Render -->|"runs container"| Web
```

## External interfaces
| Interface | Direction | Used for | Status |
|-----------|-----------|----------|--------|
| Google sign-in | Outbound redirect and callback at /signin-google | Sign-in | Built (`src/CvPlatform.Web/Program.cs`) |
| GitHub sign-in | Outbound redirect and callback at /signin-github | Sign-in and verified-email lookup | Built (`src/CvPlatform.Web/Infrastructure/VerifiedEmailGitHubHandler.cs`) |
| PostgreSQL | Connection string in `ConnectionStrings__DefaultConnection` | All data | Built |
| Render deploy hook | CI calls the hook URL from the `RENDER_DEPLOY_HOOK_URL` secret | Deploys | Built ([ci.yml](../../.github/workflows/ci.yml)) |
| Cloudinary | Browser uploads signed by the server | Profile images | Planned, not in the code ([CLAUDE.md](../../CLAUDE.md) §1) |
| SMTP provider | Email | Email confirmation and similar | Planned, optional phase P8 ([CLAUDE.md](../../CLAUDE.md) §13) |

## Scope
- **In scope now:** sign-in, roles, user list, attribute library, language and theme, health check, deployment.
- **Planned:** the profile, positions, CVs, search, discussions, home page, user management, autosave, PDF and CSV export. Details are in [CLAUDE.md](../../CLAUDE.md) §4 to §13.
- **Out of scope:** nothing is stated as out of scope in the repo beyond the optional phase P8 ([CLAUDE.md](../../CLAUDE.md) §13).
