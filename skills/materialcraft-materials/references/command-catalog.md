# MaterialCraft command catalog (v0.4.1)

From `materialcraft-cli commands` (119 commands) and `nodes` of the installed 0.4.1 build, plus the control
protocol doc at tag `v0.4.1`. `command_list {filter}` is the live source. Over MCP use the workspace tools for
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
materialcraft-cli info <package.sbs | sample>
materialcraft-cli nodes [--filter T] [--category T]
materialcraft-cli commands [--filter T]
materialcraft-cli new <empty|pbr|atomics> out.sbs [--size N] [--name N]
materialcraft-cli cook <input> [--graph N] [--set input=value]... [--full]
materialcraft-cli export <input> <dir> [--format png|exr|...] [--depth 8|16|32] [--size N] [--set ...]
materialcraft-cli render <input> out.png [--scene S] [--view 3d|2d] [--node ID] [--hq] [--tiling N] [--size WxH]
materialcraft-cli run <input> <command-id> [params-json] [-o out.sbs]
```

These do not apply the MCP roots; use them only when the user asked for the CLI or authorized scratch work.

## Evidence

Exercised in a scratch folder with the 0.4.1 headless MCP: `graph_new pbr`, `node_param`, `node_add` with
`connectFrom`, `graph.exposed.add`, `view_render` (3D and 2D), `package_save` (.sbs and .mcraft), `package_open`,
`outputs_export`, `material_export`, errors for unknown template/node/exposed id and for missing roots.
Release-doc evidence only: the bridge tools, function/pattern editing commands, `.mcmat` manifest details.
