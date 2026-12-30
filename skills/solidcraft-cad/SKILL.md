---
name: solidcraft-cad
description: "Design parametric 3D parts in SolidCraft (ArtCraft's parametric CAD app, driven through the `solidcraft` MCP server, tools `mcp__solidcraft__*`; units mm, Z up). Use whenever the user mentions SolidCraft or its MCP tools, or asks to design, model or build a 3D part: bracket, mount, plate, flange, enclosure/box with lid, gear, standoff, clip, adapter, jig, anything 3D-printable or machinable; or to change a parameter of, measure, check, import (STEP/STL/3MF) or export (STEP/STL/3MF) a SolidCraft design. Covers parameters-first modeling, fully constrained sketches, extrude/revolve/fillet/shell/hole/pattern/mirror, printability rules, the measure-against-spec verify loop, the default 11-tool MCP surface (find_commands/call_command) and the mandatory \"show and approve\" phase (save the .sc file, open the desktop app, wait for the user's acceptance)."
license: MIT
metadata:
  author: dnviti
  version: "1.1.0" # x-release-please-version
---

# SolidCraft CAD

SolidCraft is an independent parametric 3D CAD app (sketch, constrain, dimension, features, a
parameters table that rebuilds the model). You drive it through the `solidcraft` MCP server. This
skill says **what to build, in what order, to what quality bar**, and how to finish (show, approve,
export). The MCP ships its own command reference; this skill folds in the essentials and tells you
when to read more.

Written against **SolidCraft 0.77.0** (locally installed RPM `solidcraft-0.77.0-1`; release notes
<https://github.com/tangency-labs/solidcraft/releases/tag/v0.77.0>; MCP guide
<https://github.com/tangency-labs/solidcraft/blob/v0.77.0/docs/mcp.md>). Tool lists, schemas and the
replies quoted below were read from that build's `solidcraft-cli mcp --headless` (`tools/list`,
`--all-tools`) and exercised in a disposable headless session; items taken only from the release notes,
the docs or the schemas are marked "documented" or "not run". Re-check them after an upgrade (`version`
tool, or `solidcraft-cli --help`).

- Command shapes, ids, traps and a worked example (read it once per task if unsure):
  `skill_reference {"skill":"solidcraft-modeling"}` (default `reference.md`; `SKILL.md` has the
  build recipe, `code-mode.md` the `run_script` guide). Also `solidcraft-editing`, `solidcraft-checking`
  (check loop, parameter-range walks, STEP comparison), `solidcraft-mechanisms` (assemblies, joints),
  `solidcraft-sheetmetal` (flanges, flat pattern, bend table), `solidcraft-reporting` (minimal bug
  report) and `solidcraft-conjure`. Unknown names are refused with the list of the seven. The same guides
  print from a shell: `solidcraft-cli skill [NAME [FILE]]`.
- More detail and recipes: `references/recipes.md`; traps: `references/gotchas.md` (in this skill).

## 0. Ground rules for the tools

Tools may be deferred: load schemas with ToolSearch (`+solidcraft`) before calling.

If no `mcp__solidcraft__*` tools are exposed but the aggregated ArtCraft server (`craft-ai-mcp`) is, use its tools with `app` set to the id `craft_list_apps` gives for SolidCraft: `craft_find_tools {query, app?, limit?}` (scope to the app when you can), `craft_describe_tool {app, tool}`, `craft_call_tool {app, tool, arguments, timeoutSeconds?}`, and expect the app's own tool names and arguments (`batch`, `measure`, `find_commands`, ...; which of them it lists is unverified). If `craft_list_apps` says AI agents are off, ask the user to enable ArtCraft Launcher > Settings > AI agents > Let AI agents use Craft apps; never change it yourself. `craft_call_tool`'s `timeoutSeconds` takes 1 to 3600 (the schema gives no default). That a call past its deadline stops the app's server and loses unsaved headless work is not run here: save first, and set a deadline only for a long job. (Schemas read from `craft-ai-mcp --stdio` `tools/list`, ArtCraft Launcher 0.21.0; `craft_list_apps` was not called, so the app listing and the AI-agents text are unverified.)

**Default surface (observed, 0.77.0).** A headless `solidcraft-cli mcp` lists 11 core tools:
`find_commands`, `call_command`, `batch`, `run_script`, `inspect_design`, `measure`, `body_topology`,
`screenshot`, `conjure_mode`, `pending`, `skill_reference` (connected to the desktop app it also lists
the six `assistant_*` tools, documented; not run). Everything else (`execute`, `list_commands`,
`describe_command`, `set_parameter`, `check_parameters`, `export`, `save`, `open`, `new_design`, `undo`,
`redo`, `running`, `cancel`, `version` and the app-oriented ones) is not listed but still answers when
called by name (`version`, `running`, `export` and `list_commands` were checked that way); `--all-tools`
lists all 42 names, headless too (`SOLIDCRAFT_MCP_ALL_TOOLS=1` is documented, not run). Whether your
client lets you call an unlisted tool is client-dependent (unverified), so plan on the core set and
translate:

