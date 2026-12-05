# ADR-0005: Attribute types described once in a Domain catalog

**Date**: 2026-09-24
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-09-24 above is the date of the earliest evidence (the AddAttributeLibrary migration).

## Context
An attribute has one of eight types: String, Text, Number, Date, Period, Boolean, Dropdown and Image. Each type has its own storage slot, its own validation, its own options and, later, its own operators and editors ([CLAUDE.md](../../CLAUDE.md) §4, §5). If each screen or service switched on the type, a new type would touch many files. The Domain project must also stay free of framework code ([CLAUDE.md](../../CLAUDE.md) §2).

## Decision
We describe each attribute type once, in `AttributeTypeCatalog` in `CvPlatform.Domain`. Validation and the services ask the catalog whether a type has options. Types are stored by name, not by number.

## Alternatives Considered
### Alternative 1: A switch on the type in each screen and service
- **Pros**: explicit, with no indirection.
- **Cons**: a new type changes many files.
- **Why not**: [CLAUDE.md](../../CLAUDE.md) §4 bans this.

### Alternative 2: One text column for every value
- **Pros**: the simplest schema.
- **Cons**: no numeric or date comparisons in SQL.
- **Why not**: [CLAUDE.md](../../CLAUDE.md) §4 requires typed slots such as `numeric(18,4)` and dates (inferred from the rule set).

### Alternative 3: Per-attribute configuration stored as JSON
- **Pros**: flexible.
- **Cons**: the database cannot check the shape of each value.
- **Why not**: [CLAUDE.md](../../CLAUDE.md) §4 keeps JSON only for optional constraints and plans no JSON for values (inferred).

## Consequences
### Positive
- A type's rules live in one file. `AttributeTypeCatalogTests` checks that each type has exactly one entry.
- Validation messages match the field names that the UI shows.

### Negative
- Readers must follow one level of indirection to see a type's behaviour.
- The catalog and the enum must be changed together.

### Risks
- The value slots are not built yet, so the typed-slot design has not run against real data.
