---
name: layout-review
description: >-
  Use when reviewing a layout (slides, posters, documents, web pages,
  dashboards, app screens, diagrams) for scannability and visual order before
  handing it over.
metadata:
  pattern: reviewer
  version: "1.0.0"
---
# Layout review

Review a layout for scannability and visual order before it is handed over. Review first and propose the smallest fixes; do not restyle.

Not for building or restyling a web UI (frontend-design), reviewing what a code change did to an interface (interface-review), or platform rule compliance (platform-design-rules).

## Inputs

- The layout as rendered: a screenshot, export or image. Review the rendered result, not the source alone.
- Where it will be seen (screen size, print, phone) and what the reader should find first, if known.

## Step 1: CRAP diagnostic, in this order

1. **Proximity.** Related things are grouped, and unrelated things are separated. The gap within a group is smaller than the gap between groups.
2. **Alignment.** Every element sits on a shared axis. Flag mixed alignments, such as a centred heading over left-aligned body text with no reason.
3. **Repetition.** Sizes, weights, colours, line weights, corner radii and spacing repeat consistently. Nested corner radii stay in proportion: an inner radius is about the outer radius minus the padding between them.
4. **Contrast.** Things that differ, differ decisively in size, weight, colour or space. Each view has one focal point.

## Step 2: Secondary checks

- **Colour restraint.** The base is neutral. Semantic colour appears only on a few status marks or key icons.
- **Type discipline.** Few sizes and weights, used the same way for the same role. Labels and captions stay readable at the size the layout is seen.
- **Legibility contrast.** Text and meaningful marks stand out clearly from their background.

## Step 3: Data UIs and dashboards only

- Gaps between neighbouring modules, cards and menu items are even, and nothing is cut off by an edge. Left and right fields at the bottom of a card line up.
- A key figure card has at most two or three numbers competing for attention. A change is shown as a small badge, and a trend as a small chart.
- Navigation shows parent and child clearly, through indentation or a connecting line.
- No internal ids, row keys, debug labels or placeholder text appear in user-facing output.
- Capitalisation is consistent, either sentence case or title case.
- No stray machine-style punctuation, such as a long dash left in a subtitle.

## Output

1. One sentence: the verdict, naming the biggest scannability issue.
2. A table with one row per failed check: `Check | Problem | Smallest fix`.
3. Do not restyle, and do not add effects such as animation, gradients or dark mode, before the checks above are clean.
4. List narrow-screen layout and colour-contrast testing as separate checks, and say whether each was run.

## Done

Every check passes, or is listed with its smallest fix. The verdict sentence and the table are handed back with the layout.

## History

- 1.0.0: first version.
