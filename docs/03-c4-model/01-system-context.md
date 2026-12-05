# C4 Level 1: System Context, CV Platform

This diagram shows the CV Platform as one box, the three roles that use it and the two external sign-in providers it relies on. It is for everyone, including people who have never seen the code.

```mermaid
flowchart TB
    candidate(["<b>Candidate</b><br/>[Person]<br/>Builds one profile and gets a CV for each position"])
    recruiter(["<b>Recruiter</b><br/>[Person]<br/>Maintains the attribute library; browses positions and CVs (planned)"])
    administrator(["<b>Administrator</b><br/>[Person]<br/>Manages the attribute library and users"])
    platform["<b>CV Platform</b><br/>[Software System]<br/>Profiles, attribute library, sign-in and roles"]
    google["<b>Google Sign-in</b><br/>[External System]<br/>Verifies the user's Google account and email"]
    github["<b>GitHub Sign-in</b><br/>[External System]<br/>Verifies the user's GitHub account and verified email"]

    candidate -->|"Signs in and uses the site<br/>[HTTPS]"| platform
    recruiter -->|"Uses the attribute library<br/>[HTTPS]"| platform
    administrator -->|"Manages the attribute library and users<br/>[HTTPS]"| platform
    platform -->|"Redirects sign-in and receives the callback<br/>[OAuth 2.0 over HTTPS]"| google
    platform -->|"Redirects sign-in and receives the callback<br/>[OAuth 2.0 over HTTPS]"| github

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class candidate,recruiter,administrator c4person
    class platform c4system
    class google,github c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Candidate | Person | Browser | Builds a profile and generates CVs. Default role on first sign-in. |
| Recruiter | Person | Browser | Maintains the attribute library. Positions and CVs are planned. |
| Administrator | Person | Browser | Maintains the attribute library and the user list. |
| CV Platform | Software system | ASP.NET Core 10, Blazor Web App | The system described in these docs. |
| Google Sign-in | External system | Google OAuth 2.0 | Signs users in. Only a verified email is accepted. |
| GitHub Sign-in | External system | GitHub OAuth 2.0 | Signs users in. Only a primary, verified email is accepted. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Candidate | CV Platform | Signs in and uses the site | HTTPS and WebSocket |
| Recruiter | CV Platform | Uses the attribute library | HTTPS and WebSocket |
| Administrator | CV Platform | Manages the attribute library and users | HTTPS and WebSocket |
| CV Platform | Google Sign-in | Redirects sign-in and receives the callback | OAuth 2.0 over HTTPS |
| CV Platform | GitHub Sign-in | Redirects sign-in and receives the callback | OAuth 2.0 over HTTPS |

Planned, not drawn: Cloudinary image upload (planned, phase P3) and an SMTP provider (optional, phase P8), as listed in [CLAUDE.md](../../CLAUDE.md) §1 and §13.

**Evidence:** `src/CvPlatform.Web/Program.cs` (provider registration), `src/CvPlatform.Web/Features/Account/AppRoles.cs`, `src/CvPlatform.Web/Infrastructure/VerifiedEmailGitHubHandler.cs`
