# Colour (frontend-design)

Reference for section 5 of [SKILL.md](../SKILL.md). Apply these rules when choosing and checking the palette.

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
