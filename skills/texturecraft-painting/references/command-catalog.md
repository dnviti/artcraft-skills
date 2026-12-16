# TextureCraft command catalog (v0.7.3)

From `texturecraft-cli commands` (251 commands) of the installed 0.7.3 build. Every command id below was checked
against that listing; the parameters were carried over from the 0.6.1 catalog and re-checked only where noted.
`command_list {filter}` is the live source. Over MCP use the workspace tools for anything with a host
path (`project_open/save`, `mesh_import/export/reimport`, `bake_mesh_add`, `resource_import`, `material_save/load`,
`textures_export`); the same-named `file.*`, `resource.import`, `material.save/load`, `bake.highPoly.add` and
`file.exportTextures` commands are refused there. `layer`/`ts`/`effect` default to the current selection.

## Project and texture sets

| Id | Params |
|---|---|
| `project.new` | `{mesh?: material_ball\|sphere\|cube\|rounded_cube\|cylinder\|torus\|plane\|crate\|udim_plane, resolution?, name?, uvTiles?, template?}` |
| `project.templates` / `project.template.save` / `project.sample` / `project.inspect` | templates (`PBR - Metallic Roughness`, `PBR - Specular Glossiness`, ...) |
| `textureSet.list/inspect/select/rename/visible/visibility` | `{ts}` |
| `textureSet.resolution` | `{ts?, resolution: 128..8192 (power of two)}` |
| `textureSet.channel.add/remove` | `{ts?, channel}` |
| `textureSet.settings` | `{ts?, heightStrength?, normalFormat?: openGl\|directX}` |
| `textureSet.parts` | mesh part names, for geometry masks |
| `textureSet.uvTiles`, `textureSet.tile.resolution` | UDIM mode and per-tile size |
| `textureSet.meshMap.set/clear/import` | use external baked maps (`Body_ao.png` naming) |
| `file.reimportMesh` | `{path?, preserveStrokes?}` (`mesh_reimport`) |
| `edit.undo/redo/history` | `{steps?}` |

## Layers, masks, effects

| Id | Params |
|---|---|
| `layer.add.fill` | `{name?, color?, roughness?, metallic?}` |
| `layer.add.paint` / `layer.add.group` / `layer.add.image` | `{name?}` / `{name?}` / `{name: resource, channel?, projection?, scale?}` |
| `layer.add.decal` / `layer.decal.set` | `{image, x?, y?, viewport?\|position?, normal?, size?, rotation?, depth?}` |
| `layer.fill.set` | `{layer?, channel, color?\|value?\|procedural?, scale?, seed?, contrast?, ..., image?, normalFormat?, anchor?, solo?}` fill layers only |
| `layer.fill.projection` | `{projection: uv\|triplanar\|planar\|spherical\|cylindrical, scale?, rotation?, offset?, sharpness?, axis?}` |
| `layer.blend` | `{layer?, channel?: id\|all, mode?, opacity?: 0..1, enabled?}` |
| `layer.set` | `{heightMask?: {enabled,contrast,offset}, geometryMask?: [parts]\|null}` |
| `layer.move/duplicate/group/rename/select/visible/flatten/remove/list` | `layer.list {ts?}` |
| `layer.instance`, `layer.instantiateAll {layer?, copy?}`, `layer.pasteInstance` | linked copies across texture sets |
| `mask.add.white/black/colorSelection`, `mask.invert/clear/remove/toggle` | `{layer?}` |
| `mask.smart.list` / `mask.smart.apply` | `{name: id}`: `edge_wear`, `edge_chipped`, `dirt_cavities`, `dust_top`, `rust_leaks`, `scratches`, `grunge`, `paint_chips`, `edges_soft`, `thin_areas`, `moss_top`, ... |
| `effect.add.generator` | `{layer?, generator: edgeWear\|dirt\|fiberGlassEdgeWear\|thinAreas\|curvature\|ambientOcclusion\|position\|direction, level?, softness?, noise?, invert?, mode?: edges\|cavities\|both\|raw, sizes?, target?}` |
| `effect.add.levels/filter/fill/paint/compare/anchor`, `effect.set/move/remove/duplicate/histogram` | `filter.list` names the filters (hsl, levels, blur, gradientMap, warp, ...) |
| `material.list` / `material.apply` | `{material: id\|label, above?, inside?, index?}` (`steel`, `steel_stainless`, `iron`, `cast_iron`, `copper`, `brass`, `bronze`, `gold_polished`, `silver`, `aluminium`, ...) |
| `material.load` / `material.save` | `.tcmat`, `.mcmat`, `.mcraft` (use `material_load`/`material_save`) |
| `material.link.set/preset/cook/saveSource` | exposed inputs of a MaterialCraft material layer |
| `file.importMaterialX` | `{path, material?, name?}` (host path: not over MCP) |

