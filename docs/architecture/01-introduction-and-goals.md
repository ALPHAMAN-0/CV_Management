# 1. Introduction and goals

## Purpose
The CV Management Platform is a Blazor Server web app ([README.md](../../README.md)). Candidates build one structured profile once. They generate a CV for each position from it. Recruiters define positions, with attribute templates and access rules. They browse published CVs, like them and discuss positions in real time. The project is also a graded capstone with a live defense. The assignment is in [REQUIREMENTS.md](../REQUIREMENTS.md).

## Current state
This table is based on the code at the time of writing.

| Area | State |
|------|-------|
| Sign-in with Google or GitHub, roles, bootstrap administrator | Built |
| User list for administrators (view only) | Built |
| Attribute library: create, edit, delete, options, categories, system attributes | Built |
| Language (English, Bengali) and theme (light, dark) choices | Built |
| Health check with a database check | Built |
| Candidate profile values and projects, autosave | Planned (phases P3) |
| Positions, access rules, CVs, likes | Planned (phases P4 and P5) |
| Search, discussions, home page statistics | Planned (phase P6) |
| Block, delete and role changes for users, immediate revocation | Planned (phase P7) |

Phase names come from [CLAUDE.md](../../CLAUDE.md) §13.

## Key features
- Sign-in with Google or GitHub, with only verified emails accepted.
- Role-based access: Candidate, Recruiter, Administrator.
- An attribute library that recruiters and administrators maintain. It has eight attribute types.
- Languages: English and Bengali. Light and dark themes. Both choices are saved for signed-in users.

## Quality goals
1. **Access is restricted.** Only verified identities and allowed roles reach data. Checks run in the services, not only in the pages ([CLAUDE.md](../../CLAUDE.md) §5, §10).
2. **Edits do not overwrite each other silently.** Saves carry a version. A stale save becomes a conflict ([CLAUDE.md](../../CLAUDE.md) §6).
3. **The app is always deployable.** `main` deploys only after the build, the tests and the image check pass ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §0).
4. **The code stays small and explicit.** The author must explain every line. Libraries do most of the work ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §0, §14).

## Stakeholders
| Role | Expectation |
|------|-------------|
| Candidate | Builds a profile once and gets a CV for each position. Signs in with Google or GitHub. |
| Recruiter | Browses positions and published CVs. Likes CVs and discusses positions. (Positions and CVs are planned.) |
| Administrator | Manages the attribute library and users. |
| Repository maintainers | Keep the code, tests, docs and deployment working. |
| Assessors | The course mentor and HR reviewers. They read the code and the defense notes ([REQUIREMENTS.md](../REQUIREMENTS.md), [CLAUDE.md](../../CLAUDE.md) §12). |
