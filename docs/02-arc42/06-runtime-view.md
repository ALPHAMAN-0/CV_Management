# 6. Runtime view

Four flows that matter most, each taken from the code path as it is written. The participant names are the component names of [C4 Level 3](../03-c4-model/03-component.md).

## Flow 1: sign-in with Google or GitHub

The user chooses a provider on the sign-in page. The provider returns the user to the callback, and the app either finds the user or creates and links one.

```mermaid
sequenceDiagram
    participant B as Browser
    participant L as Sign-in Pages
    participant E as Identity Endpoints
    participant P as Google or GitHub Sign-in
    participant X as Sign-in Pages (ExternalLogin)
    participant U as User Onboarding
    participant D as PostgreSQL Database
    B->>L: Open the sign-in page
    L-->>B: One button per configured provider
    B->>E: POST PerformExternalLogin with the provider
    E-->>B: Challenge redirect to the provider
    B->>P: Authorize the app
    P-->>B: Redirect to the callback path
    B->>X: Open ExternalLogin
    X->>D: Find the user by provider login
    alt Known login
        X->>U: Set up roles and profile
        X->>X: Sign in with the cookie
    else New login
        X->>D: Find the user by verified email, or create one
        X->>U: Set up roles and profile
        X->>X: Link the login and sign in with the cookie
    end
    X-->>B: Redirect to the return URL
```

Notes from the code:

- Only a verified email reaches this page. See [ADR-0004](../04-adr/0004-external-sign-in-with-aspnet-identity.md).
- A provider error text is logged and never shown (`ExternalLogin.razor`).
- A blocked user (a locked-out account) is sent to the lockout page, even if they link a second provider.
- Roles are set before the cookie is written, so the cookie already carries them (`UserOnboarding.cs`).

## Flow 2: saving an attribute with a conflict

The editor sends the version it loaded. The service checks it and, when it differs, returns the server state so that the editor can merge.

```mermaid
sequenceDiagram
    participant R as Attribute Pages (editor)
    participant S as Attribute Service
    participant D as PostgreSQL Database
    participant C as Conflict dialog
    R->>S: SaveAsync with the expected version and the fields
    S->>S: Check the Recruiter or Administrator policy
    S->>D: Read the attribute with its options
    alt Version differs from the expected one
        S-->>R: Conflict with the server state
        R->>C: Show each field changed on both sides
        C-->>R: Keep mine or use theirs, per field
        R->>S: Save again on the server version
    else Version matches
        S->>D: Update where the version still matches
        D-->>S: One row updated
        S-->>R: Saved with the new version
    end
```

Notes from the code:

- The editor merges field by field with `ThreeWayMerge`. Only a field that both sides changed to different values needs a choice.
- The `UPDATE` checks the version as well. A save that lands between the read and the write becomes a conflict, not an overwrite.
- The explicit Save button drives this flow. The attribute library does not autosave (`AttributeEditor.razor`).

## Flow 3: an administrator lists users

```mermaid
sequenceDiagram
    participant A as Administrator browser
    participant G as User Admin Pages
    participant S as User Admin Service
    participant D as PostgreSQL Database
    A->>G: Open the users page
    G->>S: ListAsync with search, page and sort
    S->>S: Check the Administrator role
    S->>D: COUNT of users matching the search
    S->>D: One page of users with role flags
    D-->>S: Rows
    S-->>G: Items and total count
    G-->>A: Rows and pager
```

Notes from the code: the role flags are `EXISTS` subqueries in the page query, so the list needs no query per row. Sorting works only on the whitelisted columns (Email, CreatedAt). Other sorts fall back to newest first.

## Flow 4: switching the language

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as App bar form
    participant P as Preferences Endpoints
    participant D as PostgreSQL Database
    B->>F: Choose the other language
    F->>P: POST /Preferences/Culture with antiforgery token
    P->>P: Check that the culture is supported
    P-->>B: Set the culture cookie
    opt Signed-in user
        P->>D: Save PreferredCulture
    end
    P-->>B: Local redirect to the return URL
    B->>B: Page reloads in the new language
```

Notes from the code: the return URL must be local, or the request falls back to the home page. The theme switch uses the same path, with `PreferredTheme`.

**Evidence:** `src/CvPlatform.Web/Components/Account/Pages/ExternalLogin.razor`, `src/CvPlatform.Web/Features/Account/UserOnboarding.cs`, `src/CvPlatform.Web/Features/Attributes/AttributeService.cs`, `src/CvPlatform.Web/Features/Admin/UserAdminService.cs`, `src/CvPlatform.Web/Infrastructure/Preferences.cs`
