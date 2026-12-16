# MaterialCraft command catalog (v0.5.0)

From `materialcraft-cli commands` (137 commands) and `nodes` of the installed 0.5.0 build. Every command id in this
catalog is in that listing; parameters were carried over from the 0.4.1 catalog and re-checked only where noted.
`command_list {filter}` is the live source. Over MCP use the workspace tools for
anything with a host path (`package_open/save`, `bitmap_import`, `outputs_export`, `material_export`);
the same-named `file.*` commands are refused there.

## Graph building

| Id | Params |
|---|---|
| `file.new` | `{name?, folder?, kind?: material\|function, template?, size?}`; `graph.templates` lists `empty`, `pbr`, `atomics` |
| `graph.node.add` | `{def, at?, params?, connectFrom?:{node,port?}, label?}` (same as `node_add`) |
| `graph.node.param` | `{id?, param, value}`; `graph.node.reset`, `graph.node.disable`, `graph.node.rename`, `graph.node.move` |
| `graph.node.base` | `{id?, param: outputsize\|format\|pixelsize\|pixelratio\|tiling\|randomseed, value?, inheritance?}` |
| `graph.connect` / `graph.disconnect` | `{from, fromPort?, to, toPort?}` / `{to, toPort}`; `graph.wire.insertDot/swap/delete` |
| `graph.open` / `graph.delete` / `graph.duplicate` / `graph.rename` | `{graph: index\|name}` |
| `graph.size` / `graph.format` / `graph.seed` / `graph.context` | `{width,height}` or `{log2:[w,h]}` / `{format: u8\|u16\|f16\|f32}` / `{seed}` / `{physicalSize?, tiling?}` |
| `graph.exposed.add` | `{id?, label?, group?, default?, min?, max?, editor?, step?, bind?:{node,param}}` -> `{id}` |
| `graph.exposed.set/delete/prepare` | `{id, value}` / `{id}` / `{bind, default?}` |
| `graph.preset.save/apply/delete` | `{name}` |
| `graph.cook` | `{full?, graph?}` -> per-node timings and errors |
| `graph.createFromSelection`, `graph.instance.add` | sub-graphs and instances of other graphs |
| `graph.pattern.edit`, `graph.pattern.set` | FX-Map subgraph (Quadrant/Switch/Iterate/Dot nodes) |
| `graph.function.edit`, `graph.function.set`, `graph.node.function`, `graph.node.bind` | function graphs, processor functions, parameter drivers |
| `graph.frame.*`, `graph.comment.*`, `graph.pin.*`, `graph.align` | annotations and layout |
| `library.list` / `library.tree` / `library.add` | node definitions / categories incl. `missing`/`warning` flags / add an entry |
| `library.functions`, `library.function.add` | reusable SBS functions for function canvases |
| `edit.undo`, `edit.redo`, `edit.copy/cut/paste/duplicate/delete/deleteRelink` | `{ids?}` |
| `session.inspect`, `session.history`, `session.environment` | state, undo limit, host values |

## Views and resources

`view.2d {node?, port?, tiled?, channel?}`, `view.3d {scene?, tiling?, yaw?, pitch?, environment?, heightScale?, heightLevel?, normalYFlip?}`,
`view.3d.outputs`, `view.3d.assign {channel, node?, port?}`, `view.3d.clear`, `view.3d.loadMesh {path}`,
`view.previewSize {size}`. Resources: `file.importBitmap {path,name?,folder?}`, `file.importVector`,
`graph.resource.add {resource, at?}`, `graph.input.bind {identifier, resource?|path?, linear?}` /
`graph.input.unbind`, folders via `folder.*`, `explorer.*`.

## Files

