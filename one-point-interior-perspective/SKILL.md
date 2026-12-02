---
name: one-point-interior-perspective
description: >-
  Use when constructing or checking a frontal (1-point) interior view by hand or over a computed base: back wall as true rectangle, horizon at eye height, VP placement, measuring depth with distance point/diagonals, placing furniture, doors and windows from plan dimensions, self-check.
metadata:
  pattern: pipeline
  version: "1.0"
---
# One-point interior perspective

A frontal room view built from construction lines: the back wall is a true rectangle, there is one horizon at eye height, and every depth line runs to one vanishing point (VP). Use it for hand construction, for checking a computed line base, or for drawing over one.

## The rules (check every line against them)
1. Every line is one of three kinds: horizontal, vertical, or a depth line running to the VP. Nothing else.
2. Horizontals are parallel to each other and to the horizon. Verticals are parallel to each other and perpendicular to the horizon.
3. The horizon is the viewer's eye height. Standing is usually 1.5–1.7 m (use 1.6 m by default). Seated is about 1.1–1.2 m (a general convention, not from the sources).
4. Things shrink as they get farther away, and equal spacings get shorter (think of railway sleepers). Near things show more detail than far ones.
5. Any surface parallel to the back wall keeps its true shape and is only scaled. A sofa front, a cabinet front or a window in the back wall stays a true-proportion rectangle.

## Setup
1. **Frame.** Draw the picture frame. If you are working from a plan, pick the wall you face (the back wall) and note its width W and the ceiling height CH.
2. **Back wall.** Draw a rectangle with the exact ratio W:CH. Its size sets the drawing scale: `s = rectangle width / W` (px or mm per metre). All true sizes at the back-wall depth are measured with `s`.
3. **Horizon.** Draw it across the back wall at `eye_height × s` above the floor line. With a 2.6 m ceiling and a 1.6 m eye, it sits about 62 % of the way up the wall.
   - A lower horizon shows more ceiling and makes the room feel taller. A higher one shows more floor and furniture layout. Pick the height on purpose, because it controls which planes the viewer sees.
4. **VP.** Put the VP on the horizon, directly in front of the viewer's eye: at the viewer's sideways position projected onto the back wall.
   - VP centred: both side walls show equally. The view feels calm, symmetric and classical.
   - VP shifted left or right (about a third in is a good start): the opposite wall opens up and the view gets more dynamic. Shift it toward the side you want to show less.
   - The depth lines lead the eye to the VP, so place it on or near the focal point. Don't hide it behind a big object.
5. **Room edges.** Draw lines from the VP through the four back-wall corners and on out to the frame. These are the floor/wall, wall/wall and ceiling/wall edges.

## Measuring depth (hand methods, all exact)
Widths and heights are easy, because you measure them on the back wall with `s`. Depth is the hard part. Use one of these methods:

**A. Distance (measuring) point: depth from real metres**
1. Find the viewer's distance to the back wall, `Dv` (in m). Mark the distance point DP on the horizon at `Dv × s` from the VP, on the right-hand side.
   - DP sits much closer to the VP than about 0.9× the frame width: the viewer is too close and the foreground will stretch. Move back or crop.
2. On the back wall's floor line, mark 1 m, 2 m, 3 m… to the right of the left back corner, using `s`.
3. Draw a line from DP through each mark and extend it toward the viewer until it crosses the left floor edge (the depth line from the VP through the left back corner). Each crossing is 1 m, 2 m, 3 m… in front of the back wall.
4. Mirror the method (left DP, marks to the left) for the right wall. Carry a depth across the room with a horizontal line.

**B. Diagonals: halving, dividing and repeating (no viewer distance needed)**
- *Halve.* The diagonals of any rectangle in perspective cross at its true centre. A vertical or horizontal line through that point splits the rectangle into equal halves in depth.
- *Divide into n parts.* Mark n equal steps on the rectangle's near vertical edge. Run lines from each step to the VP. Draw one diagonal of the rectangle. Where the diagonal crosses those lines, drop verticals. These are the n equal depth divisions (floorboards, tile rows, wardrobe doors, columns).
- *Repeat (multiply).* For a bay between two verticals, draw its mid-height line to the VP. Draw a line from the near top corner through the point where that midline meets the far vertical, and extend it to the floor line. That point is the next equal bay. Repeat for a run of equal panels, windows or tiles.
- *Grid.* Put equal marks along the back-wall floor line and run lines from the VP through them. Get the cross lines from method A or a diagonal. This gives a floor grid in metres that you can place plan items on.

