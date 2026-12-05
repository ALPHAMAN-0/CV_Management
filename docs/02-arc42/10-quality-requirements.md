# 10. Quality requirements

The quality goals are in [§1](01-introduction-and-goals.md). This section turns them into scenarios. No timing target, uptime figure or SLA is defined in the repo, so measures are given only where the repo states one or a test checks one.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> Sec["Security"]
    Q --> Rel["Reliability"]
    Q --> Perf["Performance efficiency"]
    Q --> Mnt["Maintainability"]
    Q --> Use["Usability"]
    Sec --> QS01["QS-01, QS-02"]
    Rel --> QS03["QS-03, QS-05, QS-06, QS-08"]
    Perf --> QS04["QS-04"]
    Mnt --> M1["Pure Domain project and automated tests"]
    Use --> QS07["QS-07"]
```

The tree names the ISO 25010 characteristics that the scenarios use. Deployability is listed under reliability.

## Quality scenarios

Each scenario is written as source, stimulus and response. The related requirement is the RTM row that it relates to.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Security | A candidate calls the attribute list service directly. The call throws `UnauthorizedAccessException`, and no rows are returned. | Covered by the test `Candidates_are_refused` | FR-06, NFR-03 |
| QS-02 | Security | A GitHub account has no verified primary email. No email is accepted, and the user returns to the sign-in page with a localized error. | Target not defined. Code only; no automated test. | NFR-02 |
| QS-03 | Concurrency | Two editors save the same attribute version. One save wins, and the other receives a conflict with the server state. | Covered by the test `Concurrent_saves_of_the_same_version_let_exactly_one_win` | FR-10 |
| QS-04 | Performance | An administrator opens the user list. The database runs one `COUNT` and one page query per load, and the page size limits the rows. | Target not defined. The query count is checked by hand in the SQL log ([CLAUDE.md](../../CLAUDE.md) §3), not by a test. | NFR-01 |
| QS-05 | Reliability | The database stops answering. The health endpoint at `/health` reports the database check as failing, and the host can restart the container. | Target not defined. Only the healthy case is tested (`Health_reports_healthy_once_migrations_have_run`). | NFR-06 |
| QS-06 | Reliability | The app is redeployed. Signed-in users stay signed in, because the Data Protection keys are in the database. | Target not defined. No automated test. | NFR-05 |
| QS-07 | Usability | A user switches to Bengali. The culture cookie is set and the page reloads in Bengali. Signed-in users keep the choice. | Covered by the test `Choosing_bengali_sets_the_culture_cookie_and_translates_the_ui` | FR-19 |
| QS-08 | Reliability (deployability) | A commit fails the image check. The deploy job does not run, so the live site keeps the last good build. | Target not defined. Enforced by the job dependencies in `.github/workflows/ci.yml`. | NFR-07 |

**Evidence:** `tests/CvPlatform.Web.Tests/AttributeServiceTests.cs`, `tests/CvPlatform.Web.Tests/HealthEndpointTests.cs`, `tests/CvPlatform.Web.Tests/PreferenceEndpointTests.cs`, `src/CvPlatform.Web/Features/Admin/UserAdminService.cs`, `src/CvPlatform.Web/Program.cs`, `.github/workflows/ci.yml`
