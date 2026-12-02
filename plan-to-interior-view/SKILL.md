---
name: plan-to-interior-view
description: >-
  Use when turning a floor plan into an accurate eye-level interior perspective: choose view (1- vs 2-point), station point, eye height and lens, compute the line base in Python/SVG or Blender, then finish as a hand-style sketch or as a structural reference for image generation, with a brief checklist.
metadata:
  pattern: pipeline
  version: "1.1"
---
# Plan to interior view

Compute an exact line base from the plan with code, then finish it by hand or use it to guide an image model. The geometry comes from the plan; the artistry is the view and the finish.

## 1. Brief and plan
1. List what the view must show (room, features, mood) and the output (sketch or image-model reference, aspect ratio).
2. Read scale, wall lengths, openings and furniture footprints; heights from a section if any.
3. Missing heights: ceiling 2.5–2.7 m, door head 2.05 m, sill 0.85 m, worktop 0.90 m. Record every assumption.
4. Check scale once: one dimension string in pixels must agree with the scale bar.

## 2. Digitise
Metres; origin at the front-left corner; x along the wall you face, y into the room, z up (rotate the plan so the faced wall is the back wall). Everything is an axis-aligned block `(x0,y0,z0,x1,y1,z1)`; openings are rectangles on walls. Keep the list in one data file.

## 3. Choose the view
- **1-point (frontal):** most space; living/dining, open plans, halls. Two opposite views cover a rectangular room. Hand construction: one-point-interior-perspective.
- **2-point, yaw ~20–45°:** one dominant object or a small room; focal object on a thirds point; VPs at least a sheet-diagonal apart.
- Rotated furniture gets its own VP pair on the same horizon. Elevated/3-point only for tiny rooms or deliberate drama; default is a level camera.

## 4. Station point, eye height, lens
1. Eye 1.6 m standing (1.5–1.7), 1.1–1.2 m seated, ~2 m+ for an elevated small-room view.
2. HFOV = `2·atan(18/focal_mm)`: 35 mm ≈ 54°, 28 ≈ 66°, 24 ≈ 74°, 20 ≈ 84°. Use 24–28 mm; wider than ~20 mm stretches the foreground.
3. Distance to fit back wall W: `W / (2·tan(φ/2))` (3.5 m at 66° ≈ 2.7 m).
4. Room too shallow: cutaway (station point behind the front wall, wall left out), never a wider lens.
5. 1-point VP at the eye's x; centred is calm, a third in is dynamic. Move horizon/VP with lens shift, never tilt.
6. Avoid the eye aligning with a corner or edge, and a doorway or column right in front.

## 5. Line base
- **Python → SVG** (exact pinhole, no hidden-line removal, optional hand wobble): [references/python-line-base.md](references/python-line-base.md). Keep construction lines grey and object lines black on separate layers.
- **Blender** (occlusion, shadows, depth pass; Freestyle edges): [references/blender-line-base.md](references/blender-line-base.md).
- Self-checks: VP at `(cx, cy)` plus shift; back-wall ratio = W:CH; a 1 m floor grid reads right against a 1.75 m figure on the horizon. Python and Blender agree to 0.1 px.

## 6. Finish
Hand sketch (thumbnail, confident strokes, line weight by depth, 3-value study, shade vs shadow, limited palette, figures) or image-model reference (clean line art + depth, camera facts in the prompt, 50 % overlay check; the plan is authoritative): [references/finishing.md](references/finishing.md).

## 7. Checklist
- [ ] Requested room, direction and focal feature; every required item visible.
- [ ] Walls, openings, furniture match the plan (spot-check 2–3 dims); height assumptions listed.
- [ ] One horizon at eye height; depth lines hit the VP(s); verticals vertical.
- [ ] FOV ≤ ~75° or VP spacing ≥ sheet diagonal.
- [ ] Line hierarchy, values and focal contrast read in a squint, a thumbnail and flipped.
- [ ] Format, size and aspect match; image-model overlay check passed.

Pair with one-point-interior-perspective, photo-to-sketch-practice, comic-construction-basics. Sources: [references/sources.md](references/sources.md).
