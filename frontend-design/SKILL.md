---
name: frontend-design
description: >-
  Use when building a new web UI or reshaping an existing one and the look is
  open: pick a deliberate visual direction (palette, type, layout, motion,
  copy) for this brief instead of templated defaults.
metadata:
  pattern: pipeline
  version: "1.0.0"
---
# Frontend design

Make deliberate visual choices that fit this brief and this subject. A distinctive point of view beats a safe template. The brief's own words always win.

Not for reviewing a diff or PR for interface regressions (use [interface-review](../interface-review/SKILL.md)), platform rule compliance (use [platform-design-rules](../platform-design-rules/SKILL.md)), a Fukasawa-lens critique (use [fukasawa-design-critique](../fukasawa-design-critique/SKILL.md)), or Canva designs (use the Canva skills).

Attribution: adapted from `frontend-design` by Anthropic, https://github.com/anthropics/skills/tree/main/skills/frontend-design (Apache-2.0, commit 41bbe19, 2026-09-03). Condensed and reworded; changes are ours.

## 1. Ground it in the subject

- If the brief does not say what the product is, propose one concrete subject, audience and primary job, and confirm before designing.
- Use what you know about the user's context and preferences as a hint.
- Take visual ideas from the subject's industry, materials and vernacular. A toy for 8–11-year-olds and an analyst dashboard should not look alike.
- Build with real content from the brief, not lorem ipsum.

## 2. Know the defaults you are avoiding

Generated UI clusters around a few looks. Each is fine when the brief asks for it; none is a choice when it shows up regardless of subject:

1. Warm cream background, high-contrast serif display, terracotta accent.
2. Near-black background with one acid-green or vermilion accent.
3. Broadsheet layout: hairline rules, zero radius, dense columns.
4. SaaS card kit: identical rounded cards, one radius everywhere, the same soft grey shadow, decorative gradient washes.
5. Template chrome: ALL-CAPS tracked eyebrow over every heading, `A · B · C` meta strings, `WORD — fragment` labels, tinted near-black for black, monospace for small labels, `→` on every link and button.

Typographic tells to avoid unless asked: one accented word in a headline, all-caps labels, labels above content that add nothing. Numbered markers (01 / 02 / 03) only when the content really is a sequence.

## 3. Plan, then check the plan, then build

1. **Plan** a compact token set:
   - Color: 4–6 named hex values.
   - Type: one or two families with roles; if two, make them clearly different. Set a real type scale with intentional weights and spacing.
   - Layout: a one-sentence concept plus an ASCII wireframe; state alignment (left, centered, justified).
   - Principles: what makes this page unlike its neighbours.
2. **Check** the plan against the brief. If a part is what you would produce for any similar page, revise it and say what changed and why.
3. **Build** from the revised plan. Watch CSS specificity: class and element selectors that cancel each other (often section padding and margins).

## 4. Design rules

- The hero opens with the most characteristic thing in the subject's world: headline, image, live demo or interaction. "Big number, small label, gradient accent" is the default; use it only if it is truly best.
- Typography carries personality. Treat display type as part of the design, not a neutral container.
- Body line length under ~80 characters. Serif body gets a little more line-height than sans.
- Structure is information. Borders, numbering, dividers and labels must encode something about the content.
- Ambient motion: one orchestrated moment (a load sequence or one reveal), not fade-up on every section and hover on every card. Motion that answers a user action is welcome when it shows what changed.

## 5. Restraint and quality floor

- Spend boldness in one place. Keep everything around it quiet. Before finishing, remove one accessory.
- Always ship: responsive to mobile, visible keyboard focus, reduced motion respected, readable contrast, a harmonious palette. Don't announce it.
- Critique while building. If a preview is available, look at the rendered page, not just the code.
- If you have a notes space, record what you tried so the next pass does something new.

## 6. Words are design content

- Write from the user's side: "notifications", not "webhook config". Plain and specific beats clever.
- Active voice. A button says what happens ("Save changes", not "Submit"). Keep one name through the flow: "Publish" leads to "Published".
- Errors say what went wrong and how to fix it. No apologies, no vagueness. An empty state invites the next action.
- Sentence case, plain verbs, no filler. Each piece of text does one job.

## Before you finish

| Check | Fix |
| --- | --- |
| Palette or layout matches one of the five defaults and the brief didn't ask | Revise that axis and say why |
| Two typefaces that look almost the same | Use one family, or make them clearly distinct |
| Numbered markers on non-sequential content | Remove them |
| Fade-up on every section | Keep one orchestrated moment |
| Placeholder or generic copy | Write real, user-side copy |
| No focus style, no reduced-motion path, breaks on mobile | Fix before handing over |
