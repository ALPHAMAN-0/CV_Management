# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 above is the date this record was written. The decision itself is also visible in [DEFENSE.md](../DEFENSE.md), which has no date.

## Context
The project made its decisions in several phases. Each phase added notes to [DEFENSE.md](../DEFENSE.md): what was chosen, why, what was rejected and the trade-off. That file mixes decisions with reviewer questions and change recipes. A decision cannot be marked as replaced there. A reviewer also needs a stable place to find the reason for a choice, without reading the git history.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr/`, in the format from [adr.github.io](https://adr.github.io). An accepted ADR is never rewritten. A later ADR supersedes it.

## Alternatives Considered
### Alternative 1: Keep decisions only in DEFENSE.md
- **Pros**: one file, already updated in every phase, and it is the file the defense uses.
- **Cons**: no numbers, no status, and no clean way to supersede a decision.
- **Why not**: the file also holds reviewer Q&A and recipes, so one decision cannot be replaced on its own (inferred).

### Alternative 2: Use a wiki or an issue tracker
- **Pros**: easy to edit.
- **Cons**: outside the repo, so pull requests do not review the change.
- **Why not**: the project rules keep docs in the repo (inferred from [CLAUDE.md](../../CLAUDE.md) §0 and §15).

## Consequences
### Positive
- Each decision has a number and a status.
- A reader finds the reason for a choice in about two minutes.

### Negative
- Each new decision needs an extra file.
- [DEFENSE.md](../DEFENSE.md) and the ADRs can drift apart. Both must be updated in the same change.

### Risks
- Older decisions exist only in DEFENSE.md. The backfilled ADRs cover the main ones, not all of them.
