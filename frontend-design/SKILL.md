---
name: frontend-design
description: >-
  Use when building a new web UI or reshaping an existing one and the look is
  open: pick a deliberate visual direction (palette, type, layout, motion,
  copy) for this brief instead of templated defaults.
metadata:
  pattern: pipeline
  version: "1.3.0"
---
# Frontend design

For an existing dashboard or app screen, go to [Redesigning an existing dashboard or app screen](#redesigning-an-existing-dashboard-or-app-screen).

Make deliberate visual choices that fit this brief and this subject. A distinctive point of view beats a safe template. The brief's own words always win.

Not for reviewing a diff or PR for interface regressions (use [interface-review](../interface-review/SKILL.md)), platform rule compliance (use [platform-design-rules](../platform-design-rules/SKILL.md)), a Fukasawa-lens critique (use [fukasawa-design-critique](../fukasawa-design-critique/SKILL.md)), or Canva designs (use the Canva skills).

Attribution: adapted from `frontend-design` by Anthropic, https://github.com/anthropics/skills/tree/main/skills/frontend-design (Apache-2.0, commit 41bbe19, 2026-09-03). Condensed and reworded; changes are ours.

Parts adapted from Google Gemini's gemini-frontend-design (Apache-2.0), https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design

## 1. Ground it in the subject

- If the brief does not say what the product is, propose one concrete subject, audience and primary job, and confirm before designing.
- Use what you know about the user's context and preferences as a hint.
- Take visual ideas from the subject's industry, materials and vernacular. A toy for 8–11-year-olds and an analyst dashboard should not look alike.
- Build with real content from the brief, not lorem ipsum.

## 2. Know the defaults you are avoiding

- Before building, check the plan against [references/defaults.md](references/defaults.md) and revise any axis that is a default the brief didn't ask for.

## 3. Plan, then check the plan, then build

1. **Plan** a compact token set:
   - Color: 4–6 named hex values. On a fresh build, make them theme tokens (CSS custom properties or the framework's theme block) for the page background, a secondary surface, primary text, muted text at AA contrast (4.5:1) and one accent. In an existing codebase, use its tokens.
   - Type: one or two families with roles; if two, make them clearly different. Set a real type scale with intentional weights and spacing.
   - Layout: a one-sentence concept plus an ASCII wireframe; state alignment (left, centered, justified).
   - Principles: what makes this page unlike its neighbours.
2. **Check** the plan against the brief. If a part is what you would produce for any similar page, revise it and say what changed and why.
3. **Build** from the revised plan. Watch CSS specificity: class and element selectors that cancel each other (often section padding and margins).

## 4. Design rules

- The hero opens with the most characteristic thing in the subject's world: headline, image, live demo or interaction. "Big number, small label, gradient accent" is the default; use it only if it is truly best.
- Typography carries personality. Treat display type as part of the design, not a neutral container.
- Match the typefaces to the subject. Don't default every creative or consumer brief to a display serif plus a generic sans; a geometric, neo-grotesk or expressive sans can be the better display face.
- At most two font families. Don't add a third monospace family for prices, timers or counts: set `font-variant-numeric: tabular-nums` on the body font, unless the product is a code, documentation or terminal tool.
- At most three font sizes across the body of the page. Tell subheadings, buttons and labels apart by weight, family and text color, not by in-between sizes. Allow a fourth step only when the brief asks for a dense dashboard or data table. The hero headline and the nav wordmark don't count toward the three; keep anything above the fold at 13px (0.8125rem) or larger.
- Set every body paragraph and body list at the same size. No oversized lead paragraph, no lists shrunk to caption size.
- Body line length under ~80 characters. Serif body gets a little more line-height than sans.
- Navigation: keep desktop navigation on one compact line, and make the wordmark noticeably stronger (larger or bolder) than the links. On hero-led pages, run the hero to the top edge behind a borderless header. If the header stays fixed, give it a clean divider or surface change once the page scrolls.
- Opening screen: content and workspace formats (news fronts, blogs, dashboards, docs, search or directory indexes, tools, resumes) open straight into their content, not behind a full-screen marketing hero. When the page earns a hero, avoid the 50/50 split template (headline, paragraph, button and stat row on one side, media box on the other). Give the hero at most one or two short lines of supporting copy (about 25 words) and one primary action, with no KPI or spec strip along its bottom.
- If hero type animates in, it must be visible and legible at rest, never stuck at `opacity: 0`.
- Carry the opening screen's ambition all the way to the footer. Vary the pacing below the fold instead of dropping into generic three-column card rows.
- Structure is information. Borders, numbering, dividers and labels must encode something about the content.
- Ambient motion: one orchestrated moment (a load sequence or one reveal), not fade-up on every section and hover on every card. Motion that answers a user action is welcome when it shows what changed.
- Imagery: skip decorative photos in dense workspaces where they compete with controls. Where an image earns its place, give each item its own visual, keep lighting and palette consistent across the set, and match the image's aspect ratio to its container. Use project assets, custom inline SVG, CSS or canvas art, or user-supplied files; never guess external image URLs or hard-code machine-local paths. Leave clean negative space or clear figure-ground separation where type sits over an image, so it reaches AA contrast without a muddy full-screen scrim.
- Keep interactive transitions brisk (about 140–240ms, ease-out) and animate `transform`, `opacity` or `clip-path`. Skip idle looping motion such as bobbing. Keep scrolling native on tools, feeds and data views.

## 5. Color

- Colour: follow [references/color.md](references/color.md); keep most of the palette muted and check hierarchy in greyscale.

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

## Defaults (override when the brief says otherwise)

These are taste defaults. The brief or the user can override any of them.

- No em-dashes or spaced en-dashes in copy you generate. Keep user-supplied text verbatim.
- No `<br><em>` italic splits in headlines; keep headlines whole.
- Headings lead with a benefit, not a raw number or spec ("Instant local search", not "256 GB Index Tier").

## Before you finish

| Check | Fix |
| --- | --- |
| Palette or layout matches one of the five defaults and the brief didn't ask | Revise that axis and say why |
| Two typefaces that look almost the same | Use one family, or make them clearly distinct |
| Numbered markers on non-sequential content | Remove them |
| Fade-up on every section | Keep one orchestrated moment |
| Placeholder or generic copy | Write real, user-side copy |
| No focus style, no reduced-motion path, breaks on mobile | Fix before handing over |
| Eyebrow or kicker label above a heading; decorative chip, badge or category tag; decorative 01/02 or Roman heading prefix; fake LIVE dot, SCROLL cue or rotated edge text | Remove it; start the section with the heading, and number only real sequences |
| More than one primary call to action in a section; a row of bordered buttons for choosing a mode, filter or size | Keep one primary action; use a segmented control, tabs, radios or a select for choices |
| Cards nested inside cards | Group with whitespace, a thin divider or a surface tint instead |
| `transition: all` | Name the properties that change (`transform`, `opacity`, `clip-path`) |
| More than two font families, or more than three body sizes | Cut back; use `tabular-nums` and weight or color instead |
| Desktop nav wraps, or the wordmark is weaker than the links | Put nav on one line and strengthen the wordmark |
| Content or workspace page opens behind a marketing hero | Open straight into the content |
| Taste default broken (dash, italic headline split, spec-led heading) and the brief didn't ask | Fix it, or say which brief line overrides it |

### Render check

1. Serve the page locally so web fonts and assets load.
2. Take screenshots at desktop size, of the first screen and of the sections below it, and at a 390×844 phone size.
3. Look at the screenshots, not just the code. Check for a single-line desktop nav, a clean scrolled header, no collisions, no horizontal overflow and no clipped words, with the type hierarchy held to the footer.
4. Fix everything you find in one pass, then re-check.
5. Before hand-over, run layout-review on the rendered screenshots and fix what it lists.

## Redesigning an existing dashboard or app screen

Use this when the user wants an existing dashboard or app screen (code or screenshot) to look clearer and more polished while keeping its content and behaviour. Use the product's own design system or tokens throughout. Follow these steps in place of sections 1–3; where a general rule elsewhere in this skill would change or remove content, the inventory below wins.

Method adapted from unslop-dashboard by Yasir Ahmad Noori (MIT), https://github.com/yasirnoori/unslop-dashboard.

1. **Take inventory.** Before changing anything, list every label, number, date, status, nav item, action and chart. This list is the contract: keep every item with the same value, and keep the behaviour (links, handlers, form fields, states, routes and test ids). Never invent metrics, trends, people or features; remove an empty slot. Remove only empty or duplicated content, and note every cut for the report. From a screenshot, mark unreadable text instead of guessing.
2. **Name what's wrong.** Note which of these apply: no shared spacing scale; everything boxed so nothing leads; weak key numbers; same-weight colour; repeated or internal text; generic icons that carry no meaning; decorative charts; clipped or overflowing text; too many equal-weight actions.
3. **Fix one layer at a time, in this order.** Colour can't save bad spacing, and good type looks wrong in a broken layout.
   - **Spacing:** use one spacing scale. Keep related items closer than unrelated ones, align edges, and drop boxes that don't express structure.
   - **Colour:** give the screen one primary action and make other actions quieter. Use semantic colour for status, always with the status word too.
   - **Icons:** use one consistent icon set. Keep only icons whose meaning fits their label.
   - **Type:** make a clear size jump between key numbers and their labels. Use tabular numbers where values align.
   - **Charts and details:** choose the smallest chart that answers the question and draw it only from real values. Highlight what matters.
4. **Build** in the user's stack and existing files. Restyle existing components instead of replacing them. Make the screen responsive down to narrow screens by rearranging the layout without hiding navigation.
5. **Check** the rendered result on wide and narrow screens:
   - Every inventory item is present with the same value, apart from reported cuts, and behaviour is unchanged.
   - Nothing is clipped, overlapping or overflowing.
   - Every gap is on the scale, and one primary action is visible.
   - In a squint test, the numbers lead.
   - Text contrast is at least 4.5:1, status is never shown by colour alone, and keyboard focus is visible.

   Fix what fails, then run [layout-review](../layout-review/SKILL.md) on the rendered result.
6. **Report** the redesign, 3–5 before/after lines with a reason for each, and anything removed or anything in the source that looks like a mistake. Point out suspected mistakes; don't silently fix the user's data.

**Done** when every check passes, layout-review findings are resolved or reported, and the report is delivered.

## History
- 1.3.0 (2027-01-01): add a method for redesigning an existing dashboard or app screen: inventory contract, diagnosis, ordered layers, build, checks and report (owner card t620s2953).
- 1.2.0 (2026-12-09): fold in type limits, navigation, the dark-slate neon-purple default with alternative palette directions, fresh-build theme tokens, opening-screen fit, imagery, hygiene checks, taste Defaults (override when the brief says otherwise) and a render check; add matching rows to Before you finish. Parts adapted from Google Gemini's gemini-frontend-design (Apache-2.0). Owner card t504s2173.
- 1.1.0 (2026-12-09): add section 5, Color: muted palette, greyscale test, one brand color with neutrals, 60/30/10, 50–900 scale, role-named tokens, one clickable color, states, dark mode, 4.5:1 contrast, color never the only signal, tinted greys and shadows, plus a cheatsheet. Source: Isaac (@isaacdsign), "Color for Designers". Owner ask t503u.
- 1.2.1: method-only pass: section 2 defaults and section 5 colour rules moved to references/ with one-line pointers; render check adds a layout-review pointer before hand-over (owner card t602s2864).
