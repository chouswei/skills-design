---
name: crap-check
description: Use for a quick check of any layout, such as slides, a page, a doc, a UI or a diagram, against proximity, alignment, repetition and contrast.
metadata:
  pattern: reviewer
  version: "1.0.0"
---
## Checks, in this order

1. **Proximity.** Related things are grouped and unrelated things are separated; the gap within a group is smaller than the gap between groups.
2. **Alignment.** Every element sits on a shared axis; flag mixed alignments with no reason.
3. **Repetition.** Sizes, weights, colours, line weights, corner radii and spacing repeat consistently; nested corner radii stay in proportion.
4. **Contrast.** Things that differ, differ decisively in size, weight, colour or space; each view has one focal point.

## Output

One line per failed check: the problem and the smallest fix.

## Done

All four checks pass, or each failure is listed.

## History

- 1.0.0: first version.
