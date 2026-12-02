# Material Design 3 (Android) rules

Condensed from ehmo/platform-design-skills `skills/android` (MIT). Check the live spec at https://m3.material.io when a value matters.

## Theme and color [CRITICAL]

- Dynamic color (Android 12+) is the default; ship a static fallback scheme.
- Never hardcode hex in components; reference theme color roles.
- Foreground uses the matching `on*` role for its background (`onPrimary` on `primary`).
- Large backgrounds use `surface` roles, never `primary`/`secondary`. `tertiary` is a sparing accent.
- Ship light and dark. Dark uses surface tonal roles, not pure `#000000`. Offer System / Light / Dark in settings.
- Brand colors: generate tonal palettes from a seed (Material Theme Builder); don't hand-pick tones.
- Note: the source lists `surfaceVariant`; current M3 adds `surfaceContainer*` tones (Lowest → Highest). Prefer those for containers and verify against the spec.

## Navigation [CRITICAL]

| Width class | 3–5 destinations | 5+ destinations |
| --- | --- | --- |
| Compact (<600dp) | Navigation bar | Modal drawer + bar |
| Medium (600–839dp) | Navigation rail | Modal drawer + rail |
| Expanded (840dp+) | Navigation rail | Permanent drawer |

- Navigation bar: 3–5 items, labels always shown, filled icon for selected and outlined for unselected.
- Predictive back: opt in; use `BackHandler` (Compose) or `OnBackInvokedCallback`; don't override `onBackPressed()`. Don't suppress the system back preview.
- Back moves through history; Up moves up the hierarchy. Intercept back with "are you sure?" only when there is unsaved input.
- Keep labels, selected state and back-stack context visible (recognition over recall).

## Layout [HIGH]

| Class | Columns | Margins | Gutters |
| --- | --- | --- | --- |
| Compact | 4 | 16dp | 8dp |
| Medium | 8 | 24dp | 16dp |
| Expanded | 12 | 24dp | 24dp |

- Decide layout with window size classes, never fixed pixel breakpoints. Support compact and expanded at minimum.
- Cap content width (~840dp) or use list-detail on large screens.
- Edge-to-edge (enforced on Android 15+): `enableEdgeToEdge()`, pad with `WindowInsets`; scroll content behind transparent bars.
- Foldables: keep critical content off the hinge; use the adaptive pane scaffolds.

## Typography [HIGH]

- Text in `sp`, never `dp`. Use `MaterialTheme.typography` roles.
- Body ≥12sp, labels ≥11sp. Test at 200% font scale with no clipping.
- Type scale (size/weight): display 57/45/36 (400); headline 32/28/24 (400); title 22 (400), 16 and 14 (500); body 16/14/12 (400); label 14/12/11 (500).

## Components [HIGH]

| Need | Use |
| --- | --- |
| Primary screen action | One FAB, bottom-end, `primaryContainer`; prefer extended FAB with label |
| Brief feedback | Snackbar (bottom, one action such as Undo, never critical info) |
| Critical decision | Dialog (concise title; only when it must interrupt) |
| Supplementary content | Bottom sheet with drag handle; scrollable if long |
| Filters / tags / suggestions | Filter / Input / Assist / Suggestion chips, in a row or flow |
| 2–5 exclusive options | Segmented button |
| Binary setting | Switch |

- Top app bar: small by default; medium/large for prominent titles; tie to scroll; 2–3 actions then overflow.
- Show waiting state immediately (inline change or progress).

## Accessibility [CRITICAL]

- Every interactive element has a `contentDescription` describing the action ("Add to favorites", not "Heart icon"); decorative = `null`.
- Group related parts into one TalkBack focus (`mergeDescendants`); expose swipe/long-press actions as custom actions.
- Touch targets ≥48×48dp; grow with padding, never shrink.
- Contrast ≥4.5:1 text, 3:1 large text (18sp+, or 14sp+ bold). Never color alone.
- Respect bold-text and high-contrast settings. Logical focus order; move focus sensibly after navigation or dialog close.
- Fully operable with TalkBack, Switch Access and a keyboard. Canvas-drawn views need a virtual accessibility tree (`ExploreByTouchHelper`).

## Gestures [MEDIUM]

- No interactive elements in system gesture insets (bottom ~20dp, side ~24dp); use `WindowInsets.systemGestures`.
- Every gesture action has a non-gesture alternative. Swipe-to-dismiss is undoable or confirmed.
- Ripple on tappables. Long press only for context menus/multi-select, never the sole path.

## Notifications, permissions, system [MEDIUM–HIGH]

- One channel per notification type; choose importance conservatively; every notification taps through to relevant content. Messaging: `MessagingStyle`, reply and mark-read actions.
- Permissions in context with a rationale; degrade gracefully on denial; request only what you use. Photo Picker instead of media permissions; coarse location unless precise is essential.
- Widgets: work right after placement, multiple sizes, dynamic color. 2–4 static app shortcuts. Verified App Links for public content. Rich share previews.

## Anti-patterns

Hardcoded hex · `dp` text · custom or icon-only bottom nav · dialog for non-critical info · more than one FAB · `onBackPressed()` override · targets <48dp · permissions at launch · pure-black dark theme · full-width content on tablets · blocking the UI on permission denial · hand-picked palettes.
