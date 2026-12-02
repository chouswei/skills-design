# Python → SVG line base

## 5. Compute the line base (Python → SVG)
`project()` is exact pinhole perspective. It matches Blender's camera to the pixel with the same settings. Run the self-checks it prints.

```python
import math, random

def make_camera(sx, sy, eye_h, yaw_deg=0.0, focal_mm=24.0, W=1600, H=1000, shift_x=0.0, shift_y=0.0):
    # Plan metres: x along the wall you face, y = depth into the room, z = up.
    # Level camera (pitch 0 => verticals stay vertical). yaw 0 => 1-point; yaw != 0 => 2-point.
    # shift_x/shift_y (fraction of width) slide VP/horizon in the frame like Blender lens shift.
    return dict(sx=sx, sy=sy, h=eye_h, yaw=math.radians(yaw_deg), f=focal_mm / 36.0 * W,
                cx=W / 2 - shift_x * W, cy=H / 2 + shift_y * W, W=W, H=H)

def to_cam(c, p):
    x, y, z = p[0] - c['sx'], p[1] - c['sy'], p[2] - c['h']
    ca, sa = math.cos(c['yaw']), math.sin(c['yaw'])
    return x * ca + y * sa, -x * sa + y * ca, z          # right, depth, up

def project(c, p):
    r, d, z = to_cam(c, p)
    return None if d <= 1e-6 else (c['cx'] + c['f'] * r / d, c['cy'] - c['f'] * z / d)

def segment(c, a, b, near=0.05):                       # clip at a near plane, then project
    da, db = to_cam(c, a)[1], to_cam(c, b)[1]
    if da < near and db < near: return None
    if da < near or db < near:
        t = (near - da) / (db - da); m = tuple(a[i] + t * (b[i] - a[i]) for i in range(3))
        a, b = (m, b) if da < near else (a, m)
    return project(c, a), project(c, b)

def box(x0, y0, z0, x1, y1, z1):                       # 12 edges of an axis-aligned block
    P = [(x, y, z) for x in (x0, x1) for y in (y0, y1) for z in (z0, z1)]
    return [(P[i], P[j]) for i in range(8) for j in range(i + 1, 8)
            if sum(P[i][k] != P[j][k] for k in range(3)) == 1]

def sketchy(p, q, jitter=0.003, overshoot=3, n=6):      # optional hand-drawn polyline
    L = math.dist(p, q) or 1; ux, uy = (q[0]-p[0])/L, (q[1]-p[1])/L
    pts = [(p[0] + ux*(t*(L+2*overshoot)-overshoot) - uy*random.gauss(0, jitter*L),
            p[1] + uy*(t*(L+2*overshoot)-overshoot) + ux*random.gauss(0, jitter*L))
           for t in [i/n for i in range(n+1)]]
    return 'M' + ' L'.join(f'{x:.1f},{y:.1f}' for x, y in pts)

def write_svg(c, segs, path, width=1.5, hand=False):
    out = []
    for s in segs:
        r = segment(c, *s)
        if not r: continue
        (x1, y1), (x2, y2) = r
        out.append(f'<path d="{sketchy(r[0], r[1])}"/>' if hand else
                   f'<line x1="{x1:.1f}" y1="{y1:.1f}" x2="{x2:.1f}" y2="{y2:.1f}"/>')
    open(path, 'w').write(f'<svg xmlns="http://www.w3.org/2000/svg" width="{c["W"]}" height="{c["H"]}">'
        f'<rect width="100%" height="100%" fill="white"/><g fill="none" stroke="black" '
        f'stroke-width="{width}" stroke-linecap="round">{"".join(out)}</g></svg>')

# --- example: 4.0 x 5.0 m room, 2.6 m ceiling, cutaway eye 0.5 m behind the front wall ---
W_, D_, CH = 4.0, 5.0, 2.6
cam = make_camera(sx=1.6, sy=-0.5, eye_h=1.6, focal_mm=24)
segs = box(0, 0, 0, W_, D_, CH) + box(0.4, 3.9, 0, 2.6, 4.8, 0.85)   # shell + sofa block
write_svg(cam, segs, 'view.svg')
write_svg(cam, segs, 'view_hand.svg', hand=True)
vp = project(cam, (cam['sx'], 1e7, cam['h']))
bl, br, tl = project(cam, (0, D_, 0)), project(cam, (W_, D_, 0)), project(cam, (0, D_, CH))
print('VP', vp, '| back wall ratio', round((br[0]-bl[0]) / (bl[1]-tl[1]), 4), 'vs', round(W_/CH, 4),
      '| hfov', round(2*math.degrees(math.atan(18/24)), 1))
```

Notes:
- This snippet doesn't remove hidden lines. Either draw blocks back to front and erase hidden parts while tracing, or use the Blender route, which removes them.
- Keep two SVG layers: light-grey construction lines (horizon, VP, depth lines, the floor grid at 1 m from the back-wall marks) and the black object lines.
- Self-checks: the VP must land at `(cx, cy)` plus any shift. The back-wall ratio must equal W:CH. A 1 m floor grid must look right against a 1.75 m person standing at the eye-level horizon.
