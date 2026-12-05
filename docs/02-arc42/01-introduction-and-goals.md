# 1. Introduction and goals

The CV Platform lets candidates build one structured profile and generate a CV for each position from it. Recruiters define positions with attribute templates and access rules. Administrators maintain the attribute library and the users. The project is also a graded capstone with a live defense. The assignment is in [REQUIREMENTS.md](../REQUIREMENTS.md), and the full list of requirements and their status is in the [RTM](../05-rtm/README.md).

## Requirements overview

The key features built so far:

- Sign-in with Google or GitHub, accepting only verified emails (FR-01, FR-02, FR-03, NFR-02).
- Three roles: Candidate, Recruiter and Administrator, with role checks in the services (FR-02, NFR-03).
- An attribute library with eight attribute types, options, categories and four system attributes (FR-06, FR-07, FR-08, FR-09).
- Conflict-aware saves of attributes, so a stale edit is reported and not overwritten (FR-10).
- An administrator view of the user list, paged and searchable (FR-04).
- English and Bengali, and light and dark themes, both saved for signed-in users (FR-19, FR-20).

The planned features (the profile, positions, CVs, search, discussions and the home page) are listed in the [RTM](../05-rtm/README.md) with the status Not implemented.

## Quality goals

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Security: only verified identities and allowed roles reach data, and the services check roles, not only the pages. | Accounts are linked and the bootstrap administrator is granted by email, so an unverified email is a takeover risk ([ADR-0004](../04-adr/0004-external-sign-in-with-aspnet-identity.md)). | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)), NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Reliability: edits do not overwrite each other silently. | Saves carry a version, and a stale save becomes a conflict ([ADR-0007](../04-adr/0007-optimistic-concurrency-with-version-tokens.md), [CLAUDE.md](../../CLAUDE.md) §6). | FR-10 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 3 | Reliability: the app is always deployable. | `main` deploys only after the build, the tests and the image check pass ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §0). | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Maintainability: the code stays small and explicit, and the Domain has no framework code. | The author must explain every line in a defense, and libraries do most of the work ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §0, §14). | NFR-08, NFR-10 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Candidate | Builds one profile and gets a CV for each position. Signs in with Google or GitHub. |
| Recruiter | Maintains the attribute library. Browses positions and published CVs, likes CVs and discusses positions (positions and CVs are planned). |
| Administrator | Maintains the attribute library and the user list. |
| Repository maintainers | Keep the code, tests, docs and deployment working. |
| Assessors | The course reviewers and HR reviewers named in the assignment. They read the code and the defense notes in [DEFENSE.md](../DEFENSE.md) ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §12). |

**Evidence:** `README.md`, `docs/REQUIREMENTS.md`, `CLAUDE.md` §0, §5, §6, §10, §12, `src/CvPlatform.Web/Features/Account/AppRoles.cs`
