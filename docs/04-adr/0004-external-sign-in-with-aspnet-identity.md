---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# External sign-in only, with ASP.NET Core Identity

## Context and Problem Statement

The core scope is external sign-in only, with Google and GitHub as providers ([CLAUDE.md](../../CLAUDE.md) §1, §10, §12). Accounts are linked to each other by email, and the bootstrap administrator is granted by email. An unverified address would let someone take over another person's account ([DEFENSE.md](../DEFENSE.md), P1). How should users sign in?

## Decision Drivers

* Only verified email addresses may link or create accounts.
* No passwords should be stored by the app.
* Identity's stores already provide users, roles and external logins.

## Considered Options

* ASP.NET Core Identity with cookies; Google and GitHub only; verified emails only
* Email and password with confirmation
* A fixed seeded administrator account
* The stock GitHub handler

## Decision Outcome

Chosen option: "ASP.NET Core Identity with cookies, Google and GitHub only", because the app then stores no passwords and accepts only verified emails. A provider is registered only when its configuration section exists.

### Consequences

* Good, because the app stores no passwords.
* Good, because only verified emails can link or create accounts.
* Bad, because sign-in depends on two third parties. An outage at either provider blocks its sign-in.
* Bad, because the GitHub handler overrides a method of a third-party package. A package upgrade can break it.

### Confirmation

`src/CvPlatform.Web/Program.cs` checks Google's `email_verified` claim and registers the GitHub provider with `VerifiedEmailGitHubHandler`. The tests `UserOnboardingTests` cover onboarding. The verified-email path has no automated test (see the RTM gaps and [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

## Pros and Cons of the Options

### Email and password with confirmation

* Good, because no third party is needed.
* Bad, because it brings password storage, reset and confirmation flows. It is outside the core scope; [CLAUDE.md](../../CLAUDE.md) §13 puts it in the optional phase P8.

### A fixed seeded administrator account

* Good, because an administrator exists from the first start.
* Bad, because a password or email in code or config grants power for good. [DEFENSE.md](../DEFENSE.md) rejects it. The bootstrap rule grants Administrator only while no administrator exists.

### The stock GitHub handler

* Good, because it needs no custom code.
* Bad, because it takes the primary GitHub email without checking that it is verified. [DEFENSE.md](../DEFENSE.md) (P1 incident) explains why the project uses its own handler.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/CvPlatform.Web/Infrastructure/VerifiedEmailGitHubHandler.cs` (added 2026-09-23), `src/CvPlatform.Web/Features/Account/UserOnboarding.cs`, `src/CvPlatform.Web/Program.cs`, and the Initial migration (creates the Identity tables, 2026-09-23). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: the bootstrap check is "no administrator exists", then add the role. Two first sign-ins at the same moment could both pass the check (inferred from the code; see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).
