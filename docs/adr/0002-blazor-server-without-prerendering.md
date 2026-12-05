# ADR-0002: Blazor Web App in Interactive Server mode without prerendering

**Date**: 2026-09-23
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-09-23 above is the date of the earliest evidence (the Initial migration).

## Context
The app is a signed-in tool with data grids, autosave and, later, real-time discussions ([CLAUDE.md](../../CLAUDE.md) §6, §9, §11). The project rules fix the stack as Blazor Web App with a global InteractiveServer render mode ([CLAUDE.md](../../CLAUDE.md) §1). Prerendering would run each page twice, once static and once interactive, and that doubles every query ([DEFENSE.md](../DEFENSE.md), P0). Only the two sign-in pages must write cookies in an HTTP response, so only they stay static.

## Decision
We run the UI as a Blazor Web App in Interactive Server mode with prerendering off. `src/CvPlatform.Web/Components/App.razor` sets this with `InteractiveServerRenderMode(prerender: false)`. The two sign-in pages stay static server-rendered, and they opt out of interactive routing.

## Alternatives Considered
### Alternative 1: Prerender with PersistentComponentState
- **Pros**: the first paint arrives before the connection opens.
- **Cons**: every page needs state-persistence code, and queries still need care.
- **Why not**: [DEFENSE.md](../DEFENSE.md) rejects it because of the extra code on every page. The project aims for the least custom code.

### Alternative 2: Blazor WebAssembly
- **Pros**: no server circuit per user.
- **Cons**: the data would need a separate API layer, and the browser would run the code.
- **Why not**: not stated in the repo. The repo has no API layer, and the stack keeps EF Core on the server (inferred).

### Alternative 3: Empty template with hand-written Identity
- **Pros**: no unused pages.
- **Cons**: more code to defend for the same result.
- **Why not**: [DEFENSE.md](../DEFENSE.md) rejects it (P0, template choice).

## Consequences
### Positive
- Each page runs its queries once.
- Server-side state is simple. Components can call services directly.

### Negative
- The first paint waits for the connection.
- Interactive pages have no HTML for search engines. This is not a requirement ([DEFENSE.md](../DEFENSE.md)).

### Risks
- Each user holds a circuit (memory and a WebSocket) on one server. Scaling out needs sticky sessions and a shared event bus. Neither is built yet.
