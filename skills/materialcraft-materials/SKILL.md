---
name: materialcraft-materials
description: "Build procedural PBR materials as node graphs in MaterialCraft (ArtCraft's Substance-Designer-class material designer, via the `materialcraft` MCP server (mcp__materialcraft__*) or `materialcraft-cli`). Use whenever the user mentions MaterialCraft or the materialcraft MCP tools, or asks for a procedural or tileable material/texture (brick, wood, metal, fabric, ground), PBR maps (base color, normal, roughness, metallic, height, ambient occlusion), a node graph, exposed material parameters, SBS packages, or to export maps to an engine or hand a material to TextureCraft (.mcmat). Covers graph setup, nodes and wiring, render-and-verify, save, show-and-approve and export. Belongs to MaterialCraft: painting a material onto a 3D model goes to texturecraft-painting, photo textures to photocraft-images, scene-level look dev outside these apps is out of scope."
license: MIT
metadata:
  author: dnviti
  version: "1.2.1" # x-release-please-version
---

# MaterialCraft procedural materials

MaterialCraft is an open-source, node-based material designer (in active development). A package (`.sbs`, or
a self-contained `.mcraft` ZIP) holds graphs of nodes; a graph's Output nodes (usages Base color, Normal,
Roughness, Metallic, Height, Ambient occlusion, ...) make a PBR material. Everything is an engine command;
you drive it with the `materialcraft` MCP server (the open window or a headless engine) or `materialcraft-cli`.

Facts below are anchored to **MaterialCraft v0.5.0** (release tag `v0.5.0`) and to the installed 0.5.0
`materialcraft-cli` (`mcp` `tools/list`, `commands`, `nodes`, and a headless build/publish/export run in a
scratch folder, and a headless `material_export` and `publish` file loaded in TextureCraft 0.7.3; see section 6). Trust the live tool output over this text.

- Command ids and params worth knowing: `references/command-catalog.md`
- Siblings: `texturecraft-painting` (paint the result on a mesh), `photocraft-images` (photo-based textures),
  `solidcraft-cad` (the 3D model itself).

**A material has a character; the default one is the template.** Left alone you will leave the template's flat
grey and call it a material. Decide first what the surface is made of and how it was made or worn (rolled
steel with a hammered finish, hand-painted plaster, rain-stained sandstone), what scale it reads at, and what
the rule is (e.g. only two value steps in the height, roughness never uniform). Brand or user direction wins.

## 0. Tools and file access

MCP tools (v0.5.0, 21 in `tools/list` of a headless session): `graph_new {template?, name?, size?}`, `library_list
{filter?, category?}`, `node_add {def, params?, connectFrom?, at?}`, `node_connect {from, fromPort?, to,
toPort?}`, `node_param {id, param, value}`, `command_list {filter?}`, `command_run {id, params?}`,
`command_batch {steps:[{id,params}]}` (stops at the first error), `session_inspect {}`, `agent_folders`,
`view_render {scene?, view?, node?, width?, height?, yaw?, pitch?, hq?, full?, tiling?, displacement?}` (PNG up
to 2048), `package_open {path}`, `package_save {path?}`, `bitmap_import {path, name?}`, `outputs_export {dir,
format?, depth?, size?, outputs?, pattern?, graph?, colorSpaces?}`, `material_export {path, graph?}`.
Window-only (they act on the open window): `view_screenshot`, `ui_screenshot`, `ui_inspect`, `ui_menu_invoke`,
`ui_input`. Tools may be deferred: load their schemas first.

