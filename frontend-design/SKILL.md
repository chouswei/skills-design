---
name: frontend-design
description: >-
  Use when building a new web UI or reshaping an existing one and the look is
  open: pick a deliberate visual direction (palette, type, layout, motion,
  copy) for this brief instead of templated defaults.
metadata:
  pattern: pipeline
  version: "1.1.0"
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

## 5. Color

Color source: Isaac (@isaacdsign), "Color for Designers", https://x.com/isaacdsign/status/2130374365435060500. Rules reworded.

- Keep most of the palette muted. Save the bright colors for the few places that need attention, such as the primary button.
- Run a greyscale test: turn the design grey, and the hierarchy should still read. If it doesn't, fix lightness before you fix hue.
- Use one brand color and lots of neutrals.
- Split the palette about 60/30/10: dominant (usually the background or neutral), secondary, and accent.
- Build one 10-step scale (50–900) from the brand color. Pick every shade from that scale instead of inventing new ones. One way to make the steps is to lay the color over black at falling opacity and sample each step.
- Name tokens by role (`text-secondary`, `error`), not by look (`grey-500`, `red`). Keep red and green for error and success.
- Use one color for everything clickable, so links and buttons read as interactive.
- Design every state: default, hover, pressed, focus and disabled. Make each state one step up or down the scale from the default.
- Dark mode is not an inversion. Use dark greys instead of pure black, lift raised surfaces with lighter greys, and desaturate bright colors.
- Give body text at least 4.5:1 contrast against its background.
- Never let color be the only signal. Pair it with an icon or text, and label charts directly.
- Perceived lightness changes with hue: yellow looks brighter than blue at the same scale step. Check each step by eye.
- Tint greys toward the brand hue so neutrals feel part of the palette.
- Judge colors in place, on the real surface next to their neighbours, not as lone swatches.
- Tint shadows toward the palette instead of using pure black.

### Color cheatsheet

| Check | Pass |
| --- | --- |
| Mute and accent | Most colors muted; bright only where attention is needed |
| Greyscale test | Hierarchy survives without hue |
| Palette | One brand color, lots of neutrals, 60/30/10 split |
| Scale | Every shade from one 50–900 scale |
| Tokens | Named by role; red and green only for error and success |
| Clickable | One color for all interactive elements |
| States | Default, hover, pressed, focus, disabled, one step apart |
| Dark mode | Dark greys, lighter raised surfaces, desaturated brights |
| Contrast | Body text ≥ 4.5:1 |
| Not color alone | Icon or text alongside; charts labeled |
| Tints | Greys and shadows tinted, never pure black |

## 6. Restraint and quality floor

- Spend boldness in one place. Keep everything around it quiet. Before finishing, remove one accessory.
- Always ship: responsive to mobile, visible keyboard focus, reduced motion respected, readable contrast, a harmonious palette. Don't announce it.
- Critique while building. If a preview is available, look at the rendered page, not just the code.
- If you have a notes space, record what you tried so the next pass does something new.

## 7. Words are design content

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

## History
- 1.1.0 (2026-12-09): add section 5, Color: muted palette, greyscale test, one brand color with neutrals, 60/30/10, 50–900 scale, role-named tokens, one clickable color, states, dark mode, 4.5:1 contrast, color never the only signal, tinted greys and shadows, plus a cheatsheet. Source: Isaac (@isaacdsign), "Color for Designers". Owner ask t503u.
