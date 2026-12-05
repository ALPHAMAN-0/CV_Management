---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Optimistic concurrency with version tokens and a field-level merge

## Context and Problem Statement

Several browser sessions can edit the same record: the same attribute in the library, and later the same profile or position. Without a check, the last save would overwrite the other one without a message. How should saves detect and handle an edit that was made on an older copy of the record?

## Decision Drivers

* No silent overwrites: a stale save must be reported to the user.
* Blazor Server keeps a circuit per browser, and a circuit can drop at any time, so a lock held while a form is open would be hard to release.
* Editors should only be asked to choose when they changed the same field as someone else.

## Considered Options

* Optimistic version check with a conflict result and a field-level merge
* Last write wins (no check)
* Pessimistic locks held while an editor is open (inferred)

## Decision Outcome

Chosen option: "Optimistic version check with a conflict result and a field-level merge", because a stale save is detected by the database in the same statement that writes, no lock outlives a dropped circuit, and the merge asks the user only about fields that both sides changed.

### Consequences

* Good, because a stale save never overwrites newer data. It returns `Conflict` with the server state.
* Good, because a field changed on only one side refreshes silently, and the dialog appears only for fields changed on both sides.
* Bad, because every change to a child row must also bump the root `Version`, since EF checks the token only on rows it updates. An options-only save bumps it too.
* Bad, because the conflict dialog is extra UI code. Its success path is not covered by an automated test (see the RTM gaps).

### Confirmation

* `tests/CvPlatform.Web.Tests/AttributeServiceTests.cs`: `Stale_save_returns_the_server_state_as_a_conflict`, `Options_only_save_increments_the_version` and `Concurrent_saves_of_the_same_version_let_exactly_one_win`.
* `tests/CvPlatform.Domain.Tests/ThreeWayMergeTests.cs`: the merge rules, including `Different_edits_on_both_sides_conflict_and_keep_mine_until_the_user_decides`.
* A review check: the save path must set `OriginalValue` of `Version` to the expected version, and the root row must be bumped on every child change.

## Pros and Cons of the Options

### Last write wins (no check)

* Good, because it is the simplest code.
* Bad, because two editors can lose each other's changes without a message.

### Pessimistic locks held while an editor is open (inferred)

* Good, because two editors cannot save at the same time.
* Bad, because a lock outlives a closed browser or a dropped circuit unless it is released on dispose. The repo does not say why it was not chosen (inferred).

## More Information

Backfilled on 2026-12-06 from the code and the project rules. Evidence: `src/CvPlatform.Domain/Profile.cs` (the version token, first added 2026-09-23), `src/CvPlatform.Domain/ThreeWayMerge.cs` (added 2026-09-25), `src/CvPlatform.Web/Features/Attributes/AttributeService.cs` (the versioned save, added 2026-09-25), and the rule in `CLAUDE.md` §6. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Status of the rule: implemented for attributes. The profile and position autosave that the rule also covers is planned (see [RTM](../05-rtm/README.md) FR-11 and [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

See also [ADR-0003](0003-postgresql-with-ef-core-dbcontext-factory.md) for the database access that the check runs in.
