# Anatomy of a progressive explainer

The template in `assets/template.html` is a working page with fictional example
content. Copy it, then replace content block by block. Its parts:

| Part | Template element | What to put in it |
| --- | --- | --- |
| Masthead | `header.mast` with `.eyebrow`, `h1`, `.dek`, theme toggle | Team / document type / date; the plain headline; the punchline paragraph with the headline numbers. |
| Depth tabs | `.tabbar` with numbered `.tab` buttons | Overview plus three to five tabs, each one reader question. IDs double as URL hashes. Panels are `panel-<id>`. |
| One picture | first `section` in Overview, inline `svg.diagram` | Before/after rows with identical endpoints. `.removed` marks steps the change deletes; `.newbox` plus the `New` pill marks the new component; `.big-b` / `.big-a` print each row's measured result. |
| Headline results | `.wins` cards or `.stats` tiles | Two distinct wins with a big number, a one-line meaning, evidence rows and a `data-goto` link to the tab that proves it. Use tiles for three or four `before → after` metrics. |
| What this is | short `.prose` | What was built and what stays the same. |
| Scope | `details.note` (open) | Where the numbers come from and what was not measured. |
| Results table | `.tbl-wrap table` | Every headline metric: baseline, new path, ratio, with sample sizes. |
| Ledger | `.ledger` with three cards | Holds up / caveats / decisions that remain. |
| Deeper tabs | one `.panel` per tab | Kicker, conclusion heading, one-paragraph answer, figures, detail, then a `.next` link. |
| Charts | `.chart` plus a `details` table view | Finding as title, units and n as subtitle, a "Reading it" caption. Dependency-free SVG drawn from a `DATA` array. |
| Code | `.two` with before/after `pre`, `details` for the code that actually ran | The caller's code before and after; the exact executed code behind a disclosure. |

## Adapting the overview diagram

- Lay rows out on a 980-unit-wide `viewBox`; keep text at 11.5–13 px so it stays
  readable. On narrow screens the figure scrolls horizontally inside `.scroll-x`
  rather than shrinking.
- For a mechanism with no baseline, delete the first row and emphasize the deciding
  step with `.newbox`.
- For a change in *how many round trips* happen (for example, many tool calls
  replaced by one script), draw the baseline as alternating call/result arrows
  between two boxes with a count ("24 calls over 20 turns"), and the new path as a
  single call into a bounded box that contains the new component.
- Columns instead of rows work when each side is a vertical stack; keep the shared
  endpoints aligned.

## Series colors

`--base` is the baseline and `--new` the new path, in both themes. Use them for the
diagram, the cards' big numbers, chart marks and table emphasis. Add `--new-2` only
for a second variant of the new path (for example, an internal transport).
