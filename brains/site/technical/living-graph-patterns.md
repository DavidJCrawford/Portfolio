---
type: Technical Note
title: "Living-Graph Interface Patterns"
description: "The hardening checklist for brain-style interactive node graphs — pointer-events discipline, the touch grammar, coordinate honesty, and the verification recipes."
tags: [interaction, svg, touch, patterns]
timestamp: 2026-07-04T00:00:00Z
---

# Summary

The house speciality is the living node graph — [the brain graph](./brain-graph.md) and its
descendants (the Data Act graph in the data-stewardship project). Every one of these rules
was paid for with a real bug in a real build. When making this kind of interface, this
note is the pre-flight checklist; when *porting* one, port these guards first — they are
load-bearing architecture that looks like boring CSS.

# 1 · Decoration never intercepts

Every visual-only layer — hover blobs, mini-blobs, the comet, labels, hulls, legends —
gets `pointer-events: none`, explicitly, with a comment saying why. The corollary that
actually bites: **`opacity: 0` is not gone.** Invisible elements still hit-test, so a
faded-out hover blob silently swallows clicks wherever it last appeared. Anything that
fades must also be non-interactive (or `display: none`). Conversely, real targets are
explicit: an oversized invisible hit circle with `pointer-events: all` (≥14px radius;
more on touch), never the visible dot alone.

# 2 · Touch is its own input grammar

- Guard every mouse handler per-event with `pointerType` — hybrids need both modes.
- Drive touch at the **stage** level: implicit pointer capture retargets a touch to the
  element it started on, so per-node `pointerenter`/`leave` never fire mid-drag. Hit-test
  by distance yourself (generous radius — fingers are blunter than cursors).
- Match the finger by `pointerType === 'touch' && isPrimary`, **never by `pointerId`** —
  iOS Safari does not keep pointerId stable across down/move/up for one touch.
- Labels go **above** the finger; release-over-node selects; flush any pending
  activation when the finger leaves everything, or a fast sweep pops things open late.

# 3 · Coordinates and layout stay honest

- Screen→model mapping must respect the *fitted* viewBox: with `preserveAspectRatio`
  (meet), an SVG letterboxes inside its box — divide by the element rect alone and every
  hit-test drifts, worst on tall screens.
- Observe size with a `ResizeObserver` on the stage; `window` resize events don't always
  fire (programmatic viewport changes, container-driven reflow). After a size change,
  re-measure and re-fit (reheat the sim if fitting is simulation-driven).
- If an element has its own `display` rule, the `hidden` attribute is defeated — add
  `[hidden] { display: none; }` beside it.
- Idle-skipping render loops need explicit wake conditions: any state change (resize,
  selection, filter) must re-enter the "animating" predicate or the change never paints.

# 4 · Verify with synthetic adversity

The recipes that catch these classes of bug before a human does:

- **Hit-test through open overlays**: `document.elementFromPoint` at a node's centre
  while its hover state is fully open — the result must be inside the node.
- **Unstable-pointerId touch runs**: dispatch down/move/up each with a *different*
  pointerId (`isPrimary: true`) — the interaction must survive, because iOS is that.
- **Aspect-ratio sweep**: portrait and letterboxed sizes, confirming hit-tests land.
- **State-transform audit**: read the viewport transform and node bounds directly and
  check the framing maths, rather than trusting a screenshot's composition.

# Related

- [The Brain Graph](./brain-graph.md)
- [Progressive Enhancement & Accessibility](./progressive-enhancement.md)
- [Liquid Comet Cursor](./liquid-cursor.md)
