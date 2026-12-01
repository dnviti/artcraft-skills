---
name: texturecraft-painting
description: "Paint and texture 3D models in TextureCraft (ArtCraft's Substance-Painter-class 3D texture painter, via the `texturecraft` MCP server (mcp__texturecraft__*) or `texturecraft-cli`). Use whenever the user mentions TextureCraft or the texturecraft MCP tools, or asks to texture, paint or weather a 3D model or prop (glb, gltf, fbx, obj, usd, stl), PBR texture sets, layers with masks, smart materials, edge wear or dirt from baked mesh maps (ambient occlusion, curvature), UDIM tiles, decals, a path-traced render of the textured model, or to export textures for an engine (glTF, Unreal, Unity, Godot, Blender) or the textured mesh. Also .tcraft projects. Covers project setup, bake, layer stack, painting, verify-by-render, save, show-and-approve and export. Belongs to TextureCraft: building a tileable procedural material goes to materialcraft-materials, modelling the mesh to solidcraft-cad, photo retouch to photocraft-images."
license: MIT
metadata:
  author: dnviti
  version: "1.0.0" # x-release-please-version
---

# TextureCraft 3D texture painting

TextureCraft is an open-source 3D texture painter (in active development). A project (`.tcraft`, lossless)
holds a mesh, one **texture set per material** (each with PBR channels), a layer stack per set (fill, paint,
folders, masks, generators, filters), baked mesh maps and cameras. Every action is an engine command. You drive
it with the `texturecraft` MCP server (headless engine) or `texturecraft-cli`.

Facts below are anchored to **TextureCraft v0.6.1** (release tag `v0.6.1`, its `docs/control-protocol.md` and
`docs/features.md` at that tag) and to the installed 0.6.1 `texturecraft-cli` (`tools/list`, `commands`, and a
project/bake/paint/render/export workflow run in a scratch folder). v0.6.1 is an updater-only patch release on
top of 0.6.0. Trust live tool output over this text.

- Command ids and params worth knowing: `references/command-catalog.md`
- Siblings: `materialcraft-materials` (procedural materials; see the hand-off caveat in section 6),
  `solidcraft-cad` (the model), `photocraft-images` (2D texture sources and retouch).

**Surfaces have a history; the default one is the smart material.** Left alone you will fill a base colour,
add "Edge Wear" and "Dirt in Cavities" at default strength and call it done. Decide what the object is made of,
how it was made and used (a hand-poured ceramic, a crate dragged across gravel), where wear really collects,
and a rule (e.g. no dirt on top faces, only two paint colours). Brand or user direction wins.

## 0. Tools and file access

Headless MCP tools (v0.6.1, 18 of the 22 in `tools/list`): `project_new {mesh?, name?, resolution?, template?}`
(built-in mesh), `project_open {path}` (a `.tcraft` or a mesh file), `mesh_import {path, resolution?}`,
`mesh_reimport {path?, preserveStrokes?}`, `project_save {path?}`, `bake {maps?, resolution?, cpu?, ts?}`,
`bake_mesh_add {path, cage?}` (high-poly or cage), `paint_stroke {points, color?, size?, hardness?, roughness?,
metallic?, height?, viewport?}`, `resource_import {path}`, `material_load {path}`, `material_save {path, layer?, name?}`,
`textures_export {dir, preset?, format?, padding?, size?, ts?}`, `mesh_export {path, format?}`, `viewport_render
{width?, height?, view?, yaw?, pitch?, samples?, bounces?, cpu?}` (PNG up to 2048), `session_inspect {}`,
`command_list {filter?}`, `command_run {id, params?}`, `command_batch {steps:[{id,params}]}` (stops at first error).
Bridge-only: `viewport_screenshot`, `ui_screenshot`, `ui_inspect`, `ui_menu_invoke`. Tools may be deferred.

