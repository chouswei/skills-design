# Blender line base

## 5b. Blender route (occlusion, shadows, depth pass)
A level camera looks along +Y with rotation (90°, 0, yaw). Use a 36 mm horizontal sensor so the focal length means the same as above. Freestyle draws the visible edges.

```python
import bpy, math

def add_box(name, x0, y0, z0, x1, y1, z1):
    bpy.ops.mesh.primitive_cube_add(size=1, location=((x0+x1)/2, (y0+y1)/2, (z0+z1)/2))
    ob = bpy.context.object; ob.name = name; ob.scale = (x1-x0, y1-y0, z1-z0)

def setup_camera(sx, sy, eye_h, yaw_deg=0.0, focal_mm=24.0, res=(1600, 1000), shift_x=0.0, shift_y=0.0):
    cam = bpy.data.objects.new('View', bpy.data.cameras.new('View'))
    bpy.context.scene.collection.objects.link(cam)
    cam.location = (sx, sy, eye_h)
    cam.rotation_euler = (math.radians(90), 0.0, math.radians(yaw_deg))  # level, looking along +Y
    d = cam.data; d.lens = focal_mm; d.sensor_fit = 'HORIZONTAL'; d.sensor_width = 36.0
    d.shift_x, d.shift_y = shift_x, shift_y; d.clip_start = 0.05
    sc = bpy.context.scene; sc.camera = cam
    sc.render.resolution_x, sc.render.resolution_y = res

def line_render(path):                        # white surfaces + black Freestyle edges, hidden lines removed
    sc = bpy.context.scene
    if sc.world is None: sc.world = bpy.data.worlds.new('W')
    sc.world.color = (1, 1, 1)
    sc.render.engine = 'BLENDER_WORKBENCH'; sc.view_settings.view_transform = 'Standard'
    sh = sc.display.shading; sh.light = 'FLAT'; sh.color_type = 'SINGLE'; sh.single_color = (1, 1, 1)
    sc.render.use_freestyle = True; sc.render.line_thickness_mode = 'ABSOLUTE'
    fs = bpy.context.view_layer.freestyle_settings; bpy.context.view_layer.use_freestyle = True
    ls = fs.linesets[0] if len(fs.linesets) else fs.linesets.new('lines')
    if ls.linestyle is None: ls.linestyle = bpy.data.linestyles.new('Ink')   # empty scenes have none
    ls.linestyle.color = (0, 0, 0); ls.linestyle.thickness = 1.5
    ls.select_by_visibility = ls.select_silhouette = ls.select_border = ls.select_crease = True
    fs.crease_angle = math.radians(140)
    sc.render.filepath = path; bpy.ops.render.render(write_still=True)

bpy.ops.wm.read_factory_settings(use_empty=True)
W, D, CH, T = 4.0, 5.0, 2.6, 0.1                  # walls as thin slabs; leave the front wall out (cutaway)
add_box('floor', 0, 0, -T, W, D, 0); add_box('back', 0, D, 0, W, D+T, CH)
add_box('left', -T, 0, 0, 0, D, CH); add_box('right', W, 0, 0, W+T, D, CH); add_box('ceil', 0, 0, CH, W, D, CH+T)
add_box('sofa', 0.4, 3.9, 0, 2.6, 4.8, 0.85)
setup_camera(1.6, -0.5, 1.6, focal_mm=24)
line_render('/tmp/line_base.png')
```
- To run it headless: `pip install bpy` (in a venv), then `python script.py`. Or use `blender -b -P script.py`.
- For a reference for an image model, also export a depth (Z) pass or a flat grey clay render at the same camera.
- A sun lamp gives correct cast shadows to trace. Keep shadows and line passes separate.
