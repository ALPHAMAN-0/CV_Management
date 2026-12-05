---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down as separate records, so the reasons behind the current design are hard to recover. Decisions were recorded as notes in [DEFENSE.md](../DEFENSE.md), added in each phase. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR, and the [ADR index](README.md) lists every record.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`, which was renumbered to this file name and converted to MADR. The date above is the earliest git evidence for the decision: notes on decisions were added to `docs/DEFENSE.md`, first added on 2026-09-23. The numbered ADR format itself was adopted on 2026-12-05.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/DEFENSE.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Decisions before this record were backfilled from the code, see the [ADR index](README.md). MADR: https://adr.github.io/madr/