- **Only the aggregated ArtCraft server?** If the tools above (`project_new`, `bake`, ...) are not exposed
  directly but `craft_list_apps`, `craft_find_tools {app, query}`, `craft_describe_tool {app, tool}` and
  `craft_call_tool {app, tool, arguments}` are (Launcher's "AI agents" server), take the app id from
  `craft_list_apps {}`, search with `app` set to it (`query:"bake"`), describe the tool, then call it with the same
  tool names and arguments as listed here. If it answers that AI agents are turned off, tell the user to enable
  Launcher > Settings > AI agents; never flip that switch yourself. The four `craft_*` schemas were read from
  `craft-ai-mcp --stdio`; TextureCraft's tools through it were not exercised.
- **File access is by roots**: `texturecraft-cli mcp --read-root DIR --write-root DIR` (also spelled
  `--automation-read-root/--automation-write-root`). Tool paths are **relative to the root, forward slashes,
  no `..`**. Without roots, `project_new`, painting, baking and rendering work, but every file tool answers
  `file access is not granted: start the server with --write-root/--read-root`. If refused, put files in a
  granted folder or tell the user once to widen the roots (re-register the MCP server); never edit their
  config yourself. Do not switch to `texturecraft-cli run/export` or the bridge just to get around a refusal:
  the CLI route is only for when the user asked for it or authorized scratch work.
- `command_run` never opens dialogs; commands with host paths (`file.open`, `file.save`, `resource.import`,
  `material.save`, ...) are refused with a pointer to the workspace tools above. Use the tools. (`file.exportTextures`
  and `file.exportMesh` also take paths: use `textures_export` and `mesh_export`.)
- Undo: `command_run edit.undo {steps?}`; `edit.history` lists steps.
- GPU: baking and path tracing use the GPU when there is one (`bake` returns `tracer`); `cpu:true` forces CPU.
  `texturecraft-cli render` needs a GPU or software adapter.

## 1. Workflow

1. **Brief**: asset, style (stylised/realistic), target engine and channel layout, resolution per set
   (1024-2048 typical; 4096+ for hero props), references, existing UVs. Ask only what you cannot infer.
2. **Safe start**: meshes are only read; work in a `.tcraft` inside the write root. Check UVs: built-in
   meshes have them; imported meshes get generated UVs when missing (release doc, not exercised). Overlapping
   or flipped UVs break baking and painting: say so.
3. **Plan**: texture sets (one per material), the layer stack per set (bottom to top: base materials, large
   variation, wear, dirt, details, decals), the mesh maps needed, the character and the rule.
4. **Create**: `project_new {mesh:"crate", resolution:1024, name}` or `project_open`/`mesh_import {path}`.
   Verified: the `crate` built-in made **three** texture sets (Crate, Lid, Handle), each with an empty paint layer.
5. **Bake** mesh maps before generators/smart materials: `bake {maps:["ambientOcclusion","curvature"], resolution}`
   (an unknown id fails with `unknown mesh map`; `bake.settings` for ray settings; `ts:"all"` for every set).
   High-poly detail: `bake_mesh_add {path}` first.
6. **Build layers**, **verify** (section 3), **save**, **Show and approve** (section 5), then **export** (section 6).

Scale to the request: one prop and one wear pass, not forty layers.

## 2. Building blocks

- **Active texture set**: commands act on it (`textureSet.select {ts}`, `textureSet.list`). A layer made on one set
  does **not** appear on the others: verified, a base fill added once coloured only the Crate set while the Lid
  stayed grey. Replicate with `layer.instantiateAll {layer, copy?}` (linked instances) or repeat per set.
- **Layers**: `layer.add.fill {name, color, roughness, metallic}`, `layer.add.paint`, `layer.add.group`,
  `layer.add.image {name: <resource name>, channel?, projection?: uv|triplanar|planar, scale?}`,
  `layer.blend {layer, channel|all, mode, opacity}`, `layer.fill.set {layer, channel, color|value|procedural|image,
  ...}` (only on fill layers), `layer.fill.projection`, `layer.move/duplicate/rename/select/visible`.
- **Masks and effects**: `mask.add.black|white|colorSelection`, `effect.add.generator {generator: edgeWear|dirt|
  thinAreas|curvature|ambientOcclusion|position|direction, level, softness, noise, invert, mode, target?: mask|content}`
  (verified on a black mask after `bake`), `effect.add.levels/filter/fill/paint/compare/anchor`, `effect.set`, `filter.list`.
  `layer.set {heightMask, geometryMask}` limit a layer by height or mesh part.
- **Smart materials and masks**: `material.list` (ids such as `steel`, `copper`, `brass`), `material.apply {material}`,
  `mask.smart.list` (`edge_wear`, `dirt_cavities`, `dust_top`, `rust_leaks`, `scratches`, `paint_chips`, ...),
  `mask.smart.apply {name}` (verified they run and return the layer). Smart materials need baked maps for their
  generators: bake first, then tune `level`/`softness` per object instead of leaving defaults.
- **Painting**: `paint_stroke {points:[[x,y],..] viewport pixels, viewport:[w,h], color, size, hardness, roughness,
  metallic, height}` paints with the paint tool on the selected paint layer (or its mask). Find where the mesh is on
  screen with `viewport_render` at the same size and pass that size as `viewport`. Verified: a 3-point stroke at
  `viewport:[512,512]` landed where expected on the rendered crate. Also `tool.select`, `tool.brush`
  (preset ids from `brush.preset.list`), `tool.stroke`, `tool.strokeUv {points:[[u,v]..]}` (paint in UV space,
  better for exact placement), `tool.click`, `tool.stencil`, `layer.add.decal {image,...}`, `resource.text` for text.
  Symmetry: `tool.brush {symmetryX..}`. Pen tilt/pressure are not available headless.
- **Images**: `resource_import {path}` returns the resource name **including the extension** (`clay_basecolor.png`);
  `layer.add.image {name:"clay_basecolor.png"}` (verified; `name` without the extension fails `no resource`).
- **Channels/sets**: `textureSet.resolution {ts, resolution}`, `textureSet.channel.add/remove`, `textureSet.settings
  {normalFormat: openGl|directX}`, UDIM via `textureSet.uvTiles`, `textureSet.tile.resolution`.
- **Cameras and display**: `camera.set/add/select`, `display.set {environment, exposure, toneMapping, ...}`,
  `viewport.view {mode: material|uvChecker|mask|<channel>|map:<id>}`.
- **Reuse**: `material_save {path:"x.tcmat"}` saves a layer/folder as a smart material; `material_load {path}`;
  project templates `project.templates`, `project.template.save`; `brush.preset.save/load`.

## 3. Verify loop (mandatory)

After each block:
1. **Numbers**: `session_inspect` (texture sets with resolution/channels/baked maps, the layer stack top to bottom
   with fill sources, masks, effects and painted tile counts, history) and `command_run layer.list`. Look for the
   wrong active set, a layer on one set only, a generator with no baked map behind it, a mask left black or
   white, `pendingTiles` still non-zero.
2. **Look**: `viewport_render {width:768, height:768, yaw, pitch}` from at least three angles (front, back/side,
   a close view of the wear areas); `view:"2d"` shows the UV layout; `viewport.view {mode:"map:ambientOcclusion"}`
   or `mask` to inspect maps and masks. For the final look, `samples: 64-256` path traces (slower; GPU).
   Check seams, UV stretching, wear in believable places, dirt direction, roughness/metal contrast, and that the
   back and the underside are textured too.
3. **Exports**: after `textures_export`, list the written files, check size/depth and look at base colour and
   normal (a flat normal map means the height channel is empty).
4. **Fresh-eyes review** (anything beyond a small edit): a fresh subagent with clean context gets the renders
   (three angles plus a close view), the plan with the character and rule, and the default tells; it plays
   a texture artist who did not make this and lists what looks like a smart-material preset or uniform wear,
   seam/stretch problems and map issues, ordered by severity with a one-line fix direction each; no praise.
   Fix the severe ones; report what you skip. Inside a subagent, return the inputs to the orchestrator.

Default tells: the same wear intensity everywhere, edge wear on every edge including ones nobody touches, dirt
that is uniform noise, all metals the same roughness, a painted-on decal with no wear, nothing on the back.

## 4. Save

`project_save {path:"name.tcraft"}` (relative to the write root). Descriptive names; never replace the user's
project unless asked; keep the source mesh untouched. The headless session is lost when the server stops: save
before finishing. Bake caches live in the project file, so it is large; keep scratch bakes at low resolution.

## 5. Show and approve (mandatory final phase)

The headless session has no window, so the user cannot see the work until the real app opens it.

1. **Save** the `.tcraft` in the project folder (absolute path noted) with a few preview renders beside it.
2. **Open TextureCraft on that file, detached** (`/usr/bin/texturecraft`, desktop entry `texturecraft %F`, MIME
   `application/x-texturecraft` for `*.tcraft`): `setsid texturecraft /abs/path/project.tcraft >/dev/null 2>&1 &`
   (the MIME type is registered, so `xdg-open` should work too; not exercised). If the user already runs it with `--control`, tell them to reload
   instead of starting a second copy. Do not leave an instance you started running unless asked.
3. **Stop and ask**: full path, accept or describe changes. No texture export, mesh export or handoff before
   explicit acceptance; silence or a vague reaction is not acceptance.
4. **Loop on changes**: apply, re-verify, save, reopen/reload, ask again.
5. **Inside a subagent**: do steps 1-2, return paths and a short summary (sets, resolution, layers, bakes) and
   state **awaiting user approval**.

## 6. Export (after acceptance)

- **Textures**: `textures_export {dir, preset?, format?, padding?, size?, ts?}`. Presets from
  `command_run export.presets`: `Document channels + Normal + AO` (default), `glTF PBR Metal Roughness`,
  `Unreal Engine (Packed)`, `Unity HDRP (Mask Map)`, `Unity Standard (Metallic Smoothness)`,
  `Blender (Principled BSDF)`, `Godot 4 (ORM)`, `OpenPBR (separate maps)` and more; `export.plan {preset}` lists
  the files without writing. Verified: default preset wrote `<project>_<set>_<channel>.png` for every set
  (baseColor, metallic, roughness, height, normal); an unknown preset fails with `unknown export preset`.
  Formats png jpg tga tif bmp webp exr hdr; padding `none|dilation|infinite`; `ts` selects texture sets
  (index, list, `"all"`, `"selected"`). `textures_export` has no colour-space or normal-format argument: for
  DirectX normals set `textureSet.settings {normalFormat:"directX"}` before exporting (command from the tool
  list, not exercised), and expect sRGB colour maps for 8/16-bit files (release docs).
- **Mesh with textures**: `mesh_export {path:"out.glb"}` (obj, glb, usda, usdc, usdz; verified glb).
- **Hand-off from MaterialCraft (verified caveat)**: a `.mcmat` from MaterialCraft 0.4.1 has manifest
  `version: 2` and TextureCraft 0.6.1 rejects it (`MaterialCraft material version 2 (this version reads up to 1)`);
  its `.mcraft` loader also failed on a 0.4.1 `.mcraft`. Route that works: export maps from MaterialCraft, then
  `resource_import` + `layer.add.image` (base colour) and `layer.fill.set {channel:"normal", image, normalFormat:
  "openGl"}` on a fill layer. Live exposed sliders (`material.link.*`) only work for a `.mcmat` this version can read.
- Report absolute paths; verify files and look at one map.

## 7. Gotchas

- Texture sets are per material: layers, bakes and paint are per set; check `textureSet.list` after import.
- Generators and smart materials use baked mesh maps: no bake means flat or empty masks.
- `layer.fill.set` needs a fill layer selected (`not a fill layer` otherwise).
- `paint_stroke` coordinates are viewport pixels for the given `viewport` size, not UV.
- `bake` `maps` ids are camelCase mesh map ids (`ambientOcclusion`, `curvature`); `texturecraft-cli` help and
  `bake.settings` list ray options.
- Projects store the baked maps, so they get large: bake at low resolution while iterating, high only for finals.
- Normal maps are OpenGL (Y+) by default; set `textureSet.settings {normalFormat}` for DirectX engines.
- `file.*` host-path commands (`file.exportTextures`, `file.save`, ...) are refused over MCP: use the tools.
- Cleanup: delete only scratch files you created.