- **Only the aggregated ArtCraft server?** If the tools above (`graph_new`, `node_add`, ...) are not exposed directly but
  `craft_list_apps`, `craft_find_tools {app, query}`, `craft_describe_tool {app, tool}` and
  `craft_call_tool {app, tool, arguments}` are (Launcher's "AI agents" server), take the app id from
  `craft_list_apps {}`, search with `app` set to it (`query:"export"`), describe the tool, then call it with the
  same tool names and arguments as listed here. If it answers that agents are turned off, tell the user to
  enable Launcher > Settings > AI agents (`Let AI agents use Craft apps`); never flip that switch yourself. The
  gateway starts an app on the first call, and an app takes agents into its open window only with the `AI-MCP`
  flag on. The gateway design is documented in `storytold/craft-ai-integrations` `docs/CRAFT-AI-MCP.md` (read
  from the default branch, not run here); MaterialCraft's tools through the gateway were not exercised.
- **Window or headless.** `materialcraft-cli mcp` sends each call to the open window while agents may use MaterialCraft (Edit > Preferences > AI Agents > Let AI agents use this window; with the suite's AI-MCP flag, ArtCraft Launcher > Settings > AI agents instead). Files are then opened and saved only in the agent folders (`agent_folders` lists them; `Documents/ArtCraft/Agents/MaterialCraft` by default). The roots do not change them; they replace them only in a session without a window. While MaterialCraft is closed, `--when-closed launch|headless|error` (or that page's choice) decides: open it, work without a window, or report an error. Otherwise (agents may not use the window), and with `--headless`, the session has no window and file access only below the roots, under the root rules below. `--bridge` is deprecated. `materialcraft-cli --help` lists the flags (`mcp --help` is rejected by 0.5.0). Only `--headless` was run here; window routing was not exercised.
- **File access is by roots.** `materialcraft-cli mcp --read-root DIR --write-root DIR` (also spelled
  `--automation-read-root/--automation-write-root`; repeat for more). Paths in tools are **relative to the
  root, forward slashes, no `..`**. Without a root the server still builds graphs and renders, but every file
  tool answers `file access is not granted: start the server with --read-root/--write-root`. If a path is
  refused, move the files into a granted folder or tell the user once to widen the roots (re-register the
  MCP server); never edit their config yourself. Do not switch to `materialcraft-cli run/export` or the
  bridge just to get around a refusal: use the CLI only when the user asked for it or authorized work in a
  scratch folder.
- `command_run` never opens dialogs, and engine commands that take host paths (`file.save`, `file.open`,
  `file.export`, `file.exportMaterial`...) are refused with a pointer to the workspace tools above. Use the
  tools, not those commands.
- A new session already holds an unsaved **"Atomic sample"** package with a graph (index 0); `graph_new` adds
  your graph beside it and opens it. After `package_open`, check `session_inspect` for which package/graph is
  open (`graph.open {graph: name|index}`), and `package_save {path}` always with a path.
- Undo: `command_run edit.undo`. Each automation call is its own undo step.

## 1. Workflow

1. **Brief**: surface, scale (physical size), tiling, resolution (256-2048 for iteration, final 2048/4096),
   destination (engine, TextureCraft, web), required maps, colour space expectations (normals OpenGL Y+).
2. **Plan**: the graph in a few lines (sources -> shaping -> outputs), the exposed knobs, the character and rule.
3. **Build**: `graph_new {template:"pbr", name, size}`, then adjust the Output chain's source nodes, then add
   shaping nodes, then expose parameters.
4. **Verify loop** after each block (section 3). 5. **Save** the package, then **Show and approve** (section 5).
6. **Export** maps or `.mcmat` only after acceptance (section 6), unless asked up front.

Scale to the request: a clean painted-metal sheet is a handful of nodes, not a 60-node graph.

## 2. Building blocks

- **Templates** (`graph.templates`, verified in 0.4.1): `empty`, `pbr` (six uniform nodes feeding Outputs
  basecolor, normal, roughness, metallic, height, ambientocclusion), `atomics` (the Atomic sample). Older docs
  and README mention `bricks`, `wood`, `stone_tiles`... and `materialcraft-cli new wood`: **they do not exist
  in 0.4.1** (`unknown template` error).
- **Node library (0.4.1)** = 24 atomic nodes plus 5 graph items: `uniform`, `bitmap`, `svg`, `text`, `blend`,
  `blur`, `directional_blur`, `sharpen`, `levels`, `curve`, `hsl`, `gradient_map`, `gradient_dynamic`,
  `grayscale_conversion`, `channels_shuffle`, `normal`, `emboss`, `distance`, `warp`, `directional_warp`,
  `transformation`, `fx_map`, `pixel_processor`, `value_processor`; graph items `input_color`,
  `input_grayscale`, `input_value`, `output`, `dot`. There is **no ready noise/brick/wood node**: patterns come
  from `fx_map` (placement of a pattern graph), `pixel_processor`/`value_processor` (function graphs), vector
  or bitmap sources (`bitmap_import` then a `bitmap` node, `svg`). `library_list {filter:"brick"}` returns `[]`.
  `file.newAtomicSample` shows a working FX-Map + pixel-function + blend + blur graph to adapt.
- **Wire**: `node_add {def, connectFrom:{node, port?}, params:{...}}` wires into the new node's first input;
  `node_connect {from, to, fromPort?, toPort?}` replaces what fed that input. Ports: `input`, `foreground`,
  `background`, `mask`, ... from `library_list`. Parameters by id, values: numbers, `[x,y]`, `"#rrggbb"`,
  enum index, curve `[[x,y],..]`, gradient `[[pos,color],..]`, or typed `{t,v}`.
- **Outputs**: Output node params `identifier` (text) and `usage` (enum index: 0 Base color, 1 Normal,
  2 Roughness, 3 Metallic, 4 Height, 5 Ambient occlusion, 6 Emissive, 7 Opacity; `library_list
  {filter:"output"}` lists all). Colour outputs use `color_mode:true` on uniform/pixel nodes, data maps false.
- **Expose** a knob: `command_run graph.exposed.add {label, bind:{node, param}}` returns `{id}` (verified: the id
  is the bound parameter's name, e.g. `color`); `graph.exposed.set {id, value}`; presets with
  `graph.preset.save/apply`. Exposed ids are the keys for `graph.exposed.set`, `material.cook {values}`, `materialcraft-cli cook/export --set`, and for TextureCraft's linked sliders. `material_export` takes no `values`: set them in the graph before exporting.
- **Size and format**: `graph.size {width,height}` (powers of two, 16..8192), `graph.format {format:u8|u16|f16|f32}`,
  `graph.seed`, `graph.context {physicalSize, tiling}`; node-level base params via `graph.node.base`.
- **Organize**: `graph.frame.add`, `graph.comment.add`, `graph.node.rename`; name every output and knob.
- **Tileable by design**: noises/patterns tile on whole-number lattices; do not break tiling with
  non-tiling transforms (`transformation` offset is fine, arbitrary rotations/scales may not be).

## 3. Verify loop (mandatory)

After each block:
1. **Numbers**: `session_inspect` (nodes with `def`, `params`, cook `errors`/timings/mean values, connections,
   exposed inputs, `package.warnings`); `command_run graph.cook` returns per-node timings and errors. Look for
   an Output with no input, a cook error on a node, the wrong graph open, means that read flat (a
   roughness stuck at 0.5).
2. **Look**: `view_render {scene:"sphere", width:512, height:512}` (scenes `rounded_cube cube sphere cylinder
   plane torus material_ball`; `hq:true` adds ambient occlusion and a key light, `full:true` cooks at full
   size, `displacement` sets relief depth) and the 2D view of one node: `view_render {view:"2d", node:id}`.
   Check on `plane` with `tiling:3` for visible repeats and seams, check scale against the physical size, check
   the height reads as relief, normals not inverted, no banding at 8 bits.
3. Fresh-eyes review (anything beyond a small edit): a fresh subagent with clean context gets the renders
   (sphere, plane tiled, key node views), the plan with the character and rule, and the default tells;
   it plays material artist who did not make this and lists what looks like a template or tiling/readability
   failure, ordered by severity with a one-line fix direction each; no praise. Fix the severe ones; report
   what you skip. Inside a subagent, return the inputs to the orchestrator.

Default tells: uniform grey outputs, the same blur on every map, a height that is only the base colour,
metallic as a soft gradient, visibly repeating blobs, no wear logic, normal strength cranked to hide a flat height.

## 4. Save

`package_save {path:"name.sbs"}` (native SBS XML plus an adjacent `resources/` folder; bitmaps live there) or
`.mcraft` (self-contained ZIP; saved and reopened fine in 0.4.1 even though one 0.4.1 doc says `.mcraft` was
removed). Descriptive names; never replace the user's package unless asked. The headless session is lost when
the server stops: save before finishing.

## 5. Show and approve (mandatory final phase)

The headless session has no window, so the user cannot see the graph until the real app opens the file.

1. **Save** the package in the project folder (absolute path noted) and write a preview render beside it.
2. **Open MaterialCraft on that file, detached** (`/usr/bin/materialcraft`, desktop entry `materialcraft %F`):
   `setsid materialcraft /abs/path/material.sbs >/dev/null 2>&1 &`. MIME `application/x-materialcraft` is
   registered for `*.mcraft` only, so do not rely on `xdg-open` for `.sbs`. If the user already runs the app with
   `--control`, tell them to reload instead of starting a second copy. Do not leave an instance you started
   running unless asked.
3. **Stop and ask**: full path, accept or describe changes. No final export or hand-off before explicit
   acceptance; silence or a vague reaction is not acceptance.
4. **Loop on changes**: apply, re-verify what changed, save, reopen/reload, ask again.
5. **Inside a subagent**: do steps 1-2, return paths, a short summary (graph size, outputs, exposed inputs) and
   state **awaiting user approval**.

## 6. Export (after acceptance)

- **Maps**: `outputs_export {dir, format: png|jpg|tga|bmp|webp|exr|hdr, depth: 8|16|32, size, pattern?, outputs?,
  colorSpaces?}` cooks at full size and writes one file per Output (verified names: `<graph>_basecolor.png`,
  `_normal`, `_roughness`, `_metallic`, `_height`, `_ambientocclusion`). Default colour space: sRGB for colour usages,
  raw for data; `colorSpaces:{normal:"linear"}` overrides. Use 16-bit for height/normal; EXR/HDR for float.
- **Portable material for TextureCraft**: `material_export {path:"name.mcmat", graph?}` (verified on 0.5.0:
  returns `{"bytes":N,"path":...}`). `values` is rejected (`unknown field \`values\`, expected \`path\` or
  \`graph\``), so exposed-parameter values cannot be passed to this tool; set them in the graph first.
- **Hand-off (verified 0.5.0 -> TextureCraft 0.7.3; the `publish` route also on 0.7.4)**: both routes below gave a `.mcmat` that TextureCraft 0.7.3 `material_load {path}` loaded (headless `texturecraft-cli mcp`, after `project_new {mesh:"crate"}`):
  - `material_export {path:"via_mcp_export.mcmat"}` from a headless `materialcraft-cli mcp` session, 1254 bytes: loaded as layer 5.
  - `materialcraft-cli publish hand_off_test.sbs cli_publish.mcmat --graph hand_off_test`, 1254 bytes, same `source.sbs` inside: loaded as layer 7.
  Both have manifest `{"version":3}` and a material link to the graph with six outputs (baseColor, normal, roughness, metallic, height, ambientOcclusion). Not checked: the texture set the layer landed on and the exposed sliders. The 0.4.1 -> 0.6.1 version 2 rejection no longer applies to v3. For an older TextureCraft, export
  maps with `outputs_export` and use them as image layers; the live sliders are lost on that route.
- Verify the export: list the written files, check size/depth (`file`, `identify` or `ffprobe` if available)
  and look at one map. Report absolute paths.

## 7. Gotchas

- Doc/README drift seen in 0.4.1: template names (above), the `.mcraft` statement, and node counts (docs said 30
  main-graph entries; `nodes` lists 29 on both 0.4.1 and 0.5.0): trust `library_list`/`graph.templates`.
- `node_param` returns `null` on success and `no node N` for a bad id; ids come from `session_inspect`.
- Exposed `values` keys are exposed ids, not labels.
- `view_render` is CPU, up to 2048 px: keep drafts at 256-512; `hq`/`full` are slower.
- Cooking is cached by content; an edit re-cooks only what is downstream, but a wrong graph open looks like "my
  edit did nothing".
- Bitmaps: `bitmap_import` returns a resource name for a `bitmap` node's `resource`; treat data maps as linear.
- Cleanup: delete only scratch files you created.
