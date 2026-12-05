# 7. Deployment view

The app is built into one Docker image by CI, and Render runs that image with a managed PostgreSQL database. The C4 deployment diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build and run

```mermaid
flowchart LR
    Push["Push to main or a pull request"] --> CI["GitHub Actions ci.yml"]
    CI --> BT["build-test job: dotnet build and dotnet test"]
    CI --> DK["docker job: builds the image and checks blazor.web.js"]
    BT --> Gate{"Both jobs pass on main"}
    DK --> Gate
    Gate -->|"deploy job"| Hook["POST to the Render deploy hook"]
    Hook --> Render["Render Docker web service"]
    Render --> PG[("Render PostgreSQL 17")]
    Render --> Health["GET /health for the health check"]
```

- **Image:** the [Dockerfile](../../Dockerfile) builds with the .NET 10 SDK and runs on the .NET 10 ASP.NET runtime. It listens on port 8080, runs as the non-root `$APP_UID`, and starts `CvPlatform.Web.dll`.
- **CI:** [ci.yml](../../.github/workflows/ci.yml) has three jobs. `build-test` restores, builds and runs the tests. `docker` builds the image and checks that `wwwroot/_framework/blazor.web.js` is in it, because the page is blank without that file. `deploy` runs only on `main`, after both jobs pass. It calls the deploy hook from the `RENDER_DEPLOY_HOOK_URL` secret. If the secret is not set, it prints a notice and does nothing else.
- **Render:** [render.yaml](../../render.yaml) defines a Docker web service on the free plan, with `/health` as the health check path and `autoDeploy` off. It also defines a PostgreSQL 17 database and gives the web service its connection string from that database.
- **Local, with Docker Compose:** [docker-compose.yml](../../docker-compose.yml) starts a PostgreSQL 17 service named `db`. The `web` service runs the image under the `app` profile and maps port 8080.

## Commands for local work

These commands come from the [README](../../README.md). The documentation does not run them.

```bash
docker compose up -d db                      # PostgreSQL 17 for local runs
dotnet tool restore                          # restores dotnet-ef
dotnet watch --project src/CvPlatform.Web    # migrations run on startup
docker compose --profile app up -d --build   # production image on http://localhost:8080
dotnet test                                  # integration tests need Docker
```

## Environment variables

Only names are listed. Values are never stored in the repo.

| Environment variable | Set in | Purpose | Required |
|----------------------|--------|---------|----------|
| `ConnectionStrings__DefaultConnection` | Render (from the database), Compose, local settings | Database connection. Accepts a `postgres://` URI or the key-value form. | Yes |
| `Authentication__Google__ClientId`, `Authentication__Google__ClientSecret` | Render, or user secrets locally | Google sign-in. Google is registered only when the section exists. | Yes, for Google sign-in |
| `Authentication__GitHub__ClientId`, `Authentication__GitHub__ClientSecret` | Render, or user secrets locally | GitHub sign-in. GitHub is registered only when the section exists. | Yes, for GitHub sign-in |
| `Admin__BootstrapEmails__0` (and further indexes) | Render, or user secrets locally | Email that becomes Administrator while no administrator exists. | No, but needed to get the first administrator |
| `ASPNETCORE_HTTP_PORTS` | [Dockerfile](../../Dockerfile) | HTTP port inside the container (8080). | Set by the image |
| `PORT` | [render.yaml](../../render.yaml) | Set to 8080. No code in the repo reads it (inferred). See [R-08](11-risks-and-technical-debt.md). | No |
| `ASPNETCORE_ENVIRONMENT` | Not set in the repo | ASP.NET defaults to Production when it is not set (inferred). | No |
| `RENDER_DEPLOY_HOOK_URL` | GitHub Actions secret | URL that starts a Render deploy. | Yes, for deploys |

## Production notes

- Behind Render's proxy, forwarded headers are read, so the app sees `https` and builds the correct OAuth callback URLs ([ADR-0006](../04-adr/0006-render-docker-hosting-with-ci-deploy-hook.md), [CLAUDE.md](../../CLAUDE.md) §10).
- The free web service sleeps when idle. [DEFENSE.md](../DEFENSE.md) gives a cold start of about one minute.
- The health check at `/health` checks the database connection. A failing check lets the host restart the container ([DEFENSE.md](../DEFENSE.md)).

**Evidence:** `Dockerfile`, `render.yaml`, `docker-compose.yml`, `.github/workflows/ci.yml`, `src/CvPlatform.Web/Program.cs`, `README.md`
