---
name: progressive-explainer
description: Turn a technical result (a prototype, benchmark, investigation or proposal) into a self-contained HTML explainer that leads with the takeaway and one before/after diagram, then deepens through numbered tabs into architecture, verification, performance and rollout. Use when a report, receipts or findings need to reach engineers or leadership who may read only the opening. Use system-walkthrough for a step-by-step tour of how existing code behaves.
---

# Progressive explainer

Make one page that works at every depth. A reader who stops after the headline,
the opening paragraph and one diagram should be able to repeat the result. A reader
who keeps going should find each claim's evidence one tab deeper. Start from
[the template](assets/template.html); spend the effort on the argument, the
picture and the numbers, not on rebuilding tabs and theme code.

## 1. Collect the authoritative inputs

Read the report, measurement receipts and any decision records first. List every
number the page will show and where it comes from. Never change a number from its
source; when the report and a receipt disagree, show the receipt and note the gap.
With only a report, treat it as the source and note where it contradicts itself.
Check units a reader could misread (for example "1M" meaning one month, not one
million rows) and spell them out on the page.
Record measurement conditions (environment, data, sample size, warm or cold) and
which claims are measured, estimated or proposed. Choose the metric the reader feels,
such as per-request latency, rather than an aggregate that only looks large.

## 2. Write the punchline before anything else

- **Headline (h1):** name the change plainly in at most about 70 characters, for
  example "A columnar data API alongside GraphQL". No slogans, superlatives or bare
  multipliers; the dek carries the result.
- **Dek:** one paragraph of at most four sentences and about 80 words. It says what
  changed, gives the one or two headline results with their numbers, and says what
  the page covers. Define any internal name a newcomer would not know, in passing.
  Keep both short enough that the overview diagram starts on the first screen.
- **Picture:** sketch the overview diagram (step 3) before writing any tab.

Test the opening: give only the headline, dek and diagram (a first-screen
screenshot, or the text plus the diagram's labels and result lines) to a fresh
reader or subagent and ask what the page concludes. If they cannot say, fix the opening first.
If you cannot state the punchline in two sentences, the analysis is not done.

## 3. Draw the change in one picture

Directly under the dek, show one diagram titled as a finding, with the kicker
"The change in one picture" or similar. Hand-build it as inline SVG or HTML/CSS.

- **Before/after** for a change: two rows (or columns) of the same flow with the same
  endpoints, so the difference is the only thing that moves. Mark the steps the
  change removes (dashed outline, the baseline series color) and highlight a new
  component with a "New" label.
- **Key mechanism** when there is no "before": one flow with the deciding step emphasized.
- Print the measured outcome on each row in large type, colored by series, with its
  conditions in small type beside it (for example `9,458 ms end to end · 1.79 GB heap`).
- Keep it to about four to six boxes per row with short labels. Detail goes in the tabs.
- With more than two variants (say, two transports or codecs), show the one the
  headline numbers use and name it on the row; the others appear in the tabs.
- A two- or three-sentence caption says how to read it and states the main caveat.

## 4. Lay out the overview tab

Use this order. Skip a block only when it has nothing true to say.

1. Headline, dek and overview diagram (steps 2 and 3).
2. **Headline results:** two cards for two distinct wins, or three to four stat tiles
   shown as `before → after` when there are more (for example speed, capacity and
   parity). Each card has a big number, a one-line meaning, three or
   four evidence rows and a link to the tab that proves it.
3. **What this is:** two short paragraphs on what was built and what stayed the same.
4. **Scope of the evidence:** where the numbers come from (for example, local seeded
   runs and not production), in a visible note or an open-by-default disclosure.
5. **Results table:** every headline metric, baseline against the new path, with ratios.
6. **Honest ledger:** three columns: what holds up, real caveats, decisions that remain.

## 5. Deepen through numbered tabs

Use three to five tabs after Overview. Each answers one question a skeptical reader
asks next, typically:

- **How it works:** architecture diagram, interfaces, and before/after code.
- **Is it correct:** the verification method, coverage and parity or accuracy results.
- **How fast or how much:** distributions, scaling, cost and where the time goes.
- **How we measured:** environment, workloads, sample sizes, instruments and the
  limits of the measurements.
- **What it takes:** rollout phases, risks, open decisions and next steps.

Each tab opens with a kicker, a heading that states its conclusion and one
paragraph that answers the tab's question. Then figures, then detail. End each tab
with a "Next:" link to the following tab. Tabs are numbered, keyboard-navigable and
hash-addressable (`#performance`), and cross-links from Overview cards open them.

Inside tabs:

- Every chart has a finding as its title, units and sample size in the subtitle, a
  "Reading it" caption with the takeaway, and a table view in a disclosure. Add a
  toggle (percentile, scale, workload) only when it answers a real question.
  Follow a data-visualization skill such as `dataviz` when one is available.
- Show the code a reader would write before and after, side by side. Put the actual
  code an agent or system ran behind an expandable section; if the sources do not
  include it, name where it lives instead of inventing it.
- Keep series colors fixed across the page: the baseline is always one color and
  the new path always another, in the overview diagram, cards, charts and tables.
  Give extra variants their own fixed colors (the template has `--new-2`).
- The template's chart is a dot plot; build bar or line charts the same way, from a
  `DATA` array with a table view.
- State each caveat next to the claim it limits, not only in a closing list.

## 6. Keep the tone plain

This is an explanation, not a pitch. Prefer "A columnar data API alongside GraphQL"
to "10× faster data". Report local or partial results as such and generalize only as
far as the evidence goes. Avoid launch-post headings, exclamation and adjectives that
do not carry information. Say what the work does not show.

## 7. Verify before delivering

- Open the page in a real browser (any automation that drives Chrome or similar)
  at 1440×800, 900×700 and 390×844. Visit every tab,
  toggle, disclosure and cross-link, in both light and dark themes. Confirm no
  horizontal page overflow, readable diagram text and that the overview diagram
  starts on the first screen at desktop width.
- Trace every number on the page back to its source list from step 1.
- Run the fresh-reader test of the opening from step 2 on the finished page.
- Print preview should show all tabs in order.

Deliver a single self-contained HTML file with no external scripts, fonts or data
requests, so it works as a shared artifact or a file attachment. Publish only where
the user has authorized. Keep local paths out of the page, and match people's and
customers' names to the audience: fine for an internal team page, removed for
anything shared outside. Ask when the audience is unclear.

See [anatomy.md](references/anatomy.md) for the component patterns in the template
and how to adapt them.
