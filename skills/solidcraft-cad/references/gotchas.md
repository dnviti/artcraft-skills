# SolidCraft gotchas

## Tool behaviour
- Default MCP surface (0.77.0) is 11 core tools. `list_commands` unfiltered returns ids only (36 KB; `compact:false`
  about 1.4 MB): use `find_commands` (`limit` 1-25; the reply gives `total`). `body_topology` is about 25 KB for
  the 48-edge box of recipe B and grows with the body: `faces:"cylinders"` is the small form.
- `set_parameter`, `export`, `save`, `open`, `new_design` and `undo` are not in the core list: use them as batch
  steps or as commands. As batch steps: `set_parameter`, `export`, `save`, `open`, `new_design`, `undo`, `redo`,
  `measure`, `inspect_design`, `crash_reports`. Not batch steps: `screenshot`, `body_topology`, `batch`,
  `pending`. As commands: `file.save`, `file.save_as`, `file.export`, `doc.open`, `file.new`, `edit.undo`. A
  picture without the tool: `solidcraft-cli snapshot design.sc --out shot.png --view iso --labels bodies`.
- `run_script` refuses `file.new` and other tab or layout changes ("run it on its own"), and the `**` operator
  (use `Math.pow`; documented).
- `edit.checkpoint` / `edit.restore_checkpoint` take no `name` key (verified refusal): read their schema, or use
  `edit.undo`.
- `still running:` errors mean the request is queued or running and was NOT cancelled. Use `pending`
  (waits up to 60 s) and `running` (instant); never resend, or the change applies twice. `cancel` is not listed by
  default and is refused headless.
- A bridged server (connected to the app) returns the full app window from `screenshot` unless you pass
  `source:"model"`, and `view` moves the user's camera (documented, not run). Headless renders are model
  renders: `screenshot {}` returns one, `labels:"bodies"` names the bodies; `source:"window"` returns an error
  headless.
- `new_design`/`open` discard unsaved changes; ask first if the session already has features.
- A batch with an unknown parameter is refused before any step runs (`solid.hole {diameter:"4 mm", bogus:1}` gave
  `ok:false`, `not_run:[0]`, `rolled_back:true`).
- `delta: true` on `call_command` or `batch` (or server-wide with `--step-mode`) reports what the command changed:
  on recipe A a parameter change to L = 30 mm reported +2500 mm3 (verified).
- The session is chosen when the MCP server starts: a server started while the app is not listening
  is headless, and (documented) upgrades to the app on a later call only while the design has no
  work yet. The app's control channel is off in a new install ("Let AI agents connect" in
  Preferences, or `solidcraft --control PORT`).
- `save` and `export` are confined to the server's folders (error: "outside the folders this agent
  may use ... allow another folder with `--allow-path DIR`"). That is a permission boundary: save in
  an allowed folder, give the user the path and ask them to add `--allow-path` (or to authorise a
  copy). Do not bypass it through another interface. A missing `--allow-path` folder is only a stderr warning
  (the server refuses to start only when every one is unusable under `--require-allow-path`), so a typo leaves
  the grant silently absent.
- Subagents share the session's one MCP design; for parallel work use separate `solidcraft-cli`
  scripts in a scratch directory (`solidcraft-cli run script.json --out part.step`) when the user
  has asked for that work, instead of the shared session.

## Sketching
- `sketch.constraint.coincident` needs `a` and `b`; a shape drawn exactly on the origin or another point
  already snaps to it (connect defaults to true), so you rarely need it.
- `sketch.rectangle.center` adds 2 construction diagonals (`l5`, `l6`) and point `p5`; `sketch.fillet {point}` on a
  corner skips the construction lines (verified: fillet at `p3`).
- Over-constraining is refused ("neither entity can move to satisfy it"): symmetry already makes two circles
  equal, etc. Read `created` for ids; dimensions share the `k` counter with constraints.
- Slots: after `length` and `width`, 3 dof remain; dimension `origin` to `a1.center` horizontally and
  vertically and `origin` to `a2.center` vertically (for a slot along Y dimension `a2.center` horizontally).
- A sketch dimension that reaches 0 loses its side; keep every distance expression > 0 over the full parameter
  range. A fractional count rounds silently; use `round(n)`.
- Distances are unsigned; draw on the correct side first.
- `sketch.polygon.circumscribed` keeps 1 dof; add `sketch.constraint.polygon` for a regular polygon.

## Features
- `solid.extrude` uses every region by default (a region inside another is a hole). Choose with `profiles`.
- Cuts that miss report success: always compare volume.
- Primitive cuts against curved faces can fail ("planar faces only"): cut with a sketch profile.
- Fillet before shell. Exception: round the rim of a removed face after it (documented: the shell can fail on it).
- Fillet/chamfer picks snap to the nearest edge and are refused beyond 5% of body size (wide on a large body:
  read the reply's `picks` and `warning`); one pick takes a tangent chain.
- Oversized radius: a single-edge fillet can roll past faces and succeed (verified: radius 30 on a 4 mm plate);
  other cases are refused naming the largest that fits. `fit:"reduce"` shrinks it to fit and reports
  `radii_applied`.
- A mirror or pattern made from `features` gives only its copies: list the feature it repeats too
  (`features:["H","Row"]`). Nesting goes 8 deep, except for patterns of `faces` or mirrors of `bodies`
  (documented). `solid.mirror features:[...]` copies only the listed features (a later cut is left out). Put
  joins before the cuts that must stay open: a pattern of a join repeats that join.
- A full circular pattern keeps COM on the axis: verify bolt-circle radius with a top screenshot.
- `Boolean retry:` warning: the geometry may be wrong with no error; verify volume. Start cutters ~1 mm past
  the faces they pierce, sink joins ~1 mm into the body.
- Repeated `body_name` is renamed silently so `targets` reach only the first (verified: a second box named
  `Cube` came back as `Body2`, the first stays `Cube`).
- `gear.edit` renames the gear component (`... Z20` to `... Z24`; the body name stays, verified): pass the
  reply's name next time.
- `model.select {kind, mode:"one"}` is refused when several faces match (verified: the six planes of recipe A); use `mode:"all"`, or narrow the match with `type`, `normal` or `axis`.
- `solid.hole` drills from the face nearest the sketch: hole sketch on the face it starts from.
- Expressions have no `if` or comparisons; use `floor mod min max sign`.

## Files
- `.sc` (default for new designs since 0.53.0) is a ZIP container (six files:
  `document.json`, `container.json`, `cache/model.json`, `cache/bodies.bin`, `cache/thumbnail.json`,
  `cache/thumbnail.png`). `.solidcraft` from earlier releases still opens and keeps its name on Save.
  `.json` path or `format:"json"` saves plain JSON (git-friendly). Overwriting leaves a `.bak`.
- A design with 400 features or more last saved by 0.74.0 or older can rebuild some bodies differently: copy the
  file before opening it (0.75.0/0.76.0 release notes; not reproduced).
- STEP from Y-up systems opens on its back: `open {path, up:"y"}`.
- 3MF/STL/OBJ import gives mesh bodies (not parametric); keep the native design as the source.
- 3D print orientation: `body.print_face` per body, `body.print_faces` `all_set:true`, export with
  `lay_on_print_faces:true`; otherwise the body is written as it lies.
- IGES: `file.export` writes it by extension or `format:"iges"` (both verified), although the parameter notes'
  format list omits it.
