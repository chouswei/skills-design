# Apple HIG rules (iOS, iPadOS, macOS, watchOS, visionOS, tvOS)

Condensed from ehmo/platform-design-skills `skills/{ios,ipados,macos,watchos,visionos,tvos}` (MIT), which distils Apple's Human Interface Guidelines. Check https://developer.apple.com/design/human-interface-guidelines when a value matters. Read "All Apple platforms" plus your platform's section only.

## All Apple platforms

- Use semantic system colors and text styles; support Light and Dark (Dark designed, not inverted); one accent color for interactive elements.
- Dynamic Type up to accessibility sizes; layouts reflow, essential text never truncates.
- Contrast 4.5:1 text, 3:1 large text; never color alone.
- VoiceOver labels on every icon-only and custom control (no raw SF Symbol names); logical reading order.
- Respect Bold Text, Reduce Motion (drop decorative animation), Increase Contrast, Reduce Transparency.
- Every gesture has a visible alternative (button or menu item).
- Permissions in context with an explanation first; app usable without an account for basics; if any third-party sign-in, also offer Sign in with Apple; respect App Tracking Transparency denial.
- Destructive actions use the destructive role and confirm or undo.

## iOS (iPhone)

- Touch targets ≥44×44pt; list rows ≥44pt; text ≥11pt; spacing on an 8pt grid.
- Respect safe areas (status bar, Dynamic Island, home indicator); don't `ignoresSafeArea()` on content.
- Primary actions in the thumb zone; layout works from SE to Pro Max.
- Navigation: tab bar for 3–5 top-level sections, kept visible while drilling in, state kept per tab; `NavigationStack` with large titles on root views; edge-swipe back always works. Avoid hamburger menus.
- Sheets for self-contained tasks, always dismissable, never stacked. Alerts only for critical decisions (2 buttons preferred, max 3). Context menus duplicate actions found elsewhere.
- Pickers: segmented for 2–5 options; toggles right-aligned in rows; `searchable` with suggestions.
- Skeletons or inline progress, never full-screen blocking spinners. Launch screen mirrors the first screen (no logo splash). Onboarding ≤3 skippable pages.
- System: widgets for glanceable data, App Shortcuts, Spotlight indexing, share sheet, Live Activities for time-bound events, save state on interruption.

## iPadOS

- Redesign for the canvas; never stretch the iPhone layout. Adapt with size classes; no hardcoded model dimensions.
- Support Split View (1/3, 1/2, 2/3), Slide Over, Stage Manager free resizing, multiple windows, both orientations. Never opt out of multitasking.
- Regular width: sidebar (tab bar converts; `.sidebarAdaptable`), toolbar items at top, detail placeholder when nothing is selected, three columns where useful. Compact width: tab bar.
- Pointer: hover effect on every interactive element, right-click context menus, adaptive cursor, click-drag reordering.
- Keyboard: ⌘ shortcuts for major actions (shown in the ⌘-hold overlay), Tab through fields, arrows in lists/grids, Return for default action; never claim system shortcuts.
- Pencil: Scribble in all text fields; pressure/tilt in drawing apps. Drag and drop in and out, multi-item, with feedback. External display shows extended content and handles disconnect.
- Popovers anchor to their source; don't turn them into full-screen sheets.

## macOS

- Complete menu bar (App menu with About, Settings, Hide, Quit; standard menus); items enable/disable live; every action has a shortcut; context menus everywhere.
- Windows: freely resizable with sensible minimums, full screen and Split View, multiple windows (⌘N), position/size persist, standard traffic lights and title bar (no custom chrome), document title and edited state.
- Toolbar with common actions, user-customizable, with search. Collapsible sidebar (source-list style) for multi-section apps.
- Keyboard: full navigation (Tab, arrows, Return, Esc), ⌘Z for every modifying action, Space for Quick Look, Delete removes selection, no traps.
- Pointer: hover states, drag and drop, ⌘-click multi-select, correct cursors. Controls compact (22–28pt), not touch-sized.
- Notifications only for important events; suppression option for recurring alerts; no modal alerts for routine work. Popovers anchored, Esc dismisses.
- Avoid: hamburger menus, bottom tab bars, FABs, a sheet for every action, single fixed-size window.

## watchOS

- Understandable in ~2 seconds; key info above the fold; interactions under ~5 seconds; body text ≥16pt.
- Digital Crown scrolls content; pickers give haptic detents; don't fight system Crown behaviour.
- Primary action within one tap of launch; hierarchy ≤3 levels; back on every pushed view; `TabView` for top-level sections.
- Complications: several families, tinted and full-color, timeline updates, tap opens relevant context.
- Always On: hide sensitive data, reduce complexity, update ≤ once per minute, no layout shift between states.
- Workouts: large high-contrast metrics, milestone haptics, auto-pause. Notifications: meaningful Short Look, actions in Long Look, haptics matched to urgency, low frequency.

## visionOS

- Content centered in the forward field, windows at ~1–2 m, nothing behind the user or closer than ~0.5 m; world-anchored, never head-locked; multiple windows in an arc.
- Look-and-pinch for everything; targets ≥60pt; hover highlight on every interactive element; direct touch for near objects; no sustained arm raising; simple custom gestures.
- Never use gaze for content or analytics, only system targeting.
- Windows use system glass, standard window bar and close; tab bar as leading ornament, toolbar as bottom ornament; ornaments extend outward.
- Volumes look right from every angle. Immersive spaces: start in the Shared Space, raise immersion gradually, always offer an exit, keep passthrough where safety needs it, assume nothing about room size.
- Accessibility: fully usable by head pointer or Switch Control, not only eyes and hands; label 3D entities.

## tvOS

- Focus engine: distinct focus state on every element, predictable movement, no traps, focus guides across gaps, parallax on cards, default focus per screen, focus memory on back.
- Siri Remote: Menu/Back works everywhere, Play/Pause global, no complex gestures, immediate click feedback, dictation for text.
- 10-foot UI: body ≥29pt, medium weight minimum (no thin fonts or hairlines), concise text, generous TV-safe margins, cards ~250×150pt minimum.
- Tab bar at top, labelled, 3–7 tabs, selection persists. Top Shelf with dynamic, deep-linked content.
- Media: standard transport controls, touch scrubbing, subtitles and audio tracks, resume position.
- Avoid mobile patterns: bottom tabs, pull-to-refresh, toasts, thin scrollbars (use content peek), pinch-zoom, long forms (offload to iPhone).
