# SolidCraft gotchas

## Tool behaviour
- Default MCP surface (0.66.0) is 9 core tools. `list_commands` unfiltered is about 1.1 MB (use
  `find_commands`, `limit` 1-25; the reply gives `total`); `body_topology` is about 25 KB for the 48-edge box
  of recipe B and grows with the body: last resort.
- Only the 9 core tools are listed by default (`screenshot` is one of them on 0.66.0). `set_parameter`,
  `export`, `save`, `open`, `new_design` and `undo` are not: use them as batch steps or as commands. As batch
  steps: `set_parameter`, `export`, `save`, `open`, `new_design`, `undo`, `redo`, `measure`, `inspect_design`,
  `crash_reports`. Not batch steps: `screenshot`, `body_topology`, `batch`, `pending`. As commands:
  `file.save`, `file.save_as`, `file.export`, `doc.open`, `file.new`, `edit.undo`. A picture without the
  tool: `solidcraft-cli snapshot design.sc --out shot.png --view iso --labels bodies`.
- `still running:` errors mean the request is queued or running and was NOT cancelled. Use `pending`
  (waits up to 60 s) and `running` (instant); never resend, or the change applies twice. The `cancel` tool
  is not in the default nine on 0.66.0 (not run).
- A bridged server (connected to the app) returns the full app window from `screenshot` unless you pass
  `source:"model"`, and `view` moves the user's camera (documented, not run). Headless renders are model
  renders: `screenshot {source:"model", view:"iso", labels:"bodies"}` returned a labelled PNG on 0.66.0;
  `source:"window"` returns an error headless.
- `new_design`/`open` discard unsaved changes; ask first if the session already has features.
- A batch with an unknown parameter is refused before any step runs (verified on 0.66.0: `solid.hole {diameter:"4 mm", bogus:1}` gave `ok:false`, `not_run:[0]`, `rolled_back:true`).
- `delta: true` on `call_command` or `batch` (or server-wide with `--step-mode`; 0.60.0 notes) reports what the command changed: on recipe A a parameter change to L = 30 mm reported +2500 mm3 (verified).
- The session is chosen when the MCP server starts: a server started while the app is not listening
  is headless, and (documented) upgrades to the app on a later call only while the design has no
  work yet. The app's control channel is off in a new install ("Let AI agents connect" in
  Preferences, or `solidcraft --control PORT`).
- `save` and `export` are confined to the server's folders (error: "outside the folders this agent
  may use ... allow another folder with `--allow-path DIR`"). That is a permission boundary: save in
  an allowed folder, give the user the path and ask them to add `--allow-path` (or to authorise a
  copy). Do not bypass it through another interface. Verified on 0.66.0 for `file.export` and `file.save_as`
  to folders outside the allowed set, both without `--allow-path`.
- Subagents share the session's one MCP design; for parallel work use separate `solidcraft-cli`
  scripts in a scratch directory (`solidcraft-cli run script.json --out part.step`) when the user
  has asked for that work, instead of the shared session.

## Sketching
- `sketch.constraint.coincident` needs `a` and `b`; a shape drawn exactly on the origin or another point
  already snaps to it (connect defaults to true), so you rarely need it.
- `sketch.rectangle.center` adds 2 construction diagonals (`l5`, `l6`): corners join 3 lines, so
  `sketch.fillet {point}` is refused on 0.66.0 (error: "`a` must be a line"); use `sketch.fillet
  {a:"l1", b:"l4", radius}` (verified) or the 3D fillet.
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
- Fillet before shell. Exceptions: the rim of a removed face (round after), fillets between two curved faces
  (shell first; the inner corner stays sharp).
- Fillet/chamfer picks snap to the nearest edge and are refused beyond 5% of body size; one pick takes a tangent chain.
- A mirror or pattern feature cannot be listed in another mirror/pattern's `features`; pattern the original,
  or mirror `bodies`. `solid.mirror features:[...]` copies only the listed features (a later cut is left out).
  Put joins before the cuts that must stay open: a pattern of a join repeats that join.
- A full circular pattern keeps COM on the axis: verify bolt-circle radius with a top screenshot.
- `Boolean retry:` warning: the geometry may be wrong with no error; verify volume. Start cutters ~1 mm past
  the faces they pierce, sink joins ~1 mm into the body.
- Repeated `body_name` is renamed silently (`Body1`) so `targets` reach only the first (verified on 0.66.0:
  a second box named `Cube` came back as `Body1`, the first stays `Cube`).
- `gear.edit` renames the gear body (verified: `Body2` became `Body3`); read the name from the reply.
- `model.select {kind, mode:"one"}` is refused when several faces match (verified: the six planes of recipe A); use `mode:"all"`, or narrow the match with `type`, `normal` or `axis`.
- `solid.hole` drills from the face nearest the sketch: hole sketch on the face it starts from.
- Expressions have no `if` or comparisons; use `floor mod min max sign`.

## Files
- `.sc` (default for new designs since 0.53.0) is a ZIP container (six files on 0.66.0:
  `document.json`, `container.json`, `cache/model.json`, `cache/bodies.bin`, `cache/thumbnail.json`,
  `cache/thumbnail.png`). `.solidcraft` from earlier releases still opens and keeps its name on Save.
  `.json` path or `format:"json"` saves plain JSON (git-friendly; not run on 0.66.0). Overwriting leaves
  a `.bak` (verified on 0.66.0).
- STEP from Y-up systems opens on its back: `open {path, up:"y"}`.
- 3MF/STL/OBJ import gives mesh bodies (not parametric); keep the native design as the source.
- 3D print orientation: `body.print_face` per body, `body.print_faces` `all_set:true`, export with
  `lay_on_print_faces:true`; otherwise the body is written as it lies.
- IGES: `file.export` writes `.iges` by extension (verified via the CLI, `solidcraft-cli run design.sc --out part.iges`, on 0.66.0; the `format` enum of `file.export` does not list it).