`file.open/save/saveAs/saveCopyAs/reload/newPackage`, `package.activate/close/closeAll`,
`file.export {dir, format?, pattern?, depth?, size?, outputs?, colorSpaces?, graph?}`,
`file.exportMaterial {path, graph?, size?, values?, inputs?}` (mesh-map `inputs` are CLI-only),
`file.sendToTextureCraft {graph?}` (writes into the user's TextureCraft library folder, outside any MCP root).

## Node library, v0.4.1 (`library_list`, 29 entries)

Atomic: `bitmap blend blur channels_shuffle curve directional_blur directional_warp distance emboss fx_map
gradient_dynamic gradient_map grayscale_conversion hsl levels normal pixel_processor sharpen svg text
transformation uniform value_processor warp`. Graph items: `input_color input_grayscale input_value output dot`.
Ports and parameter ids (from `nodes`): `blend` (`foreground background mask`; `opacity mode alpha`), `blur`
(`intensity`), `levels` (`in_low in_mid in_high out_low out_high`), `hsl` (`hue saturation lightness`), `normal`
(`intensity opengl height_alpha`), `emboss` (`intensity light_angle highlight shadow`), `warp` (`input gradient`;
`intensity`), `transformation` (`offset matrix filtering matte`), `uniform` (`color color_mode`), `bitmap`
(`resource colour_space color_mode`), `output` (`identifier usage`), `fx_map` (`pattern opacity color_mode
background`), `pixel_processor` (`function color_mode`).
Output `usage` enum order: Base color, Normal, Roughness, Metallic, Height, Ambient occlusion, Emissive, Opacity,
Specular, Any, Diffuse, Glossiness, ... (48 entries; `library_list {filter:"output"}` has the full list).

## CLI equivalents (read-only or scratch use)

```text
materialcraft-cli info <project | material.mcmat | sample>
materialcraft-cli publish <project.sbs | project.mcraft> <out.mcmat> --graph <SBS-path | index>
materialcraft-cli nodes [--filter T] [--category T]
materialcraft-cli commands [--filter T]
materialcraft-cli new <empty|pbr|atomics> <out.sbs> [--size <px>] [--name <name>]
materialcraft-cli cook <input> [--graph <graph>] [--set <id>=<value>]... [--input <id>=<image>]... [--preset <name>] [--size <px|WxH>] [--full]
materialcraft-cli export <input> <dir> [--graph <SBS path or index>] [--set <input>=<value>]... [--format <ext>] [--depth 8|16|32] [--size <px|WxH>] [--pattern <p>] [--profile maps|materialx] [--preset <name>] [--input <id>=<image>]... [--normal-format opengl|directx]
materialcraft-cli render <input> <out.png> [--size <W>x<H>] [--view 3d|2d] [--scene <id>] [--node <id>] [--yaw <deg>] [--pitch <deg>] [--graph <index>] [--set <input>=<value>]... [--full] [--tiling <n>] [--hq [--displacement <radii>]]
materialcraft-cli run <input> <command-id> [params-json] [-o <out.sbs>]
materialcraft-cli batch <script.json>
```

These do not apply the MCP roots; use them only when the user asked for the CLI or authorized scratch work.
`batch` takes `[{"id","params"}, ...]` or `{"open", "steps", "save"}`. With a named `--profile`, `export` chooses its own format and filenames: omit `--format` and `--pattern`.

## Added in 0.5.0

Ids in the 0.5.0 `commands` listing that the sections above do not cover. Parameters are the `command_list` strings,
not run.

| Id | Params |
|---|---|
| `material.info` | `{graph?}` returns the material interface, published values, image inputs, outputs, presets and supported sizes |
| `material.cook` | `{graph?, size?, preset?, values?, inputs?}` evaluates a variation and returns its output dimensions and means |
| `package.activate` | `{document}` activates an open package without losing edits or history |
| `package.close` | `{document?, discard?: bool}`; a modified package requires `discard` |
| `package.closeAll` | `{discard?: bool}`; same rule for modified packages |
| `file.importVector` | `{path, name?, folder?}` imports an SVG into Resources, original bytes kept, no graph node |
| `graph.resource.add` | `{resource, document?, at?: [x,y]}` adds a bitmap or SVG node; assets from another package are copied into Resources |
| `graph.input.bind` / `graph.input.unbind` | `{identifier, resource? \| path?, linear?}`; `linear` true for data maps, false for sRGB |
| `graph.instance.add` / `graph.instance.reference` | `{document, graph, function?, at?}` instances a compatible graph from an open SBS package; rejects cycles |
| `graph.preset.save` / `graph.preset.apply` / `graph.preset.delete` | `{name}`; `save` stores the current input values |
| `graph.exposed.prepare` / `graph.exposed.set` / `graph.exposed.delete` | `prepare {bind:{node,param}, default?}` returns input settings without changing the graph |
| `graph.frame.add` / `.edit` / `.move` / `.delete` | `add {title?, rect?, color?, ...}`; `move {id, by:[dx,dy], snapToGrid?}` |
| `graph.comment.add` / `.edit` / `.delete` | `add {text?, at?}`; `edit {id, text?, at?, size?}` |
| `graph.pin.add` / `.edit` / `.delete` | `{name?, description?, at?, function?, pattern?}` |
| `graph.wire.insertDot` / `.delete` / `.swap` | `insertDot {to, toPort, at?}`; `delete {wires:[{to,toPort}]}` in one undo step; `swap` exchanges the sources of exactly two inputs |
| `graph.grid.size` | `{size?: 1..1024}` snapping grid for every graph; `{}` reads it |
| `graph.annotation.select` | `{kind?: frame\|comment\|pin, id?}` |
| `folder.create` / `.rename` / `.remove` / `.properties` / `.attributes` | `create {parent?, name?}`; `rename {folder, name}`; `remove {folder}` with contents, undoable |
| `library.reload` | `{}` reads the SBS library folder again |
| `library.cache.configure` / `library.cache.clear` | `configure {diskMib?: 0..65536, maxPreviews?: 1..65536}` (0 MiB disables persistence); `clear` requests background cleanup |
| `view.2d` / `view.2d.copyImage` | `view.2d {node?, port?, channel?: rgba\|r\|g\|b\|a, tiled?, checkerboard?, premultiplied?}` |
| `view.3d` | `{scene?: cube, cylinder, ... custom, tiling?, uvScale?, ...}` |
| `view.3d.loadMesh` | `{path}` shows an OBJ, glTF or GLB mesh; scene becomes `custom` |
| `view.3d.assign` | `{graph?, node?, port?, channel: baseColor\|normal\|roughness\|metallic\|height\|ambientOcclusion\|emissive\|opacity, reset?}` |
| `view.3d.outputs` | `{graph?, reset?}` assigns image outputs by usage |
| `view.3d.clear` / `view.3d.reset` / `view.3d.saveDefault` | clears the material; reset goes back to the saved or built-in view |
| `view.3d.saveRender` / `view.3d.exportGeometry` / `view.3d.saveState` / `view.3d.loadState` | `{path}`; `saveRender` writes PNG, or OpenEXR/TGA for `.exr`/`.tga` |
| `view.3d.viewpoint` / `view.3d.frame` / `view.3d.resetCamera` / `view.3d.resetLights` / `view.3d.resetEnvironment` / `view.3d.resetMaterial` | `viewpoint {name: default\|front\|right\|back\|left\|top\|bottom}`; `frame {aspect?}` centres the mesh; the resets restore defaults |

## Evidence

On 0.5.0: `materialcraft-cli commands` (137 entries) and the id check above. The commands in 'Added in 0.5.0' were
not run.

Exercised in a scratch folder with the 0.4.1 headless MCP: `graph_new pbr`, `node_param`, `node_add` with
`connectFrom`, `graph.exposed.add`, `view_render` (3D and 2D), `package_save` (.sbs and .mcraft), `package_open`,
`outputs_export`, `material_export`, errors for unknown template/node/exposed id and for missing roots.
Release-doc evidence only: the bridge tools, function/pattern editing commands, `.mcmat` manifest details.
