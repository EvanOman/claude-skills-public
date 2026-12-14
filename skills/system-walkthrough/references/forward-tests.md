# Forward tests and review corrections

The first release was exercised on two public systems by separate native agents.
Each received the skill, a realistic reader question and raw pinned sources, without
the designer's intended diagram or answer. Both authored JSON and used the shared
renderer unchanged. Their choices were then reviewed independently, including a
subscription-backed Claude source review, a native adversarial browser review and
a native security review. The final examples are in `examples/`.

| Guide | Bounded question | Source pin |
| --- | --- | --- |
| Valkey 9.1.3 | Delivery, acknowledgement and recovery of one consumer-group entry | `29173b67508b2de4c0f0ed551f3b47cf19fc3ca8` |
| SQLite 3.54.1 | An old reader, a newer WAL commit and partial checkpoint progress | `57520227c95396ce39ba6ecaac8d475b78dd3964` |

## Problems observed, and the narrow corrections

| Observed problem | Change |
| --- | --- |
| Authors had to inspect the builder to discover optional page navigation. | Documented `navigation` in the model reference. |
| Pre-numbered step titles duplicated the renderer's numbers. | Documented unnumbered titles. |
| A return-route label landed on a bend. | Documented middle-segment placement and collinear waypoints; corrected authored geometry. |
| Valkey's first draft compared two recovery cases without an ordinary baseline. | Added normal completion before the two failure alternatives; guidance now asks for this comparison when useful. |
| Empty consumer PEL snapshots implied records that were not necessarily created. | Stated prior consumer registration with pinned creation evidence; guidance distinguishes absent from empty state. |
| SQLite's first draft excluded slot-0 readers from checkpoint barriers. | Corrected the claim and takeaway: a held slot-0 read lock can block all backfill. Added the actual lock acquisition and reader-entry code pointers. Guidance now checks negative claims at the enforcement path. |
| SQLite's copy arrow visually assigned work to a file; a local COMMIT result was styled as an unopened return. | Copy arrows now originate at the checkpoint operation; the condensed COMMIT result is local control. Validator warns on unopened returns. |
| An event became active while its arrow remained off-screen on phones. | Shared renderer reveals the selected exchange horizontally. Geometry checks detect the old failure and pass the fix. |
| Lane names scrolled away when a lower sequence row became active. | A sticky header preserves lane names and horizontal alignment while the event viewport scrolls. |
| The desktop inspector could clip the right edge of an intrinsically wide map. | The shared layout stacks the inspector when the complete diagram cannot fit beside it. |
| Direct embedding could inject CSS through an unvalidated map width. | Runtime dimensions must be finite positive numbers; custom width uses `style.setProperty`. The exact exploit was rejected on recheck. Packed builds already validated dimensions. |

## Takeaway-first opening (December 2026)

Several long technical explainers built for engineering and product leadership
(a prototype data path and an agent execution mode) went through the same revisions.
Each first draft explained what was built before saying what it achieved, and read
like a pitch. The versions readers praised opened with a plain headline that stated
the result, a subtitle carrying the two key numbers, and a single before/after
diagram with the measured outcome printed on each row, then deepened through tabs.
The reader feedback was "give me the punchline before you tell me how you got there."

| Observed problem | Change |
| --- | --- |
| The page opened with the question and scope; the first picture was the full interactive map, dense enough that a skimming reader could not find the point. | Added an optional `overview` figure rendered directly under the subtitle: one to three rows of a few boxes, each ending in a result line. `validate` warns when it is missing. |
| Drafts explained the process before the outcome. | SKILL.md now asks for the punchline in the title and subtitle, a drafted overview before map layout, and a fresh-reader check of the opening. |
| Headlines oversold local measurements. | Guidance asks for plain statements with caveats next to the claim. |

The bundled starter models a two-row overview. The Valkey and SQLite showcases
predate it and still validate, with the overview warning.

## First-release verification

On 30 October 2026, the final generated Valkey page passed 2,565 browser assertions
and SQLite passed 2,966 across 1440, 900 and 390 widths. Checks cover every control,
direct/reverse selection and full snapshots, highlighted nodes/edges, actual arrow
endpoints and visible destinations, node text fit, real keyboard events, theme
reload, denied storage, reduced motion and local-file reading with zero remote
assets. All eight helper/mutation tests passed. A mutation test removes rendered
arrowheads, freezes horizontal scrolling and disables sticky headers; the browser
verifier detects all three.

Thirty-three primary source URLs were checked against exact Git objects and line
bounds, or live documentation HTTP responses with unpinned status disclosed. Source
review checked causal claims separately from UI checks. Security recheck found no
remaining actionable finding in the reviewed build/embedding paths.

These are source-derived illustrative guides. Neither upstream database/server was
built or executed for this release, and no production configuration or durability
claim was tested. Browser tests used desktop Chromium at resized viewports, not
physical phones, Safari or a screen-reader session. Print expansion and no-script
text are provided; a physical print/accessibility-device audit was not performed.

## Usability follow-up: reading beside the diagram

Reader feedback exposed a gap in the first-release checks: controls could update
correctly while the diagram, explanation and Next button were separated by more
than a screen. At 1440×800, SQLite's walkthrough diagram was 967 px tall and its
explanation began over 1,050 px below the diagram's top. The old tests always used
a 1,000 px viewport height and mostly activated controls programmatically, so they
did not establish that the reading task was usable.

The shared renderer now groups the diagram, active explanation and navigation in
a viewport-budgeted reading stage. Wide screens use columns; narrow screens use
bounded rows. Diagrams keep their authored text scale and pan internally to the
selection. The reader scrolls independently, resets to the selected heading, and
keeps longer state/evidence and direct-selection controls accessible. Previous and
Next remain outside both scrolling panels. Print and full text alternatives remain
available.

The quality guide and browser verifier now require physical co-visibility and a
reader task at 1440×800, 900×700 and 390×844, including pointer/keyboard stepping,
stable outer scroll, selected diagram content and reader reset. A layout mutation
must fail even when the selected model data is still correct. Source models and
their factual claims are unchanged by this layout correction.

Both regenerated showcases passed the strengthened offline Chromium checks:
3,383 for SQLite and 3,117 for Valkey. All nine helper/mutation tests passed.
The old published SQLite artifact fails the new physical-viewport checks at all
three reference sizes. Desktop and phone screenshots were inspected separately;
the viewport and browser limitations above still apply.
