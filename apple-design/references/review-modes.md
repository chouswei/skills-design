# Specialized review modes (apple-design)

Reference for [SKILL.md](../SKILL.md).

## Specialized review modes

- **App icon.** `app-icons`, `icons`. Layered composition, clear edges, centered content,
  filled overlapping shapes, no text unless essential, no UI replicas, dark and tinted variants
  built from the light icon.
- **Accessibility audit.** `accessibility`, `voiceover`, `typography`, `color`,
  `motion`. Walk every item in Lens 1, then screen reader order and labels, keyboard-only
  paths, Switch Control, captions, and haptic or visual doubles for audio cues.
- **Dark mode.** `dark-mode`, `color`, `materials`. Semantic colors, softened whites,
  both appearances tested, icons and images checked, no app-level appearance toggle.
- **Liquid Glass.** `references/liquid-glass.md`, `materials`, `color`, then the component pages in
  play. Use the checklist in the curated guide, and `references/code-audit.md` when you have the
  code. Trigger on "Liquid Glass", "glassmorphism", "frosted", "blur", or any translucent bar.
- **Apple Pay.** `apple-pay`, `buttons`, and `references/code-audit.md`. Any Apple Pay
  button not drawn by Apple's API, any mark not Apple's unaltered artwork, the Apple logo standing
  in for the word Apple, or a text-only Apple Pay option beside logos is Critical: App Store Review
  Guideline 4.9 rejects it. Include web checkouts the app opens.
- **Code audit.** When given source code or a repository, follow `references/code-audit.md`:
  search, read each match, and cite `path:line` beside the guideline. It covers Apple Pay,
  Liquid Glass, and iPhone Duo in code; the lenses above still apply to the rest.
- **Navigation structure.** `tab-bars`, `sidebars`, `split-views`, `toolbars`,
  `searching`, `layout`. Map the hierarchy, count tabs and levels, check that every section
  is reachable, that the current location is always visible, and that tablet, desktop, and iPhone
  Duo widths convert sensibly.
- **iPhone Duo.** `designing-for-iphone-duo`, `split-views`, `toolbars`, `tab-bars`.
  Walk the outer display, the inner display, a partial fold, and Split View through every rule on
  the page, starting with fixed widths where size classes belong, functions that differ between
  displays, bars pulled off the system's default placement, and essential content under a camera
  or across the fold. Apple's automatic adaptations cover standard components; custom ones,
  including bars and dialogs drawn by Flutter or in JavaScript, adapt only through the framework
  or your code. With the code in hand, run the iPhone Duo table in `references/code-audit.md`.
- **Onboarding and permissions.** `onboarding`, `launching`, `managing-accounts`,
  `privacy`. Launch instantly, teach through use, delay sign-in, ask for permission in context
  with an honest purpose string, never advertise on launch.
- **Forms and data entry.** `entering-data`, `text-fields`, `pickers`, `toggles`,
  `virtual-keyboards`, `keyboards`. Right keyboard type, hints in fields, dynamic
  validation, sensible tab order, choices over typing.
- **Generative AI UX.** `generative-ai`, `machine-learning`. Disclosure, expectations,
  control, refine and revert, hallucination awareness, permission before irreversible actions,
  a graceful experience when the feature is off.
- **Widgets and Live Activities.** `widgets`, `live-activities`, `notifications`.
  Glanceable content that is not just a launcher, every rendering mode and appearance (full-color,
  accented, vibrant; light, dark, clear, tinted), a removable background for StandBy, CarPlay, and
  Apple HomeView, and every Live Activity presentation, with compact and minimal views that fit a
  28 pt circle when the Dynamic Island is limited in width, as on iPhone in landscape.
- **Retro or heritage-inspired design.** `references/heritage.md`, `branding`, then the
  always-load set. Trigger on "retro Mac", "classic Mac OS", "System 7", "Platinum", "Aqua",
  "skeuomorphic", "NeXTSTEP", or "old iOS look". The era is the brand layer; navigation,
  controls, and the accessibility floor stay current. Flag any superseded pattern from the
  guide's table that the design copies by accident rather than by intent.
- **Component check.** Any single component: load its page and review against its best practices
  and platform sections.
