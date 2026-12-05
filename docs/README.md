# Documentation

**Last updated:** 2026-12-05

These docs live in the repo, next to the code they describe. Each folder holds one kind of document.

## What is here

| Folder or file | Holds |
|----------------|-------|
| [architecture/README.md](architecture/README.md) | Architecture documentation (arc42), in 12 sections |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs) and the ADR template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): each requirement, its design, code, tests and status |
| [REQUIREMENTS.md](REQUIREMENTS.md) | The assignment text, unedited |
| [DEFENSE.md](DEFENSE.md) | Decisions per phase, with trade-offs, reviewer questions and change recipes |
| [PROMPTS.md](PROMPTS.md) | Log of the prompts given to the AI assistant while the project was built |

The project overview is in [../README.md](../README.md). The build rules and phase plan are in [../CLAUDE.md](../CLAUDE.md).

## Docs as code

- Docs live in this repo, next to the code.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change that changes behaviour, structure or deployment updates the docs in the same pull request.
- A new architectural decision gets a new ADR. An accepted ADR is never rewritten. A new ADR supersedes it, and the old one is marked as superseded.
- Every new requirement gets a row in the RTM.
- Docs link to each other with relative links.
- Secrets never go into docs. Name environment variables, but never copy their values.