| You want | On the core surface |
|---|---|
| find a command and its params | `find_commands {query, limit?(1-25; reply gives total), detail?, fields?}` (instead of `list_commands`/`describe_command`); shell: `solidcraft-cli commands FILTER`, `solidcraft-cli commands --id solid.fillet` (docs + schemas) |
| run one command | `call_command {id, params, delta?}` (checked against the schema first: a mismatch names the field and runs nothing), or a `batch` step |
| build a part with loops, maths and checks | `run_script {source}` (TypeScript, below) |
| change a parameter | batch step `{"command":"set_parameter","params":{"name","value"}}` or `parameters.change`; several: one `batch` with `coalesce_parameters:true` |
| change a feature's own field | `call_command timeline.inspect {feature}` for the stored keys, then `timeline.edit {feature, set:{...}}` (verified: a box `height` 4 to 6); `set_parameter` only changes user parameters |
| try values without keeping them | `call_command inspect.parameter_variants {variants:[{name,set:{P:"40 mm"}}]}` (1-12 sets) or `inspect.parameter_sweep {parameter, values|from,to,steps}`: volume, mass, failed features, nothing kept (replaces `check_parameters`) |
| save / export / open / new / undo | batch steps `save`, `export`, `open`, `new_design`, `undo`, or `call_command` `file.save` / `file.save_as` / `file.export` / `doc.open` / `file.new` / `edit.undo` |
| look at the model | `screenshot {}` is a core tool, not a command or batch step; headless it returns a 960 x 600 iso model render (verified; also `view`, `width`, `height`, `labels:"bodies"`, `isolate`/`hide`/`opacity` for one picture). From a shell: `solidcraft-cli snapshot design.sc --out shot.png --view iso --labels bodies` (also `--section z=10`, `--param NAME=EXPR`) |
| topology | `body_topology` (core tool, not a batch step); `faces:"cylinders"` returns only radius, origin, axis and extent of each cylinder (a few hundred bytes) |

- **`run_script {source}`** (since 0.67.0): one TypeScript program in a sandbox (no files, network,
  clock or `Math.random`; write `Math.pow`, `**` is refused). Commands are functions
  (`solid.box({...}, {expect:{bodies:1, volume_mm3:1000}})`), plus `expect({...})`, `check(ok,"what")`,
  `dry_run:true`. It stops at the first wrong step, names its line and rolls the design back (verified:
  expectation failure and dry run). `file.new` and other tab/layout commands are refused inside a script:
  run them on their own. Types: `call_command engine.script_types {commands:["solid.box"]}`. Use it for
  computed positions or checks between steps; `batch` is enough for a few fixed steps.
- **`conjure_mode {}`** swaps the whole tool list for an automatic screenshot/delta/rollback loop
  (documented, not run): call it only when the user asks for Conjure mode.
- **Look up commands narrowly**: `find_commands` answers the best 5 by default; `limit` clamps to 1-25
  (`30` gave 25 matches and `0` gave 1; the reply gives `total`). Use a distinctive word (`"hole"`,
  `"slot"`, `"sketch.constraint"`, `"pattern"`) and `detail:true` for the full parameter notes. An
  unfiltered `list_commands` now returns ids only (36 KB, 1271 commands); `compact:false` is about 1.4 MB:
  never.
- **Check what you are driving first**: `inspect_design {"measure":false,"sketches":false}`. The
  server instructions end with `Backend: headless in-process SolidCraft session.` (verified:
  the user sees nothing) or `Backend: connected to the SolidCraft app` (the user watches; not run here).
  If the design already has timeline features, do not `new_design`/`open` without asking: both discard
  unsaved work.
- **Batch for atomicity**: `batch {commands:[{command, params}]}` is all-or-nothing (rolled back on
  the first error; reply names `failed.index` and `failed.error`). An unknown parameter is refused before
  any step runs: `solid.hole {diameter:"4 mm", bogus:1}` replied with `ok:false`,
  `not_run:[0]`, `rolled_back:true` and ``invalid parameters for `solid.hole`: unknown key `bogus` ``. Build a stage per batch:
  (1) parameters, sketch, dimensions, finish, first feature; (2) fillets/shell; (3) holes, cuts,
  patterns. Put a risky step (booleans between curved faces) in its own batch. Pass
  `"verbose": false` to keep replies small. Useful options: `expect:{volume_mm3, tol?, bodies?,
  bbox?}` checks the numbers you computed (a mismatch is a tool error, the design stays as built);
  `dry_run:true` runs everything then rolls back (refuses save/export); `report:true` adds what
  changed per body; `path` runs steps from a script file (as `solidcraft-cli script` writes). The
  `dry_run`, `report` and `path` options are in the `batch` schema (not run); `rollback:false` keeps
  completed steps on failure.
