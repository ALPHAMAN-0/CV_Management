# 10. Quality requirements

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> Sec["Security"]
    Q --> Perf["Performance"]
    Q --> Rel["Reliability"]
    Q --> Mnt["Maintainability"]
    Q --> Use["Usability"]
    Q --> Dep["Deployability"]
    Sec --> S1["Verified identity only"]
    Sec --> S2["Role checks in services"]
    Sec --> S3["Antiforgery on state changes"]
    Perf --> P1["Paged and sorted in the database"]
    Rel --> R1["Health check with database check"]
    Rel --> R2["Sign-in survives redeploys"]
    Mnt --> M1["Pure Domain project"]
    Mnt --> M2["Automated tests"]
    Use --> U1["English and Bengali"]
    Use --> U2["Light and dark theme"]
    Dep --> D1["Deploy only after checks pass"]
```

## Quality scenarios

No timing target, uptime figure or SLA is defined in the repo. The response measures below come from the code and the CLAUDE rules.

| ID | Quality | Scenario | Expected response | Evidence |
|----|---------|----------|-------------------|----------|
| QS-01 | Security | A candidate calls the attribute list service directly. | The call throws `UnauthorizedAccessException`. No rows are returned. | `tests/CvPlatform.Web.Tests/AttributeServiceTests.cs` (`Candidates_are_refused`) |
| QS-02 | Security | A GitHub account has no verified primary email. | No email is accepted. The user returns to the sign-in page with a localized error. | Code only: `src/CvPlatform.Web/Infrastructure/VerifiedEmailGitHubHandler.cs`, `src/CvPlatform.Web/Components/Account/Pages/ExternalLogin.razor`. No automated test. |
| QS-03 | Concurrency | Two editors save the same attribute version. | One save wins. The other receives a conflict with the server state. | `tests/CvPlatform.Web.Tests/AttributeServiceTests.cs` (`Concurrent_saves_of_the_same_version_let_exactly_one_win`) |
| QS-04 | Performance | An administrator opens the user list. | One `COUNT` and one page query per load. The page size limits the rows. | Code: `src/CvPlatform.Web/Features/Admin/UserAdminService.cs`. The query count is checked by hand in the SQL log ([CLAUDE.md](../../CLAUDE.md) §3), not by a test. |
| QS-05 | Reliability | The database stops answering. | The health endpoint at /health reports the database check as failing. The host can restart the container ([DEFENSE.md](../DEFENSE.md)). | Code: `src/CvPlatform.Web/Program.cs`. Only the healthy case is tested. |
| QS-06 | Reliability | The app is redeployed. | Signed-in users stay signed in, because the Data Protection keys are in the database. | Code: `src/CvPlatform.Web/Program.cs`. No automated test. |
| QS-07 | Usability | A user switches to Bengali. | The culture cookie is set and the page reloads in Bengali. Signed-in users keep the choice. | `tests/CvPlatform.Web.Tests/PreferenceEndpointTests.cs` (`Choosing_bengali_sets_the_culture_cookie_and_translates_the_ui`) |
| QS-08 | Deployability | A commit fails the image check. | The deploy job does not run, so the live site keeps the last good build. | `.github/workflows/ci.yml` (job `deploy` needs `build-test` and `docker`) |
