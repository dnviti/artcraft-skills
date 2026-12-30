# SolidCraft recipes

Recipes A and B, the gear part of D, E and F were re-run on SolidCraft 0.77.0 in a disposable headless
session (A: 1937.168 mm3, 7 faces; B: 13367.61 mm3, 19 faces, 48 edges). C and the rest of D are plans that
were not exercised. The same steps also work as one `run_script` program (guide: `skill_reference
{"skill":"solidcraft-modeling","file":"code-mode.md"}`).
Run each stage as its own `batch` with `"verbose": false` (add `"expect":{"volume_mm3":N}`
to check your number in the same call), then `measure`.

## A. Plate with a hole, parametric (smoke test, verified)

```json
{"commands":[
 {"command":"parameters.add","params":{"name":"L","expression":"20 mm"}},
 {"command":"parameters.add","params":{"name":"T","expression":"5 mm"}},
 {"command":"sketch.create","params":{"plane":"XY","name":"PlateSketch"}},
 {"command":"sketch.draw.dimensioned","params":{"command":"sketch.rectangle.center","params":{"center":[0,0],"corner":[10,10]},"dimensions":{"width":"L","height":"L"}}},
 {"command":"sketch.finish","params":{}},
 {"command":"solid.extrude","params":{"distance":"T","name":"Plate"}},
 {"command":"sketch.create","params":{"plane":"XY","name":"HoleSk","offset":"T"}},
 {"command":"sketch.circle.center","params":{"center":[0,0],"radius":2}},
 {"command":"sketch.dimension","params":{"entities":["c1"],"type":"diameter","value":"4"}},
 {"command":"sketch.finish","params":{}},
 {"command":"solid.hole","params":{"sketch":"HoleSk","diameter":4,"name":"Hole"}}]}
```
Expected and seen: volume 20*20*5 - pi*2^2*5 = 1937.168 mm3, 7 faces (6 planes + 1 cylinder),
15 edges, 10 vertices, bbox [-10,-10,0]..[10,10,5]. A batch `{delta:true}` with a `set_parameter` L=30 step added +2500 mm3;
setting L back to 20 with `expect {volume_mm3:1937.168, tol:0.001}` gave `errors: []`. Both sketches reach
dof 0 (a circle created at [0,0] snaps to the origin; no extra coincident needed).

## B. Rounded open box (enclosure body), verified

Stage 1+2 in one batch: parameters `w d h wall`, sketch `rectangle.center` dimensioned `w` x `d`,
extrude `h`, then `solid.fillet` on the 4 vertical corner edges (picks `[+-w/2, +-d/2, h/2]` as numbers),
then `solid.shell {faces:[[0,0,h]], thickness:"wall"}` (point on the top face to remove).

For w=60 d=40 h=25 wall=2, corner radius 4: volume 13367.61 mm3, 19 faces, 48 edges, 32 vertices, bbox
[-30,-20,0]..[30,20,25]. With an `expect` volume check: `expectation.ok` true (the
analytic 59656.65 outer - 46289.0 inner = 13367.6). Fillet outside edges first; round the open rim after
the shell if wanted.

Next stages: lid = second body (new sketch on `{plane:"XY",offset:"h"}`, `solid.extrude ... operation:"new"
body_name:"Lid"`) with a lip inset by `wall + clearance` (`clearance` 0.2-0.3 mm); screw posts =
`plastic.boss` (position on the floor face, `hole_diameter`, `ribs`) or
`solid.cylinder {..., operation:"join", base:["w/2-8","d/2-8","wall"]}` then a pilot hole; vent slots =
`sketch.slot.overall` + `solid.extrude {operation:"cut", through_all:true}` on a wall sketch (XZ plane: sketch y
is -Z), or `solid.cell_grid` for a field of cells; connector cut-outs likewise; mount holes with
`solid.hole` + `references:[{edge,distance}]`. A finger-jointed plate box: `solid.finger_joint` on the
plate bodies. Always `measure` after each cut: unchanged volume = missed cut.

