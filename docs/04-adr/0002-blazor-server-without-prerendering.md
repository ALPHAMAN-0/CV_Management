---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Blazor Web App in Interactive Server mode without prerendering

## Context and Problem Statement

The app is a signed-in tool with data grids, autosave and, later, real-time discussions ([CLAUDE.md](../../CLAUDE.md) §6, §9, §11). The project rules fix the stack as a Blazor Web App with a global InteractiveServer render mode ([CLAUDE.md](../../CLAUDE.md) §1). Which render mode should the pages use?

## Decision Drivers

* Each page should run its queries once. Prerendering runs a page twice, once static and once interactive, which doubles every query ([DEFENSE.md](../DEFENSE.md), P0).
* Only the two sign-in pages must write cookies in an HTTP response.
* The project aims for the least custom code.

## Considered Options

* Interactive Server mode without prerendering
* Prerendering with PersistentComponentState
* Blazor WebAssembly
* Empty template with hand-written Identity

## Decision Outcome

Chosen option: "Interactive Server mode without prerendering", because each page runs its queries once, components can call services directly, and no state-persistence code is needed on every page.

### Consequences

* Good, because each page runs its queries once.
* Good, because server-side state is simple. Components call services directly.
* Bad, because the first paint waits for the connection.
* Bad, because interactive pages have no HTML for search engines. This is not a requirement ([DEFENSE.md](../DEFENSE.md)).

### Confirmation

`src/CvPlatform.Web/Components/App.razor` sets `InteractiveServerRenderMode(prerender: false)`. The two sign-in pages stay static server-rendered and opt out of interactive routing. A change to the render mode needs a new ADR.

## Pros and Cons of the Options

### Prerendering with PersistentComponentState

* Good, because the first paint arrives before the connection opens.
* Bad, because every page needs state-persistence code, and queries still need care.
* Bad, because [DEFENSE.md](../DEFENSE.md) rejects it for the extra code on every page.

### Blazor WebAssembly

* Good, because there is no server circuit per user.
* Bad, because the data would need a separate API layer, and the browser would run the code.
* Neutral, because the repo does not say why it was not chosen. The repo has no API layer, and EF Core stays on the server (inferred).

### Empty template with hand-written Identity

* Good, because there are no unused pages.
* Bad, because it means more code to defend for the same result ([DEFENSE.md](../DEFENSE.md), P0).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/CvPlatform.Web/Components/App.razor` (added 2026-09-23), `docs/DEFENSE.md`, `CLAUDE.md` §1. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: each user holds a circuit (memory and a WebSocket) on one server. Scaling out needs sticky sessions and a shared event bus. Neither is built yet (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).