- **Lengths are mm**, unit suffixes work (`"1 in"`, `"30 deg"`); any numeric field may be an
  expression naming parameters (`"w/2 - wall - 6"`). A plain number never follows a parameter.
- **Sketch ids are predictable**: `l1`, `c1`, `a1`, `p1`, `c1.center`, `l1.start`, `origin`;
  `sketch.rectangle.center` makes `l1`-`l6` (4 sides + 2 construction diagonals) and `p1`-`p5`
  (verified). Read `created` instead of guessing when unsure.
- **"still running:" / `pending`**: a call whose error starts `still running:` was **not
  cancelled**. Never resend it. Call `pending` (waits up to 60 s; `done:false` means call it
  again). `running` shows what the app is executing/queued, answering at once; use it when a call
  timed out or the app feels slow, before re-sending a change. Other calls queue behind a running
  one (bridged only; headless calls always run to the end, and `cancel` is refused there).
- **Failures leave the design unchanged**; a feature that "succeeds" can still have missed (a cut
  that hits nothing). Only `measure` against your numbers proves it.
- **Compact output** (`--compact`; documented): `inspect_design` summarises sketches; ask for
  `sketches:["Name"]` to see one in full. It is a server option, not something to switch from here.

## 1. Workflow overview

1. **Brief**: purpose, material/process (FDM, resin, CNC, sheet), the mating parts (screw sizes,
   board dimensions, shaft diameters), envelope limits, load/orientation. Ask only what you truly
   cannot assume; otherwise state assumptions in one line.
2. **Plan on paper** (before any call): parameters with defaults, placement (centre the part on
   the origin so patterns/mirrors use the principal planes), feature list with the world point for
   every edge/face pick, **expected volume and bounding box** (compute by hand).
3. **Build** in 3-4 batches (section 3-4).
4. **Verify loop** after each stage (section 5).
5. **Parameter test**: change a driving parameter to a very different value (batch step
   `set_parameter`), expect `errors: []`, `measure` again, then set back; or compare several
   values without keeping any (`inspect.parameter_variants`, section 0).
6. **Show and approve** (mandatory, always last): save, open the desktop app, stop and wait for the
   user's explicit acceptance (section 8).
7. **Export / handoff** (STEP, STL, 3MF) only after acceptance, unless the user asked for it up
   front.

State a short scope + acceptance checklist before mutating. Stop when the checklist passes; don't
grow a bracket request into an assembly.

## 2. Design intent: parameters first

- **Every dimension that the user or the mating part cares about is a named parameter**:
  `parameters.add {name, expression, unit?, comment?}` (`unit:""` for counts). Names: `wall`,
  `hole_d`, `board_w`, `clearance`, `n_holes`. Derived values are expressions of other parameters
  (`inner_w = board_w + 2*clearance`), never retyped numbers. Comment each driving parameter with
  its allowed range ("whole number, 2 or more"): SolidCraft enforces no range.
- **Fully constrained sketches (dof 0)**: a sketch with dof left can silently solve to a different
  shape after a parameter change. Prefer `sketch.draw.dimensioned` (shape + dimensions in one
  step; roles: rectangle `width`/`height`, circle `diameter`/`radius`, line `length`/`angle`, slot
  `length`/`width`, polygon `radius`). Dimension positions **from `origin`** with expression values
  so holes follow parameters. Check `sketch.solve` (under 100 B: dof, status, profile count).
- **Avoid dimensions that can reach 0** across the parameter range (a point loses its side and may
  jump). Count parameters must stay at 1 or more.
- **Distances are unsigned**: draw the geometry on the correct side first, the dimension keeps it.
- **Name every feature and sketch, uniquely** (`"name":"Plate"`, `"name":"MountHoles"`).
  `timeline.roll_to` and pattern `features:[...]` pick by name.
- **One feature per thing the user thinks of** (a port, a row of standoffs), so it can be edited
  alone.
- Prefer sketch profile + `solid.extrude` for cuts that touch curved faces; primitive
  (`solid.box`/`solid.cylinder`) cuts against curved faces can fail ("planar faces only").
- Expressions: `+ - * / ^ %`, trig, `sqrt abs min max floor ceil round mod`, `pi`, units; no `if`.

