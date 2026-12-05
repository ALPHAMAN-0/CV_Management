# C4 model: the CV Platform at four zoom levels

The C4 model (by Simon Brown, [c4model.com](https://c4model.com)) shows the architecture as a set of maps at different zoom levels. Each level answers a different question, and each page below is one level.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The CV Platform as one box, its users and the external sign-in providers | Everyone |
| 2 | [Container](02-container.md) | The web app and the database, and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the web app | Developers |
| 4 | [Code](04-code.md) | The core domain classes of the attribute library | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run: Render, the database and the CI build | Developers, operators |

A "container" in C4 is a separately running or storing part of the system (a web app, a database). It is not the same as a Docker container, although the web app runs as one.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element has its name, its type in brackets, its technology (containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase plus the protocol or technology.
3. Every diagram has a heading that names its level and scope.
4. Every diagram has at most about 15 to 20 elements. Larger areas are split.
5. Names are the same on every level, in [arc42](../02-arc42/README.md) and in the [ADRs](../04-adr/README.md). The names are: CV Platform, Web App, PostgreSQL Database, Candidate, Recruiter, Administrator, Google Sign-in, GitHub Sign-in.
6. Only what exists in the code or its configuration is drawn. Platform behaviour that the code calls directly is marked `(inferred)` where the repo does not state it.

## Where the diagrams come from

The diagrams are drawn from [`src/CvPlatform.Web/Program.cs`](../../src/CvPlatform.Web/Program.cs), the component folders under `src/CvPlatform.Web/`, the Domain project under `src/CvPlatform.Domain/`, [`render.yaml`](../../render.yaml), the [`Dockerfile`](../../Dockerfile), [`docker-compose.yml`](../../docker-compose.yml) and [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml).
