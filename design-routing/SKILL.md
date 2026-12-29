---
name: design-routing
description: >-
  Use first when a design ask arrives and the skill is unclear — routes to
  Fukasawa / Without Thought critique, web/app UI build, Apple HIG review,
  change review and platform rules, interior drawing from a floor plan, or
  likeness face sketching.
metadata:
  pattern: pipeline
  version: "1.1.3"
---
# Design skill routing

Use when a design ask arrives and the skill is unclear. Prefer one primary skill, then open it; do not blend several in one answer.

## Route

### Fukasawa / Without Thought

| Ask | Skill |
|-----|--------|
| First conversation for a new owner of the Fukasawa / Without Thought critique template | [fukasawa-getting-started](../fukasawa-getting-started/SKILL.md) |
| Before designing or redesigning an everyday object, UI control, furniture piece or room detail: observe unconscious behavior first | [without-thought-observation](../without-thought-observation/SKILL.md) |
| Review a product, screen, object, UX flow, furniture, packaging or brand design through the Fukasawa lens | [fukasawa-design-critique](../fukasawa-design-critique/SKILL.md) |
| Judge whether an object, tool, UI chrome or interior piece is Super Normal rather than quiet-as-style | [super-normal-check](../super-normal-check/SKILL.md) |

### UI build, review and platform rules

| Ask | Skill |
|-----|--------|
| Build or restyle a web UI with a deliberate, non-template visual direction | [frontend-design](../frontend-design/SKILL.md) |
| Review a layout (slide, poster, document, page, dashboard, screen, diagram) for scannability and visual order before hand-over | [layout-review](../layout-review/SKILL.md) |
| Quick check of any layout (slides, a page, a doc, a UI, a diagram) for proximity, alignment, repetition and contrast | [crap-check](../crap-check/SKILL.md) |
| Review a branch, PR or uncommitted change for interface regressions (asked for only) | [interface-review](../interface-review/SKILL.md) |
| Deep review of iOS, iPadOS or macOS UI against Apple's Human Interface Guidelines, including Liquid Glass, Apple Pay or iPhone Duo | [apple-design](../apple-design/SKILL.md) |
| Build or check UI against a condensed Apple HIG, Material Design 3 or WCAG 2.2 checklist | [platform-design-rules](../platform-design-rules/SKILL.md) |

### Interior / floor plan

| Ask | Skill |
|-----|--------|
| Check a residential floor plan (or each revision) for function, flow, proportion, storage, daylight, code and quiet details | [floor-plan-review](../floor-plan-review/SKILL.md) |
| Turn a floor plan into an accurate eye-level interior perspective (view, station point, eye height, lens, line base) | [plan-to-interior-view](../plan-to-interior-view/SKILL.md) |
| Construct or check a frontal (1-point) interior view by hand or over a computed base | [one-point-interior-perspective](../one-point-interior-perspective/SKILL.md) |

### Likeness

| Ask | Skill |
|-----|--------|
| Draw a real person's face from photos until likeness passes | likeness-face-sketch (the `likeness-face-sketch` skill, if installed) |

## Defaults

- Language: follow the user's language.
- Never invent facts, figures or sources — mark unknowns.