## Tools, brushes, painting

`tool.select {tool: paint\|eraser\|projection\|polygonFill\|smudge\|clone\|colorPicker\|path}`, `tool.brush {size, flow,
opacity, spacing, hardness, angle, alpha, symmetryX/Y/Z/Radial, ...}`, `tool.material {channel, color\|value, solo}`,
`tool.stroke {points, viewport?}` (viewport pixels) and `tool.strokeUv {points}` (UV), `tool.click`, `tool.stencil`,
`tool.path`/`path.edit`, `brush.preset.list/apply/save/load`, `alpha.list`, `resource.import/list/remove`,
`resource.text {text, font?, size?, color?}`, `text.fonts`. The `paint_stroke` tool combines material + brush + stroke
in one call.

## Bake

`bake.run {ts?, cpu?, maps?, ...settings}` (`bake` tool), `bake.settings {ts?, resolution?, antialiasing?, dilation?, ao?,
thickness?, bentNormal?, ...}`, `bake.highPoly.add/remove/list`, `bake.cage.set/clear/paint/reset`, `bake.skew.*`,
`bake.tile.set`, `bake.preview {show?}`. Mesh map ids include `ambientOcclusion`, `curvature`, `thickness`, `position`,
`worldNormal`, `normal`, `height`, `id`, `bentNormal` (MaterialCraft doc, shared list); an unknown id fails with
`unknown mesh map`.

## View, camera, display, export

`viewport.view {mode: material\|uvChecker\|mask\|<channel>\|map:<id>}`, `viewport.frame`, `camera.set/get/add/select/list`
(`camera.set {yaw,pitch,distance,fov,target,ortho}`), `display.set {environment, exposure, toneMapping, shadows,
aoIntensity, bloom, ...}`, `export.presets`, `export.plan {preset?, ts?, format?, bitDepth?, dithering?, size?, colorSpace?, maps?}` (lists the
outputs without writing), `export.preview`, `export.preset.get/save/remove`, `file.exportTextures` (`textures_export`),
`file.exportMesh {path, format?}` (`mesh_export`).

## CLI equivalents (read-only or scratch use)

```text
texturecraft-cli info <project.tcraft | mesh | builtin:<id>>
texturecraft-cli new <mesh | builtin:id> out.tcraft [--resolution N] [--sample]
texturecraft-cli run <input> <command-id> [params-json] [-o out.tcraft]
texturecraft-cli bake <input> [-o out] [--resolution N] [--maps id,id]
texturecraft-cli export <input> <dir> [--preset NAME] [--format EXT] [--padding MODE] [--size N]
texturecraft-cli render <input> out.png [--size WxH] [--view 3d|2d] [--camera NAME] [--samples N] [--cpu]
```

These do not apply the MCP roots; use them only when the user asked for the CLI or authorized scratch work.

## Evidence

On 0.7.3 (scratch folder): `command_list`, `command_run export.presets` (17 entries), `tools/list` (23 tools), the
`texturecraft-cli` subcommands above (`--help`), and `material_load` of a MaterialCraft 0.5.0 `.mcmat` (version 3)
returning a layer id.

On 0.6.1 (scratch folder, not re-run on 0.7.3): `project_new` (crate, sphere, cube), `bake` (GPU),
`layer.add.fill/paint/image`, `mask.add.black`, `effect.add.generator`, `material.apply`, `mask.smart.apply`,
`paint_stroke`, `viewport_render` (plain and `samples`), `resource_import`, `textures_export`, `project_save/open`,
`mesh_export` (glb), `material_save`, `material_load` of a 0.4.1 `.mcmat`/`.mcraft` (both rejected), and the
errors named in `SKILL.md`. Release-doc evidence only: UDIM, decals, cloning, bridge tools, `mesh_import`
UV generation, `.mtlx` import.