## C. Bracket / L-profile

Sketch the L profile on `YZ` with `sketch.line {points, closed:true}` (or two rectangles joined),
dimension every segment from `origin` with parameters (`leg_a`, `leg_b`, `thick`), extrude `width`
`direction:"symmetric"`, fillet the inner bend (radius >= `thick/2`), add holes on each leg with
`solid.hole` on `references` or a point sketch, gusset with an extruded triangle `operation:"join"`
(or `solid.rib` from an open curve). Check: volume = (leg_a + leg_b - thick) * thick * width - holes.

## D. Revolved part (shaft, knob, bushing)

Sketch the half profile on `XZ`/`XY` including a line on the axis, dimension it fully, then
`solid.revolve {axis:"<axis line id>", angle:"360 deg"}`. Volume check by Pappus (area * 2*pi*centroid r).
Keyways/flats: sketch + extrude cut. Gears: `gear.insert {module, teeth, name?}` adds an involute gear
as its own component and body (verified: module 2 with 20 teeth gave pitch 40.0 mm, root 35.0, tip 44.0,
base 37.588, a new body of 24511 mm3). `gear.edit {component, teeth}` resizes it in place (teeth 24 gave pitch
48.0 mm; the body keeps its name but the component is renamed, `... Z20` to `... Z24`, so use the reply's name).
`joint.gear` (schema
only, not run) joins two gears in an assembly. Without the command: one tooth profile +
`solid.pattern.circular {features, axis:"Z", count:"n"}` (count is a parameter; keep it >= 1).
Threads: `solid.thread` on a cylindrical face (cosmetic `M4` on a hole verified; parameters from
`find_commands {query:"solid.thread", detail:true}`).

## E. Parameter-walk check (solidcraft-checking)

Before showing a parametric part, run both ends of each driving parameter's range. Cheapest, keeps
nothing: `call_command inspect.parameter_variants {variants:[{name:"min",set:{wall:"1.2 mm"}},
{name:"max",set:{wall:"4 mm"}}]}` (1-12 sets) or `inspect.parameter_sweep {parameter, values:[...]}`;
each result lists volume, mass and `failed` features. Exercised: on recipe A, `L` at 0 mm was refused
(``sketch `PlateSketch`: that would shrink l1 to a point``) and the baseline stayed at 1937.168 mm3; on recipe B,
walls of 1.2 mm and 4 mm gave a minimum volume of 8271.72 mm3 with `ok:true`, and a sweep of the same two values
reported ok 2, failed 0. The design stayed untouched. To walk the edits as the app does, send one `batch` of `parameters.change`
steps with `measure {summary:true}` between them, then back to the defaults; expect no failed
feature, sketch dof 0, volumes matching your formula.

## F. Printing orientation and splitting

Z up is the print direction. For each body call `body.print_face {body, point}` on its flat printing
face, check `body.print_faces` says `all_set: true`, and export with `file.export {path,
lay_on_print_faces:true}` (STL/3MF); otherwise orient the largest flat face on Z=0 yourself. Avoid
overhangs > 45 deg. Split big parts with `solid.split_body {body, plane:{origin,normal}}` (or a
sketch line) and add alignment pins (3 mm, 0.15 mm clearance). Export one body per STL/3MF. Verified with
recipe B's box: `body.print_faces` gave `all_set:false` (status `none`) before any face was set and `all_set:true` after
`body.print_face {body:"Body1", point:[0,0,0]}`; a `.3mf` export with `lay_on_print_faces:true` returned
`print_faces:["Body1"]`; the same flag on a `.step` export is refused. `solid.split_body {body:"Body1",
plane:{origin:[0,0,12], normal:[0,0,1]}}` gave `Body1` and `Body1 (1)`; alignment pins were not run.
