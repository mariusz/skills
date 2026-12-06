# Gathering evidence by source

Read the section for each kind of source under review. Each says how to choose the flow, what counts as evidence, and where states hide.

## Figma file

- **Choosing the flow.** Read the page's prototype flow starting points and reactions first (a read-only plugin call: `figma.currentPage.flowStartingPoints`, and `reactions` on each top-level frame). A wired path is the designer's own statement of the primary flow. With no wiring, use frame-name numbering (00, 01, 02…).
- **Reading copy cheaply.** One read-only plugin call that dumps the visible text of every top-level frame gives the voice and the content of the whole page; take screenshots only of the frames in the chosen flow.
- **Evidence is a node id.** Frame names repeat ("Translation" ×9). Cite `name (node id)`. A prototype connection, or the absence of one, is evidence for transitions: a wired path with no failure branch shows that the failure isn't designed. A reaction whose destination doesn't resolve is a finding when the target should be on this page.
- **Iterations vs states.** Same-named or near-duplicate frames are usually iterations or stress tests. A frame is evidence for a state only when its content shows that state (error copy, a spinner, an empty list). An unwired frame inside a wired flow: note it, and count it as Designed only if it visibly shows the state.
- **Hidden layers.** Designers park states in hidden layers ("Job status", "Error"). List hidden children of the frames in scope before calling a state Missing.
- **Component variants.** List the variant sets of the component instances in the flow (`getMainComponentAsync`, then the parent component set's children). Skip icon and illustration sets. A matching variant (`State=Error`, `Disabled`) that exists but isn't placed for the trigger is Missing, with **Needs: engineering only** or **design work** depending on whether the variant is complete. Mark components you couldn't inspect as *not checked*.
- **Annotations and comments.** Sticky notes are widgets; their text often isn't exposed to the plugin API, so read them from a screenshot. Check file comments when a tool for them is available; state decisions often live there.
- **What a static file can't show.** Timing (§2 of the catalog) becomes one question: is there a frame between the action and the result? Most of §6 (zoom, screen readers, reduced motion) is *not checked*; carry those concerns into the Accessibility field of definitions instead.

## Running app or live site

- Observe each state rather than infer it. Drive the app with a browser automation tool and inject failures at the network layer: error statuses the API can return (400, 401, 403, 404, 409, 429, 5xx), offline, a slow or stalled response, an aborted code-split chunk or asset, blocked third-party hosts. Tag what you saw this way `[mocked]`.
- Test your own code failing, not only the API: abort the lazy chunk behind a button and see how much of the page survives.
- When the backend can't run (no secrets, no database), mock at the network layer and tag classifications that rest on reading code `[code]`.
- Check what still works with JavaScript disabled when the site is server-rendered.
- Don't change the product's code or data to reach a state; if a state needs that, read it from code and say so.

## Codebase

- For each action, trace the request to where its result is handled: does every status the server can return map to its own message, or do they collapse into one? Is there a timeout? Is there an error boundary around lazily loaded or third-party components, and how much of the page does it take down?
- Errors that are only logged (`console.error`, server logs) are silent failures to someone: to the user, or to the operator who never hears about them.
- Cite file and line.

## PRD or spec

- States the PRD names but doesn't describe are Implied; states it describes are Designed only when trigger, copy, and recovery are all specified.
- When asked to extend the PRD, write the states into it in its own format.