## 3. Sketch planes and picking things

| `plane` | sketch x | sketch y | normal |
|---|---|---|---|
| `"XY"` | +X | +Y | +Z |
| `"XZ"` | +X | **-Z** | +Y |
| `"YZ"` | +Y | +Z | +X |
| `{origin,x_dir,y_dir}` | x_dir | y_dir | x_dir x y_dir |

`offset:"expr"` on `sketch.create` moves the plane along its normal and follows parameters. Top
face of a part of height `h`: `{plane:"XY", offset:"h"}`. A feature at world height z drawn on an XZ
sketch sits at sketch y = **-z**. A hole sketch must be on the face the hole starts from.

- **Edge/face picks** for `solid.fillet`, `chamfer`, `shell`: plain numeric `[x,y,z]` points that
  snap to the *nearest* edge/face (refused if farther than 5% of body size). Compute exact
  midpoints from your geometry (vertical corner edge of a centred box: `[w/2, d/2, h/2]`). One pick
  takes the whole tangent chain (a rounded rim needs 1 point). Faces can be named
  (`"F1:+z"`). A fillet/chamfer reply lists the edge each pick took (`picks`, with its distance, and a
  `warning` for a pick off its edge). `body_topology {body}` lists edges/faces with midpoints (about 25 KB
  for the 48-edge box of recipe B; it grows with the body; last resort). `model.select {kind:"face", type:"cylinder",
  mode:"one"}` returned the bore face of recipe A (`F4:point:c1.center:bore:side:0`, verified); `mode:"one"`
  is refused when several faces match.
- A pick is resolved once, then follows its edge when parameters change.

## 4. Key commands (params)