## Placing objects from plan dimensions
1. **Plan to floor.** Read each item's footprint from the plan: distance from the left wall (x) and distance from the back wall (d). Mark x on the back-wall floor line with `s` and pull a line from the VP through it toward the viewer. Find d with method A or the grid. The crossings give the footprint corners.
2. **Bounding box first.** Draw each piece as a simple box: footprint, then height, then top. Draw the biggest and key pieces first, then detail inside the boxes (legs, cushions, handles).
3. **Heights.** Every front face parallel to the back wall is a true rectangle. Once you have the width of its bottom edge on the page, its height on the page = that width × (real height ÷ real width). Another way: mark the true height on the back wall and slide it forward along a side-wall depth line, then across with a horizontal.
4. **Typical heights** (check them against the brief): seat 0.42–0.45 m, sofa back 0.75–0.85 m, dining table 0.72–0.75 m, kitchen worktop about 0.90 m, bed top 0.45–0.55 m, door 2.0–2.1 m high and 0.8–0.9 m wide, window sill 0.8–0.9 m. A standing person is about 1.75 m, and a storey is about 3.5 m, or two people.
5. **Rotated furniture.** A piece that isn't square to the walls gets its own pair of VPs, still on the same horizon ("combined" 1+2 perspective). Don't force it onto the room VP.
6. **Circles** (round tables, lamp shades, pots) become ellipses. They flatten as they near the horizon and open up as they move away from it. An ellipse exactly at eye level is a straight line.

## Doors, windows, floor and ceiling
- **Back-wall openings.** Draw them at true shape with `s`: sill, head and jambs measured straight.
- **Side-wall openings.** Get the jamb positions with method A, B or the grid. They are verticals. Carry the head height (for example 2.05 m) from the back wall along a depth line, so the door head and window head/sill lines run to the VP.
- **Open doors.** The swing arc on the plan becomes a half-ellipse on the floor. An open leaf is a rotated rectangle, so it gets its own VP on the horizon.
- **Ceiling.** Treat it as a mirrored floor plan: beams, lights and bulkheads are placed with the same grid, flipped above the horizon.
- **Floor finish.** Boards and tile joints that run into the room go to the VP from true-width marks on the back-wall floor line. The cross joints come from the diagonal method. Keep the texture scale real (beginners usually draw it too big).

## Common mistakes
- Lines converging on several different points. Pick one VP, or one pair per rotated object, all on the same horizon.
- A horizon that doesn't match the eye height. With a standing eye level, the heads of all standing people are on the horizon, wherever they stand. Seated people and children sit lower.
- People or furniture out of scale with the room (for example a storey drawn one person high).
- Verticals that lean, or a back wall that isn't a rectangle. A trapezoid back wall is "distorted" perspective, a different, deliberate technique.
- A viewer too close or a lens too wide: stretched foreground chairs and smeared corners. Keep the subject within about a 60° cone.
- Detailing everything equally. Far items need less detail and contrast (aerial perspective), and the view out of a window should be pale and quiet.
- Polishing textures before the construction is right.

## Self-check (before inking)
1. Extend 3–4 receding edges from different objects. They must all meet at the VP (or at that object's own VP pair on the horizon).
2. Check that the back wall's width:height ratio equals W:CH, and that the horizon height equals eye height × `s`.
3. Check one plan dimension both ways: for example, a 2 m sofa at depth d measured with method A or a diagonal matches its drawn width.
4. Flip the drawing horizontally (or look at it in a mirror), turn it upside down, or view it as a small thumbnail. Errors jump out. Squint to check the tonal range.

## Pair with
[Plan to interior view](../plan-to-interior-view/SKILL.md) for the code-built version, Comic construction basics (the `comic-construction-basics` skill, if installed) for clean ink over underdrawing.

## Sources
- https://schoolofsketching.com/blog-in-english/one-point-perspective-in-drawing
- https://schoolofsketching.com/blog-in-english/perspective
- https://schoolofsketching.com/blog-in-english/types-of-interior-perspective
- https://schoolofsketching.com/blog-in-english/mistakes
- https://schoolofsketching.com/blog-in-english/10rules
- https://schoolofsketching.com/blog-in-english/interior-sketching-series
- https://www.sketchlikeanarchitect.com/blog/1-point-interior-perspective-for-beginner
- https://www.sketchlikeanarchitect.com/blog/how-to-draw-repeating-elements-in-perfect-perspective-without-a-ruler
- https://www.sketchlikeanarchitect.com/blog/how-to-improve-perspective-sketching
- https://www.sketchlikeanarchitect.com/blog/3-common-mistakes-when-sketching-human-figures
- https://www.sketchlikeanarchitect.com/blog/what-type-of-perspective-should-you-choose
- The distance-point construction, seated eye height and typical furniture heights are standard drafting practice added to the sources. The distance-point and diagonal methods were checked numerically against an exact projection.
