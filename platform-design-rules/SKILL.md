---
name: platform-design-rules
description: >-
  Use when building or checking UI against a platform's own rules: Apple HIG
  (iOS, iPadOS, macOS, watchOS, visionOS, tvOS), Material Design 3 (Android),
  or web WCAG 2.2. Load only the one platform reference you need.
metadata:
  pattern: rule
  version: "1.0.0"
---
# Platform design rules

An index to condensed platform rules. Pick the platform, open its one reference file, apply or check the rules, and cite the rule area in findings.

Not for picking a visual direction (use [frontend-design](../frontend-design/SKILL.md)), reviewing what a diff or PR changed (use [interface-review](../interface-review/SKILL.md), which uses these files as its rule source), a Fukasawa-lens critique (use [fukasawa-design-critique](../fukasawa-design-critique/SKILL.md)), or Canva designs (use the Canva skills).

Attribution: condensed from Platform Design Skills by ehmo, https://github.com/ehmo/platform-design-skills (MIT, commit eeb5d15, 2026-03-19), which distils Apple HIG, Material Design 3 and WCAG 2.2. Reworded and shortened; WCAG 2.2 additions are ours.

## Pick the reference

| Target | Open | Section |
| --- | --- | --- |
| iPhone (SwiftUI/UIKit) | [references/apple-hig.md](references/apple-hig.md) | All Apple + iOS |
| iPad | apple-hig.md | All Apple + iOS + iPadOS |
| Mac (SwiftUI/AppKit/Catalyst) | apple-hig.md | All Apple + macOS |
| Apple Watch | apple-hig.md | All Apple + watchOS |
| Vision Pro | apple-hig.md | All Apple + visionOS |
| Apple TV | apple-hig.md | All Apple + tvOS |
| Android (Compose/Views) | [references/material-3.md](references/material-3.md) | All |
| Web, any framework | [references/wcag-22.md](references/wcag-22.md) | All |
| Cross-platform app (Flutter, React Native) | Each target platform's file | Follow each platform's own nav and controls |

Read one file per platform. Don't load all three for a single-platform task.

## How hard to press

- Rules marked CRITICAL (layout/safe areas, navigation, accessibility) and any contrast, target-size, keyboard or label failure are blocking.
- Platform conventions (nav pattern, control placement) are strong defaults. Break one only when the brief asks, and say so.
- Values in the references are the source's distillation. When a number decides a ship/no-ship call, confirm it against the official guideline and say you did.
- The project's own design system wins on taste, never on an accessibility rule.

## Building

1. Name the platform(s) and framework.
2. Use native components and system tokens first (system colors, text styles, theme roles).
3. Apply the reference's rules while building; finish with its anti-patterns list.

## Checking

1. State the scope (screens, flows, platform).
2. Walk the reference section by section. For each failure: `path:line` or screen, rule area, what's wrong, the fix in the project's own framework.
3. Group one root cause into one finding. Rank blocking first.
4. Mark anything you could not render or test as **Not verified**.

## Shared numbers (quick look)

| Rule | Apple | Android | Web |
| --- | --- | --- | --- |
| Min touch target | 44pt (visionOS 60pt) | 48dp | 24px AA, 44px preferred |
| Text contrast | 4.5:1 / 3:1 large | 4.5:1 / 3:1 large | 4.5:1 / 3:1 large; UI parts 3:1 |
| Text scaling | Dynamic Type | `sp`, test 200% | `rem`, 200% zoom, reflow at 320px |
| Reduced motion | Reduce Motion | Remove animations setting | `prefers-reduced-motion` |