| Command | Params and notes |
|---|---|
| `sketch.create` | `plane`, `name?`, `offset?` |
| `sketch.rectangle.two_point` / `sketch.rectangle.center` | `p0,p1` / `center,corner` |
| `sketch.circle.center` | `center, radius` (makes `c1`, `c1.center`) |
| `sketch.line` | `points, closed` ; also arcs, slots (`sketch.slot.overall`/`center_to_center` `p0,p1,width`), polygons, `sketch.point` |
| `sketch.dimension` | `entities`, `value?`, `type?` (`auto`, `distance`, `horizontal`, `distance_x`, `vertical`, `distance_y`, `length`, `radius`, `diameter`, `major`, `minor`, `angle`); `["origin","c1.center"]`, `["l1"]`, `["l1","c1"]` |
| `sketch.constraint.*` | `coincident, horizontal_vertical, tangent, equal, parallel, perpendicular, symmetry (line:"y"), midpoint, concentric, collinear, fix, polygon` |
| `sketch.finish` | closes the sketch editing |
| `solid.extrude` | `distance`; `operation` new/join/cut/intersect/auto; `direction` positive/negative/symmetric; `through_all`; `profiles` (default: every region; nested region = hole); `start_offset`; `taper` |
| `solid.revolve` | `axis` (sketch line id, `x`/`y`, world `X|Y|Z`, `{origin,dir}`), `angle?` (default 360 deg), `direction?: symmetric` |
| `solid.box` | `length,width,height`, `center` or `corner`, `body_name`, `operation`, `targets` |
| `solid.cylinder` | `radius|diameter, height`, `base` (centre of bottom), `axis`, `operation` (always pass it) |
| `solid.fillet` / `solid.chamfer` | `edges:[[x,y,z]]`, `radius` / `distance`. Fillet also takes `faces`, `between_faces`, `type` (`full_round`, `variable`, `chord`, ...), `corner:"g2"` and `fit`: `exact` (default: too large is refused and names the largest that fits), `reduce` (verified: radius 3 on both 4 mm edges came back with `radii_applied`), `taper`. An oversized radius on a single edge can instead roll past the faces and succeed (section 9) |
| `solid.shell` | `faces:[[x,y,z]]` to remove, `thickness`. Fillet outside edges first; round the open rim after |
| `solid.hole` | `sketch`(+`points`) or `position:[x,y,z]` (expressions ok) + `diameter` or `clearance` (ISO 273 designation such as `"M3"`, `fit?` close/normal/loose); `type` simple/drilled/counterbore (`cb_diameter`,`cb_depth`)/countersink (`cs_diameter`,`cs_angle`, default 90 deg); `head` (`"ISO 4762"`, `"ISO 7380-1"`, `"ISO 10642"`) with `head_gap` (default 0.5 mm); `depth` default through; `to`, `direction`, `from_position?`; `references:[{edge,distance}]` ties position to edges. Verified: `sketch` + `diameter` (recipe A); the rest is the 0.77.0 schema, not run |
| `solid.pattern.rectangular` | `features:[names], dir1, count1, spacing1` (+`dir2,count2,spacing2`); expressions/params ok |
| `solid.pattern.circular` | `features, axis ("Z"|{origin,dir}), count, angle?` |
| `solid.mirror` | `features:[names]` or `bodies:[names]`, `plane` XY/XZ/YZ or `{origin,normal}`, `combine?`. `features` may list an earlier mirror or pattern (up to 8 deep; verified with mirror of mirror of pattern): one made from `features` gives only its copies, so list the feature it repeats too |
| `solid.loft` | `sections:[{sketch,...}]`, `rails?` ; sweep, draft, boolean: `find_commands` |
| `solid.split_body` | `body` + `plane` (XY/XZ/YZ, plane name, `{origin,normal}`) or `tool:{body,point}` or `sketch`+`line`/`curves`; for splitting a part into bed-sized pieces (verified with `plane:{origin,normal}`: pieces `Body1` and `Body1 (1)`) |
| `solid.rib` | `sketch`, `curves` (open curves), `thickness`, `depth?`, `flip?`, `direction?`, `extend?`, `whole_curves?` (schema; not run) |
| `plastic.boss` | `position:[x,y,z]` on a face, `direction?`, `diameter`, `height`, `hole_diameter?`, `hole_depth?`, `draft?`, `fillet?`, `ribs?`, `rib_thickness?`, `rib_length?`, `rib_offset?`, `body?`: a screw post with pilot hole and gusset ribs in one feature (schema; not run) |
| `solid.thread` | `face:[x,y,z]` on a cylindrical face (or `faces`, `single_face_selection?`), `designation` (e.g. an M-size), `series?` (key such as `iso_metric_coarse`, `iso_metric_fine`, `unc`, `bspp_g`, `trapezoidal`; default: the series the designation names, else `iso_metric_coarse`; `form` is refused), `length?`, `modeled?` (default false). Verified: cosmetic `designation:"M4"` on a 4 mm hole |
| `solid.finger_joint` | `bodies:[2-32 plates]`, `count` (default 3), `clearance`, `inverted`, `edge_offset`: complementary tabs/slots between intersecting plates (box-joint enclosures; schema, not run) |
| `solid.cell_grid` | `size`, `web`, `depth` or `through_all`, `shape?`, `mode` cut (default) or raised: a vent or lightening pattern in one feature (schema; not run) |
| `parts.fastener` | `family`, `size`, `at`/`point`/`picks`, `length` or `auto_length`, `flip?`, `name?`, `material?`, `through_bolt?`: inserts a standard screw/nut as a part (schema; not run) |
| `gear.insert` | `module`, `teeth` (6-1000), `pressure_angle?`, `face_width?`, `profile_shift?`, `backlash?`, `clearance?` (0-0.6 module), `name?`: adds a gear as a component with its own body. Verified: module 2 with 20 teeth gave pitch 40.0, root 35.0, tip 44.0 mm |
| `gear.edit` | `component` (the gear's name), `module?`, `teeth?`: resizes it in place. Verified: teeth 24 gave pitch 48.0 mm and the body kept its name, but the component was renamed (`Spur Gear M2 Z20` to `... Z24`): pass the name from the last reply next time |
| `joint.gear` | `a`, `b`, `ra`, `rb`, `internal?`, `reverse?`, `link?`: joins two gears in an assembly (schema; not run) |
| `model.select` | `kind` (`face` or `edge`), `type?`, `normal?`, `axis?`, `furthest?`, `body?`, `mode` (`all` or `one`; `one` is refused when several match): lists matching faces or edges with ids such as `F4:point:c1.center:bore:side:0` (verified on recipe A) |
| `solid.living_hinge` | `sketch?` (closed profiles hold the area, an inner loop is a keep-out; default active/last sketch), `profiles?`, `slot_length`, `bridge`, `row_spacing`, `slot_width?` (default 0.2 mm), `angle?`, `clip?` (`run_out`/`shorten`/`whole`), `margin?`: a living hinge (schema; not run) |
| `body.print_face` / `body.print_faces` | `{body, point}` marks the face a body prints on; `body.print_faces` returns `{bodies:[{body, status: set|none|lost}], all_set}` (section 7) |
| `parameters.add` / `parameters.change` | `name, expression, unit, comment`; one change: batch step `set_parameter`; many: one `batch` of `parameters.change` (`coalesce_parameters:true`) |
| `body.rename` | `{body, name}` |
| `file.insert_step` / `file.insert_mesh` | insert into the current design (tool `open` replaces it) |
| `view.pick` | `{rays:[{origin,dir}]}` answers headless: body, face, point, normal, depth. `{pixels:[[x,y]]}` on a screenshot needs the connected app (documented) |

Worked example (plate with counterbored holes on a parametric pattern) is in the MCP's
`reference.md`; a compact enclosure recipe is in `references/recipes.md`.

## 5. Verify loop (mandatory)

After each stage:

1. `measure {}` (about 0.9 KB per body; `{summary:true}` is shorter): compare **volume, bounding box, COM, face count** with the
   numbers you computed. Volumes agree to 0.001-0.01% when right. A hole or cut that leaves volume
   unchanged **missed**. Compare logical `faces`, not `kernel.faces`.
2. `inspect_design {"measure":false,"sketches":false}`: timeline `error`/`warning` per feature
   (a `Boolean retry:` warning means check the volume; geometry may be wrong with no error).
3. Positions: asymmetric part, check the COM shift; symmetric/patterned layouts, take a `top`
   screenshot and compare pixel distances against a known size. `measure {items:[...]}` gives
   distances between faces/edges/centres, circle diameters, wall thickness.
   Analysis commands beat pictures (all via `call_command`): `inspect.holes` (diameter, depth,
   through), `inspect.thickness` (thin walls, ray method), `inspect.interference` for two or more bodies
   (with a single body it checks nothing and says so: `count: 0` is then no clearance proof).
4. Look at it: `screenshot {"view":"iso","width":480,"height":320,"labels":"bodies"}`
   (headless it returns a labelled model PNG, verified; the bridged reply is documented,
   not run). If the screenshot tool is not available, save and run
   `solidcraft-cli snapshot design.sc --out /tmp/shot.png --view iso --labels bodies` (`--view top|front` for
   features inside walls, `--section z=10` to cut the part open), and **look at the image**. When
   bridged, `screenshot` without `source:"model"` returns the whole app window and `view` moves the
   user's camera; leave `view` out unless asked. Headless, `source:"window"` returns an error.
5. Parameter walk: set a driving parameter to the other end of its range (`set_parameter`
   step), expect `errors: []`, re-`measure`, then restore; or one `inspect.parameter_sweep` /
   `inspect.parameter_variants` call that keeps nothing.
6. Check against the spec: every user-stated dimension, wall >= printable minimum, hole sizes
   with clearance, mating features line up. Report the numbers.

## 6. Printability and manufacturing know-how

Defaults for FDM (state the assumption, adjust to the user's printer/material):

- **Walls**: >= 1.2 mm (3 perimeters at 0.4 mm nozzle); structural 2-3 mm. Floors/lids >= 1.2 mm.
  Ribs >= 1 mm, ideally 0.5-0.6x the wall they stiffen. Check the thinnest wall with `measure
  {items:[face,face]}`.
- **Clearances**: sliding/lid fit 0.2-0.3 mm per side, press fit 0.1 mm, loose fit 0.4-0.5 mm.
  Make `clearance` a parameter and add it to the mating part's pocket, not the nominal size.
- **Holes**: printed holes come out ~0.1-0.2 mm small; M3 clearance 3.4 mm (3.2 tight), M4 4.5 mm,
  M5 5.5 mm; heat-set insert holes per the insert's datasheet (M3: about 4.0-4.2 mm, depth + 1 mm).
  Counterbore/countersink via `solid.hole`. `clearance:"M3"` is available; the schema (not run)
  also takes `head:"ISO 4762"`, `head:"ISO 7380-1"` or `head:"ISO 10642"` with `clearance` (recess = head size + `head_gap`,
  default 0.5 mm). Screw posts: `plastic.boss` or a joined cylinder plus pilot hole.
- **Overhangs**: keep <= 45 deg from vertical without supports; bridges <= 10 mm; use chamfers
  (not fillets) on the bottom edges that face the build plate; teardrop or diamond horizontal
  holes. Orient the flattest large face on Z=0 (Z is up = print direction).
- **Fillets/chamfers**: 0.5-1 mm on the first layer edge (elephant-foot chamfer), larger on
  vertical corners (stress, nicer print). Keep the radius smaller than half the thinnest adjacent
  wall (design rule: SolidCraft does not enforce it, section 9).
- **Min feature**: text/emboss >= 0.6 mm deep, 1 mm line width; pins >= 3 mm diameter.
- **Snap-fits / lids**: lip height 1.5-2 mm, 0.2 mm clearance, draft the lead-in.
- **Machining/CNC**: inside corner radius >= tool radius, pocket depth <= 3x tool diameter, keep
  tolerances realistic; sheet metal via the sheet commands (`find_commands {query:"sheet"}`, and
  `skill_reference {"skill":"solidcraft-sheetmetal"}`).
- Put the print-critical numbers in the summary you return (wall, clearance, hole diameters).

## 7. Save and export

- **Native**: `save {path}` (batch step) or `call_command file.save_as {path}` writes a `.sc` design
  container (a ZIP of six files; the default since 0.53.0). A `.json` path (or `format:"json"`)
  writes plain JSON (git friendly; `solidcraft-cli textconv` prints any design as text for `git diff`).
  `.solidcraft` files from earlier releases still open and keep their name on Save; do not create new
  ones. Without `path` it saves to the design's current file. Overwriting leaves `<name>.bak`. A file
  changed by another program since it was opened is refused unless `overwrite:true`. `file.save_as` to a
  name that opens as another kind (`.step`, `.stl`, `.dxf`) is refused, and so is a folder that does not
  exist (create it first). A save under `/tmp` succeeds with a warning that the file is not kept safe.
- **Path rules** (verified headless: scratch, `--allow-path` and refusals; the rest documented): the server
  only reads and writes inside its folders: the folders of designs opened or saved in this run (inside
  `$HOME` or the temp folder, not hidden; 16 most recent), SolidCraft's recovery folder, the server's
  scratch folder (under the temp folder), and each `--allow-path DIR` (reached in full). Anything else
  fails with `outside the folders this agent may use (...)`, which lists them. Options: `--allow-path DIR`
  (repeatable; a missing folder is ignored with a stderr warning), `--require-allow-path` (refuses to
  start when every `--allow-path` is unusable, verified), `--allow-any-path`; they are part of the MCP
  server's args in the client configuration. A refusal is a permission decision, not an obstacle: do not
  route around it (not through the app's control port, not by copying the scratch file elsewhere on your
  own). Save inside an allowed folder (the scratch folder named in the error is one), tell the user its
  absolute path, and ask them either to add `--allow-path <their folder>` and restart the client, or to
  say explicitly that you may copy the file to the path they want. A folder does not become allowed
  because you name it. Always report the final absolute path and verify the file exists.
- **Export** (`export {path, bodies?, format?, quality?, chord?}`, or `call_command file.export`):
  `.step/.stp` for CAD/CNC, `.iges`, `.stl` (binary) or `.stla` (ASCII), `.3mf` for printing
  (`3mf-tagged` keeps names), `.obj`, `.glb`, OpenUSD (`.usd*`), `.3dm`, `.urdf`/`mjcf`/`sdf` (assemblies
  with joints; not run). Verified: `.step`, `.iges`, `.stl`, `.stla`, `.3mf`, `.obj`, `.glb`, `.usdz`,
  `.3dm`, and `format:"iges"`. Export creates a missing subfolder inside an allowed one. `quality`
  standard/fine/finest or one `chord` in mm for meshes. The same path rules apply. Export only after
  acceptance unless asked up front; export one body per file for multi-part prints (`bodies:["Base"]`).
- **3D printing orientation**: a body exports as it lies in the model. For each body to print:
  `body.print_face {body, point}` on its flat printing face, `body.print_faces` must say
  `all_set: true`, then export STL/3MF with `lay_on_print_faces:true`; the reply's `print_faces`
  lists the bodies laid on Z=0 (verified with 3MF and STL). The flag is refused for other formats
  such as `.step`. `solidcraft-cli script` leaves print-face marks out of the script it writes.
- Import: `open {path}` / `call_command doc.open` takes `.sc` (and `.solidcraft`, `.scprt`, `.scasm`),
  `.step/.stp`, `.iges`, `.3mf/.stl/.obj/.glb/.gltf`, `.3dm`, FreeCAD, DXF/SVG, KiCad and more (documented
  list; `up:"y"` for Y-up STEP). It replaces the design. Insert into the current one with
  `file.insert_step` / `file.insert_mesh`.
- CLI (no MCP needed; separate from the MCP grants, so use it for work the user asked for, in a
  scratch directory, not to get around a refused MCP path). Verified with the recipe B box:
  `solidcraft-cli run design.sc --out part.step` (volume 13367.61 mm3), `--out part.iges`,
  `solidcraft-cli script design.sc --out script.json`, `solidcraft-cli run script.json --out part.stl`,
  `solidcraft-cli run design.sc --param wall="3 mm" --out thick.stl` (volume 19283.52 mm3, the design
  file unchanged), `solidcraft-cli snapshot design.sc --out shot.png --view iso --labels bodies`,
  `solidcraft-cli check design.sc` (drawings), `solidcraft-cli eval design.sc`, `solidcraft-cli thumbnail
  design.sc --out preview.png`. Mesh outputs also take `--quality` or `--chord MM`. A failing timeline
  feature fails the run and writes nothing (documented, not run).

## 8. Show and approve (mandatory final phase)

Every design ends here, after the verify loop. A headless session has no window: the user cannot
see the part until you save it and open the real app on it.

1. **Save** the design to the project directory, or the path the user named, as
   `<descriptive-name>.sc` (e.g. `esp32-case.sc`). If `save` refuses the path (see section 7),
   follow the path rules there: save to an allowed folder and ask the user about `--allow-path`.
   Note the full absolute path and confirm the file exists.
2. **Open SolidCraft on that file**, detached so it does not block:
   `setsid solidcraft /abs/path/part.sc >/dev/null 2>&1 &`
   (from `solidcraft --help` and the packaged desktop file, launch not exercised here:
   `solidcraft [--control PORT] [--sample] [--new-instance] [--read-only] [--safe-mode] [--view
   model|sketch|sheet|render|animation] [design.sc | part.step]` is the desktop app,
   `/usr/bin/solidcraft` (0.77.0 RPM); desktop id `io.tangencylabs.solidcraft` (it was
   `ai.storyteller.solidcraft` before 0.53.0); MIME `application/x-solidcraft` with glob `*.sc`
   plus legacy `*.solidcraft`, so `setsid xdg-open /abs/path/part.sc >/dev/null 2>&1 &` also
   works). The app's MCP control channel is **off for a new install**: it listens (127.0.0.1,
   default 27878 or the next free port) only when Preferences > Assistant > Agents through MCP > "Let AI agents connect"
   is on, or when started with `--control PORT` (documented). `solidcraft-cli mcp` with no flags
   bridges to a running app and otherwise starts headless; per the docs a headless session upgrades
   to the app on the next call only while the design has no work yet. A headless session that
   already has work stays headless, so the saved file is what the user sees. If the server is
   already `Backend: connected to the SolidCraft app`, the user is already watching: save, and
   don't launch a second copy.
3. **Stop and ask.** Give the user the full file path, the key dimensions (envelope, wall, hole
   sizes, volume/mass) and ask them to accept or describe changes. Never continue on your own: no
   STEP/STL/3MF export or handoff before explicit acceptance (unless the user asked for the
   export up front). Silence or a vague reaction is not acceptance.
4. **Loop on changes.** Apply them (prefer `set_parameter` for dimension changes), rerun the
   verify loop for what changed, `save` again (same path), tell the user to reopen/refresh the file
   (close and reopen the app on it if it holds an older copy), and ask again until accepted.
5. **Inside a subagent** (it cannot talk to the user): do steps 1 and 2, then return the file path,
   a short summary, the key dimensions and parameter names, and the plain statement **"awaiting
   user approval"** to the orchestrator, who asks the user and relays changes. Export waits for
   acceptance.
6. **Cleanup**: do not leave app instances you started for testing running. Leave the app open
   on the user's file only for the approval step (that is the deliverable). Remove scratch designs
   and screenshots you created.

## 9. Top gotchas (more in `references/gotchas.md`)

- Never unfiltered `list_commands`/broad `find_commands`; never `body_topology` just to check positions (use `measure`).
- A `still running:` error was not cancelled: use `pending`, never resend (`cancel` is not in the default list).
- **A huge fillet can succeed**: radius 30 on one top edge of a 20 x 20 x 4 plate built with no warning, volume
  1600 to 1212 mm3 (verified): it rolled past a face. Chamfer 30 on the same edge was refused ("largest
  distance that fits is 23.99 mm"), and two opposite edges at radius 3 were refused ("builds at a radius of 2
  mm"). Check volume and face count after every fillet.
- `sketch.dimension` on a circle already placed at the origin needs no extra coincident constraint
  (`sketch.constraint.coincident` wants `a`,`b`; a circle centre created at [0,0] snaps to origin).
- `solid.extrude` takes **every** region by default; select with `profiles:[{point:[x,y]}]`.
- Always pass `operation` on `solid.cylinder`/`solid.box` cuts; cuts that miss report success.
- XZ sketch y is **-Z**; a hole drills from the face nearest the sketch.
- `save`/`export` are path-restricted (`--allow-path`): on a refusal ask the user, don't work around it.
- Fillet outside edges before shell; round the rim of the removed face after it. Fillets between curved
  faces now shell (verified on a filleted cylinder). Mirror/pattern nesting works (list the original too).
- Expression dimensions must stay > 0 over the parameter's allowed range; a plain number never
  follows a parameter.
- Repeated `body_name`s are silently renamed (verified: a second box named `Cube` became `Body2`); read names from `created_bodies`.
- `new_design` and `open` discard unsaved work; ask when the session has features.
- `delta: true` on `call_command` or `batch` (or server-wide with `--step-mode`) reports what the change did: on recipe A a parameter change to L = 30 mm reported +2500 mm3 (verified).
