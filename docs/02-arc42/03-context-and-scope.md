# 3. Context and scope

The platform sits between three kinds of user and two sign-in providers. It is hosted on Render, and CI starts its deploys.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Candidate | Profile values, projects and CV choices (profile values are planned) | A CV for each position (planned) |
| Recruiter | Attribute library changes now; positions, likes and discussion posts (planned) | The attribute library now; browsing of positions and published CVs (planned) |
| Administrator | Attribute library changes and user changes (block, role and delete are planned) | The managed attribute library and the user list |
| Google and GitHub | Sign-in result and the verified email address | An identity used to create or link an account |

## Technical context

The C4 context diagram is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md). The container diagram is in [C4 Level 2: Container](../03-c4-model/02-container.md).

## External interfaces

| Interface | Direction | Used for | Technical detail | Status |
|-----------|-----------|----------|------------------|--------|
| Google sign-in | Outbound redirect, callback to `/signin-google` | Sign-in | OAuth 2.0. Client ID and secret from `Authentication__Google__ClientId` and `Authentication__Google__ClientSecret`. | Built (`src/CvPlatform.Web/Program.cs`) |
| GitHub sign-in | Outbound redirect, callback to `/signin-github` | Sign-in and verified-email lookup | OAuth 2.0 with the `user:email` scope. Client ID and secret from `Authentication__GitHub__ClientId` and `Authentication__GitHub__ClientSecret`. | Built (`src/CvPlatform.Web/Infrastructure/VerifiedEmailGitHubHandler.cs`) |
| PostgreSQL | Connection | All data | Connection string in `ConnectionStrings__DefaultConnection`. | Built |
| Render deploy hook | CI calls the hook URL | Deploys | HTTPS POST. URL from the `RENDER_DEPLOY_HOOK_URL` secret. | Built ([ci.yml](../../.github/workflows/ci.yml)) |
| Cloudinary | Browser uploads signed by the server | Profile images | Planned, not in the code ([CLAUDE.md](../../CLAUDE.md) §1). | Planned |
| SMTP provider | Email | Email confirmation and similar | Planned, optional phase P8 ([CLAUDE.md](../../CLAUDE.md) §13). | Planned |

## Scope

- **In scope now:** sign-in, roles, the user list, the attribute library, language and theme, the health check, and deployment.
- **Planned:** the profile, positions, CVs, search, discussions, the home page, user management, autosave, and optional PDF, QR and CSV or Excel output. Details are in [CLAUDE.md](../../CLAUDE.md) §4 to §13, and each planned feature has a row in the [RTM](../05-rtm/README.md).
- **Out of scope:** nothing is stated as out of scope in the repo, except the optional phase P8 ([CLAUDE.md](../../CLAUDE.md) §13). Email and password sign-in is outside the core scope ([ADR-0004](../04-adr/0004-external-sign-in-with-aspnet-identity.md)).

**Evidence:** `src/CvPlatform.Web/Program.cs`, `src/CvPlatform.Web/Infrastructure/VerifiedEmailGitHubHandler.cs`, `.github/workflows/ci.yml`, `CLAUDE.md` §1, §13
