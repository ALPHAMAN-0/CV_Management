---
status: accepted
date: 2026-09-25
decision-makers: project maintainers
---

# Attribute types described once in a Domain catalog

## Context and Problem Statement

An attribute has one of eight types: String, Text, Number, Date, Period, Boolean, Dropdown and Image. Each type has its own storage slot, its own validation, its own options and, later, its own operators and editors ([CLAUDE.md](../../CLAUDE.md) §4, §5). If every screen and service switched on the type, a new type would touch many files. How should the per-type behaviour be organised?

## Decision Drivers

* A new type should change as few files as possible.
* The Domain project must stay free of framework code ([CLAUDE.md](../../CLAUDE.md) §2).

## Considered Options

* One catalog in the Domain project that describes each type once
* A switch on the type in each screen and service
* One text column for every value
* Per-attribute configuration stored as JSON

## Decision Outcome

Chosen option: "One catalog in the Domain project", because a type's rules live in one file, validation and the services ask the catalog instead of switching on the type, and the Domain stays free of framework code. Types are stored by name, not by number.

### Consequences

* Good, because a type's rules live in one file. `AttributeTypeCatalogTests` checks that each type has exactly one entry.
* Good, because validation messages match the field names that the UI shows.
* Bad, because readers must follow one level of indirection to see a type's behaviour.
* Bad, because the catalog and the enum must be changed together.

### Confirmation

`src/CvPlatform.Domain/AttributeTypeCatalog.cs` holds one entry per `AttributeType` member. Tests: `tests/CvPlatform.Domain.Tests/AttributeTypeCatalogTests.cs` (`Every_attribute_type_has_exactly_one_entry`, `Only_dropdown_has_options`). The type column is stored by name (`src/CvPlatform.Web/Data/Configurations/AttributeDefinitionConfiguration.cs`).

## Pros and Cons of the Options

### A switch on the type in each screen and service

* Good, because it is explicit, with no indirection.
* Bad, because a new type changes many files. [CLAUDE.md](../../CLAUDE.md) §4 bans this.

### One text column for every value

* Good, because the schema is the simplest.
* Bad, because SQL cannot compare numbers or dates. [CLAUDE.md](../../CLAUDE.md) §4 requires typed slots such as `numeric(18,4)` and dates (inferred from the rule set).

### Per-attribute configuration stored as JSON

* Good, because it is flexible.
* Bad, because the database cannot check the shape of each value. [CLAUDE.md](../../CLAUDE.md) §4 keeps JSON only for optional constraints and plans no JSON for values (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `src/CvPlatform.Domain/AttributeTypeCatalog.cs` and `src/CvPlatform.Domain/ThreeWayMerge.cs` (both first added 2026-09-25), `src/CvPlatform.Web/Data/Migrations/20260924214131_AddAttributeLibrary.cs` (first added 2026-09-25). The date is corrected from 2026-09-24, the timestamp in the migration file name, to the git date of the commit that added the code. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: the typed value slots are not built yet, so the typed-slot design has not run against real data.
