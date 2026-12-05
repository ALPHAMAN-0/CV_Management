# C4 Deployment: where the containers run

This supplementary diagram shows the production hosting on Render and the CI build that produces the image. It is for developers and operators. It is drawn from [`render.yaml`](../../render.yaml), the [`Dockerfile`](../../Dockerfile) and [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml).

```mermaid
flowchart TB
    subgraph ci ["GitHub Actions runner [Deployment node: ubuntu-latest]"]
        build["<b>CI build job</b><br/>[Container: GitHub Actions job]<br/>Builds the image and runs the tests and the image check"]
        image["<b>Docker image cv-platform</b><br/>[Artifact: Docker image]<br/>Built from the Dockerfile"]
    end
    subgraph render ["Render web service [Deployment node: Docker, free plan]"]
        webI["<b>Web App</b><br/>[Container: ASP.NET Core 10]<br/>Listens on port 8080"]
    end
    subgraph renderDb ["Render PostgreSQL [Deployment node: managed PostgreSQL 17, free plan]"]
        dbI[("<b>PostgreSQL Database</b><br/>[Container: PostgreSQL 17]")]
    end

    build -->|"Produces<br/>[docker build]"| image
    build -->|"Calls the deploy hook from RENDER_DEPLOY_HOOK_URL after main passes<br/>[HTTPS POST]"| webI
    image -->|"Runs as the web service"| webI
    webI -->|"Connects with ConnectionStrings__DefaultConnection<br/>[TLS, Npgsql]"| dbI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class build,webI,dbI c4container
    class image c4artifact
    style ci fill:none,stroke:#444444
    style render fill:none,stroke:#444444
    style renderDb fill:none,stroke:#444444
```

Legend for this diagram: a dashed white box is a build artifact. Solid blue boxes are containers.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| CI build job | Container | GitHub Actions, `ubuntu-latest` | Restores, builds and tests the solution, builds the image and checks that `blazor.web.js` is in it. The deploy job runs only on `main` after both pass. |
| Docker image cv-platform | Artifact | Dockerfile, .NET 10 SDK and ASP.NET runtime | The app image. Listens on port 8080 and runs as a non-root user. |
| Web App | Container | ASP.NET Core 10 on Render | Runs the image. `autoDeploy` is off, so only the CI deploy hook starts a deploy. |
| PostgreSQL Database | Container | Render managed PostgreSQL 17 | The app database. Its connection string is given to the web service from the database. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| CI build job | Docker image cv-platform | Builds the image | Docker |
| CI build job | Web App | Starts a deploy through the hook in the `RENDER_DEPLOY_HOOK_URL` secret | HTTPS POST |
| Docker image | Web App | Runs as the web service | Container runtime on Render |
| Web App | PostgreSQL Database | Reads and writes data | TLS, Npgsql |

## Local run (not hosting)

[`docker-compose.yml`](../../docker-compose.yml) runs a PostgreSQL 17 container named `db` for local work. The `web` service runs the same image under the `app` profile on port 8080. Production hosting is Render, as above.

**Evidence:** `render.yaml`, `Dockerfile`, `docker-compose.yml`, `.github/workflows/ci.yml`
