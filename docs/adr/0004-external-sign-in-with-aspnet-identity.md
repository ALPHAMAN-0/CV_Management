# ADR-0004: External sign-in only, with ASP.NET Core Identity

**Date**: 2026-09-23
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-09-23 above is the date of the earliest evidence (the Initial migration, which creates the Identity tables).

## Context
The core scope is external sign-in only, with Google and GitHub as providers ([CLAUDE.md](../../CLAUDE.md) §1, §10, §12). Accounts are linked to each other by email, and the bootstrap administrator is granted by email. An unverified address would let someone take over another person's account ([DEFENSE.md](../DEFENSE.md), P1). Identity's stores already give users, roles and external logins.

## Decision
We use ASP.NET Core Identity with cookies. Users sign in through Google or GitHub only. We accept an email only when the provider marks it as verified. A provider is registered only when its configuration section exists.

## Alternatives Considered
### Alternative 1: Email and password with confirmation
- **Pros**: no third party needed.
- **Cons**: password storage, reset and confirmation flows.
- **Why not**: outside the core scope. The template's password pages were removed in P1, and [CLAUDE.md](../../CLAUDE.md) §13 puts it in the optional phase P8.

### Alternative 2: A fixed seeded administrator account
- **Pros**: an administrator exists from the first start.
- **Cons**: a password or email in code or config grants power for good.
- **Why not**: [DEFENSE.md](../DEFENSE.md) rejects it. The bootstrap rule instead grants Administrator only while no administrator exists.

### Alternative 3: The stock GitHub handler
- **Pros**: no custom code.
- **Cons**: it takes the primary GitHub email without checking that it is verified.
- **Why not**: the project uses its own handler, `VerifiedEmailGitHubHandler`, which adds the check ([DEFENSE.md](../DEFENSE.md), P1 incident).

## Consequences
### Positive
- The app stores no passwords.
- Only verified emails can link or create accounts.

### Negative
- Sign-in depends on two third parties. An outage at either provider blocks its sign-in.
- The GitHub handler overrides a method of a third-party package. A package upgrade can break it.

### Risks
- The bootstrap check is "no administrator exists", then add the role. Two first sign-ins at the same time could both pass the check (inferred from the code; see [risks](../architecture/11-risks-and-technical-debt.md)).
