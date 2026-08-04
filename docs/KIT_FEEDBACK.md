---
id:     DOC-KIT-FEEDBACK
type:   feedback-log
status: Living
---
<!--
KIT FEEDBACK — a running log of improvements to the *baseline starter kit* discovered while
building THIS project. Feedback FROM the project TO the kit (distinct from ORIGIN.md, which
records the kit's founding lessons from a prior project). Carry this stub into every project;
append a row as each lesson surfaces. At a later "kit pass," each row becomes a concrete change
to the baseline so the next project doesn't hit it. See 00_WAYS_OF_WORKING.md §9.
-->

# Kit feedback — improvements discovered while building <Project>

| Field   | Value                                                                                        |
| ------- | -------------------------------------------------------------------------------------------- |
| Status  | Living                                                                                        |
| Owner   | <name>                                                                                        |
| Purpose | Capture baseline-kit improvements found while building a real project, for a later kit pass.  |
| Related | [`ORIGIN.md`](../ORIGIN.md) (kit's founding lessons)                                          |

## How to use this

Each item is something the **kit itself** should change so the *next* project doesn't hit it —
not a fix scoped to this project. Priority is the **kit-impact**, not this project's. "Source"
is where it surfaced here. When something would have been a better baseline default (a tooling
gap, an example-code default, doc/process friction), add a row **as it surfaces** rather than
only fixing it locally — capturing it later is how lessons get lost.

Good candidates:

- **Gate/tooling that's documented but not runnable** from commit zero (lint, e2e, a11y scan,
  perf harness, CI that auto-fails before it's wired).
- **Example-code defaults** the scaffold should ship, so the right pattern is copied rather than
  retrofitted later as an "engineering-health" slice.
- **Doc/process friction** — a missing template section, a handoff gap, summary/link drift.

## Open items

| # | Priority | Kit improvement | Source | Recommendation |
| - | -------- | --------------- | ------ | -------------- |
| K1 | … | … | … | … |

## Notes for the kit pass

- Group related items; the highest-value cluster is usually a single theme. Note which items are
  already **validated** in-project (the proven artifact/shape to port) vs. still advice-only.
- **Port in reviewed clusters, not one big branch.** Group the open items by theme and land one
  cluster at a time, stopping for review between them — the same one-slice-per-session rule the
  project works under ([`00_WAYS_OF_WORKING.md`](00_WAYS_OF_WORKING.md) §9). Cross-references
  between clusters will dangle mid-pass; re-run the link check at each boundary.
- **Close the pass against item state, not an id range.** "K17–K33 done" is not the same claim as
  every row being ported: a row amended *after* its pass closes (a Part B written later) leaves no
  trace in the range header and will be silently skipped. Re-read each row's own annotations, and
  when an item grows a second part, give it its own id.
- **Apply each new convention to the kit itself in the same change.** The kit is the worked
  example and everything in it gets copied — a rule the templates and the kit's own `docs/` don't
  follow ships pre-broken into the next project, where the person who followed the template
  correctly is the one who gets the red gate.
- **Keep this file's own tables well-formed.** Rows appended after a `##` heading without a header
  row render as garbage, and no docs gate catches it — frontmatter and link checks say nothing
  about whether a table renders.
