# Gathering evidence by source

## Figma file

- Trace prototype starts and reactions before frame numbering. Check unresolved destinations and missing branches. Cite names with node IDs because names repeat.
- Extract visible text in bulk for voice and content. Inspect screenshots of the chosen flow, including sticky notes, and read available comments.
- Distinguish iterations from states by visible content. An unwired frame can show a state without proving the transition.
- Inspect hidden layers and relevant component variants. Skip icon and illustration sets unless they convey state. An unused variant leaves a gap for the trigger. Note whether wiring alone would suffice. Mark inaccessible sets unchecked.
- Look for intermediate frames during waits. Static frames can't verify timing, announcements, zoom or motion preferences.

## Running app or live site

Exercise the flow without changing product code or stored data. Simulate realistic responses in the browser, including validation, access, conflict, rate limit and server failures, offline, stalled requests and blocked services or assets. Abort a lazy chunk to check how much of the page survives. Check server-rendered pages without JavaScript. Tag simulated conditions as mocked.

## Codebase

Trace each request through status handling, timeout and recovery. Check whether different failures collapse into one message, how far component errors propagate and whether log-only failures leave users or operators unaware.

## PRD or spec

A named state without details is Implied. Look for trigger, copy and recovery before marking it Designed.
