# 6. Runtime view

Four scenarios from the code. Each diagram follows the code path as it is written.

## Scenario 1: sign-in with Google or GitHub

```mermaid
sequenceDiagram
    participant B as Browser
    participant L as Login page
    participant E as Account endpoints
    participant P as Google or GitHub
    participant X as ExternalLogin page
    participant U as UserOnboarding and Identity
    participant D as PostgreSQL
    B->>L: Open sign-in page
    L-->>B: One button per provider
    B->>E: POST PerformExternalLogin with provider
    E-->>B: Challenge redirect to provider
    B->>P: Authorize the app
    P-->>B: Redirect to the callback path
    B->>X: Open ExternalLogin
    X->>U: Find user by provider login
    U->>D: Read user and login rows
    alt Known login
        X->>U: Set up roles and profile
        X->>U: Sign in with the cookie
    else New login
        X->>U: Find user by verified email or create one
        X->>U: Link the login and set up roles and profile
        X->>U: Sign in with the cookie
    end
    X-->>B: Redirect to the return URL
```

Notes from the code:
- Only a verified email reaches this page. See [ADR-0004](../adr/0004-external-sign-in-with-aspnet-identity.md).
- A provider error text is logged and never shown. A blocked user is sent to the lockout page, even if they link a second provider.
- Roles are set before the cookie is written, so the cookie already has them.

## Scenario 2: saving an attribute with a conflict

```mermaid
sequenceDiagram
    participant R as Editor in the browser
    participant S as AttributeService
    participant D as PostgreSQL
    participant C as ConflictDialog
    R->>S: SaveAsync with expected version and fields
    S->>S: Check the Recruiter or Administrator policy
    S->>D: Read the attribute with its options
    alt Version differs from expected
        S-->>R: Conflict with the server state
        R->>C: Show each field changed on both sides
        C-->>R: Keep mine or use theirs, per field
        R->>S: Save again with the server version
    else Version matches
        S->>D: Update where the version still matches
        D-->>S: One row updated
        S-->>R: Saved with the new version
    end
```

Notes from the code:
- The editor merges field by field with `ThreeWayMerge`. Only a field that both sides changed to different values needs a choice.
- The `UPDATE` checks the version as well. A save that lands between the read and the write becomes a conflict, not an overwrite.
- An explicit Save button drives this flow. The attribute library does not autosave.

## Scenario 3: an administrator lists users

```mermaid
sequenceDiagram
    participant A as Administrator browser
    participant G as Users grid
    participant S as UserAdminService
    participant D as PostgreSQL
    A->>G: Open the users page
    G->>S: ListAsync with search, page and sort
    S->>S: Check the Administrator role
    S->>D: COUNT of users matching the search
    S->>D: One page of users with role flags
    D-->>S: Rows
    S-->>G: Items and total count
    G-->>A: Rows and pager
```

Notes from the code: the role flags are `EXISTS` subqueries in the page query, so the list needs no query per row. Sort works only on the whitelisted columns (Email, CreatedAt). Other sorts fall back to newest first.

## Scenario 4: switching the language

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as App bar form
    participant P as Preferences endpoint
    participant D as PostgreSQL
    B->>F: Choose the other language
    F->>P: POST Preferences Culture with antiforgery token
    P->>P: Check the culture is supported
    P-->>B: Set the culture cookie
    opt Signed-in user
        P->>D: Save PreferredCulture
    end
    P-->>B: Local redirect to the return URL
    B->>B: Page reloads in the new language
```

Notes from the code: the return URL must be local, or the request falls back to the home page. The theme switch uses the same path, with `PreferredTheme`.
