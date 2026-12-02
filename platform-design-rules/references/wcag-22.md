# Web and WCAG 2.2 rules

Condensed from ehmo/platform-design-skills `skills/web` (MIT). The "WCAG 2.2 additions" section is ours, added because the source does not cover them; check https://www.w3.org/TR/WCAG22/ for exact wording.

## Accessibility [CRITICAL]

- Native elements first: `<button>` not `<div onclick>`, real `<a>`, landmarks (`header`, `nav`, `main`, `footer`). Add ARIA only where HTML can't.
- Every interactive element is keyboard-operable in DOM order; no positive `tabindex`.
- Never remove focus outlines without a visible replacement; use `:focus-visible`.
- Skip link to main content. One `h1`; headings in order with no skipped levels.
- Meaningful `alt` on informative images, `alt=""` on decorative ones.
- Contrast: 4.5:1 normal text, 3:1 large text (≥24px, or ≥18.66px bold), 3:1 for UI components and graphics (SC 1.4.11).
- Every input has a `<label>`; errors are specific, linked with `aria-describedby`, and identified in text.
- Announce dynamic updates with live regions (`polite` by default).
- Visible label text is contained in the accessible name (SC 2.5.3).
- Nothing flashes more than 3 times per second.

## WCAG 2.2 additions

| SC | Level | Rule |
| --- | --- | --- |
| 2.4.11 Focus Not Obscured (Minimum) | AA | Focused element is not fully hidden by sticky headers, footers or overlays |
| 2.4.13 Focus Appearance | AAA | Focus indicator ≥ a 2 CSS px perimeter with 3:1 change in contrast |
| 2.5.7 Dragging Movements | AA | Anything done by dragging also works with a single tap or click |
| 2.5.8 Target Size (Minimum) | AA | Targets ≥24×24 CSS px, or spaced so a 24px circle doesn't overlap a neighbour (44×44 is the AAA / platform norm) |
| 3.2.6 Consistent Help | A | Help links or contact appear in the same relative place across pages |
| 3.3.7 Redundant Entry | A | Don't make users re-enter info already given in the same process; prefill or offer to select it |
| 3.3.8 Accessible Authentication (Minimum) | AA | No memory or puzzle test to log in unless there's an alternative; allow paste and password managers |
| 4.1.1 Parsing | — | Removed in 2.2; don't cite it |

## Responsive [CRITICAL]

- Mobile-first; fluid sizing with `clamp()`/`min()`/`max()`; container queries for components; breakpoints where content breaks, not device names.
- No horizontal scroll at 320 CSS px (reflow, SC 1.4.10). Content usable at 200% zoom.
- Viewport meta present; never `user-scalable=no` or `maximum-scale=1`.
- Touch targets 44×44 px preferred (24×24 minimum at AA) with spacing.

## Forms [HIGH]

- Visible labels; placeholders are not labels. Group related controls with `fieldset`/`legend`.
- `autocomplete` on common fields; the right `type`/`inputmode` for mobile keyboards.
- Validate inline on blur, not on every keystroke; mark required fields in text, not color alone.
- Keep submit enabled; validate on submit and focus the first error. Put instructions next to the field.

## Typography [HIGH]

- Sizes in `rem`; body ≥16px. Line-height ~1.5 for body; line length 45–75 characters (`max-width: ~65ch`).
- Text survives user spacing overrides (SC 1.4.12). Use `tabular-nums` for aligned numbers, real quotes and dashes.

## Performance [HIGH]

- `loading="lazy"` below the fold; explicit `width`/`height` on images; preload critical fonts; `preconnect` key origins; code-split large bundles; virtualize long lists; avoid layout thrashing; `will-change` sparingly.
- Acknowledge waiting states immediately.

## Motion and theming [MEDIUM]

- Respect `prefers-reduced-motion`. Animate only `transform` and `opacity`. Motion must mean something; state changes also show in color, icon or text.
- Theme with CSS custom properties; `color-scheme` set; contrast holds in both modes; adaptive images for dark mode.
- `prefers-contrast: more` raises text and border contrast; forced colors use system color keywords.

## Navigation and interaction [MEDIUM]

- URL reflects state; back/forward work; scroll restored; current nav item marked (`aria-current`); breadcrumbs for deep hierarchies.
- Hover and focus parity; no hover-only disclosure (add `:focus-within` and click). Content shown on hover/focus is dismissable, hoverable and persistent (SC 1.4.13).

## Internationalization [MEDIUM]

- `lang` on `<html>`, `dir` where needed; logical properties (`margin-inline-start`); `Intl` for dates and numbers; no text in images; test RTL.

## PWA [MEDIUM]

- Manifest with `name`, `icons`, `start_url`, `display`; brand `theme_color`/`background_color`; service worker for offline; HTTPS.

## Anti-patterns

`<div onclick>` · `outline: none` with no replacement · placeholder as label · `tabindex` > 0 · `user-scalable=no` · px font sizes · animating `width`/`top`/`left` · disabled submit · color-only status · physical margins in RTL-capable UI · images without dimensions · hover-only menus.
