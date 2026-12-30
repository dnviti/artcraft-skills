---
name: photocraft-images
description: "Edit, retouch, composite and export raster images and photos in PhotoCraft (ArtCraft's Photoshop-class image editor, via the `photocraft` MCP server (mcp__photocraft__*) or `photocraft-cli`). Use whenever the user mentions PhotoCraft or the photocraft MCP tools, or asks to retouch/edit/enhance/resize/crop/colour-correct a photo or image, remove a background or object, make a collage, composite layers, add text or effects to an image, work with layers, masks, selections, adjustment layers or filters, open or convert PSD/PNG/JPG/TIFF/WebP files, or export web/print image sizes. Covers the non-destructive layer workflow, render-and-verify loop, save/export and the mandatory show-and-approve phase. UI/screen design (mockups, apps, landing pages) belongs to figcraft-design, vector logos/icons/illustrations to vectorcraft-illustration."
license: MIT
metadata:
  author: dnviti
  version: "1.2.1" # x-release-please-version
---

# PhotoCraft images

PhotoCraft is an open-source, Photoshop-class raster editor (layers, masks, selections, adjustment
layers, smart objects, filters, retouching, type, shapes, paths, artboards; native `.pcraft`, also PSD,
PNG, JPG, TIFF, WebP, EXR...). You drive it with the `photocraft` MCP server (a headless engine, or the open
app, section 1). `photocraft-cli` from Bash is a separate standalone mode for files the user
hands you (section 1). This skill says what to build, in what order, to what quality bar, and how to hand
the result to the user.

**A look is a decision, not a preset.** Asked to "make it pop", you will reach for the image-feed
average: teal-orange, plastic skin, haloed skylines, a cutout on a gradient. Corrective work (cleanup,
cutouts, sizing) stays faithful to the photo; anything with a look (a grade, a composite, a poster, a
collage) gets its character from a reference outside photo apps, a constraint on the palette or
process, looks the user picks between, and a viewer who did not edit it. The user's reference or
brand look always wins.

- Command ids and params by area: `references/command-catalog.md`
- Recipes (retouch, background removal, collage, social/web export, text on photo): `references/recipes.md`

Verified against the installed **PhotoCraft v0.25.0** (`photocraft-cli` run headless: handshake, tool list,
command catalogue, file-root refusals, preview, recipe steps, CLI examples). Lines marked "documented, not run"
come from `docs/mcp.md` at the v0.25.0 tag and were not exercised. The tool schemas and `command_list` of the
running server win over this text.

## 0. Ground rules for the tools

MCP tools: `doc_new`, `doc_open`, `doc_save`, `doc_export`, `doc_export_layers`, `doc_place`,
`doc_replace_smart_object`, `doc_export_data_sets`, `doc_import_data_sets`, `doc_inspect`, `render_preview`,
`session_list`, `doc_select`, `doc_close`, `command_list`, `command_run`, `command_batch`, `jobs_list`,
`jobs_cancel`, `agent_folders`: these 20 names are the whole headless `tools/list` (checked on 0.25.0 with
`photocraft-cli mcp --headless` and both roots set). The `ui_*` and `control_call` tools appear only on the
bridge (`references/command-catalog.md`, "Bridge mode"; documented, not run). The tools are deferred: load
schemas with ToolSearch (`+photocraft`, max_results 30) first.

**Only the aggregated ArtCraft server?** If the `photocraft` tools are not exposed directly but the launcher's
`ArtCraft` entry is (`craft-ai-mcp`), use its four tools: `craft_list_apps {}` (confirm the app id
`photocraft`), `craft_find_tools {app:"photocraft", query:"..."}` (always pass `app`; an empty query lists
the app's tools), `craft_describe_tool {app:"photocraft", tool:"command_run"}` for the exact schema, then
`craft_call_tool {app:"photocraft", tool:"command_run", arguments:{id, params}}`. Everything in this skill
then goes through `craft_call_tool` with the same tool names and arguments. `timeoutSeconds` is an optional
deadline (default 600 s, max 3600): a call that overruns it stops that app's server and loses unsaved work in a windowless session, so `doc_save` first and raise it only for known-long jobs. If it answers
"AI agents are turned off for the Craft apps", tell the user to enable ArtCraft Launcher › Settings › AI
agents › Let AI agents use Craft apps; never flip the switch yourself. The four tool schemas are from `craft-ai-mcp` 0.1.0's `tools/list`; routing a PhotoCraft call through it was not exercised (the launcher switch was off).

- **Every action is a command.** Discover with `command_list {filter:"curves", compact:true}` (id, label,
  enabled), then `command_list {id:"<id>"}` for one full row (the `params` doc, `disabledReason`). Never
  call it unfiltered: v0.25.0 has 1133 commands (the full list was ~450 KB). The `params` doc is the truth, e.g. `{"radius":0.1..1000=1}` means optional number, default 1.
- **Coordinates** are document pixels, origin top-left, y down. Colours `"#rrggbb"`.
- **One history step per command**; `command_batch {steps:[{id,params}], stop_on_error}` runs in order
  (the key is `id`: a `command` key is rejected with `-32602`, unlike FigCraft's `batch`). It is not atomic
  (earlier steps stay applied on failure; fix and continue, or `edit.undo`/`history.undo`).
- **Layer targeting**: commands act on the active layer unless `layer` (id) is given. `layer.select
  {name|layer}` changes the active layer. Creation commands return the new layer id: keep ids, names
  can duplicate. `doc_inspect` lists layers top to bottom with ids, kind, bounds, opacity, masks.
- **Long commands** (filters on big images, Content-Aware Fill, `paint.remove`, Photomerge) can run as
  background jobs with `wait:false`: poll `jobs_list`, stop with `jobs_cancel`. While one runs, other edits
  on that document are refused (`... is still running on this document`): wait for `done` before the next step.
- **Filters need a pixel layer.** Active layer a Shape/Adjustment/Type layer gives "filters need a pixel
  layer": select a pixel layer, pass `"rasterize":true` to the filter (rasterizes the shape/type/fill layer
  first, as two history steps), or convert to a smart
  object first (`layer.smartObjects.convertToSmartObject`, then filters stay editable as smart filters).
- Programmatic commands never open dialogs; a failing command leaves the document unchanged.
- A command can be disabled by state: `command ... is not available right now: no selection` (selection
  commands such as `select.deselect`/`select.modify.*` and `layer.layerMask.revealSelection` need one).
  `command_list` reports `enabled`/`disabledReason` per command.
- A failed tool result also carries `structuredContent.code` (seen: `invalid_parameters`,
  `path_not_authorized`, `file_not_found`, `command_disabled`, `unknown_command`, `budget_exceeded`).

## 1. File access: check this first (critical)

**Since v0.25.0 `mcp` refuses to start without both roots** (usage error, exit 2), with or without `--headless`;
only `mcp --bridge` takes none. `--automation-read-root DIR` may repeat: relative paths search the roots in launch
order, absolute paths must lie inside one. There is still exactly one `--automation-write-root DIR`; repeating it
is a usage error (exit 2, even with the same folder). Read and write are independent, and relative write paths
resolve under the write root only. Setup, from `docs/mcp.md` (the `claude mcp add` line itself was not run):
`claude mcp add --scope user photocraft -- /usr/bin/photocraft-cli mcp --headless --automation-read-root /path/to/in --automation-write-root /path/to/out`.
A registration made for an older version with no roots, or only one, now fails to start: tell the user.
Installing the CLI does not register the server, and sessions started before the registration do not have the roots.
Bridge mode (`mcp --bridge`) rejects root flags: the app keeps requests to its own automation folders (its root
flags, else the agent folders in Preferences > AI Integrations). The `PHOTOCRAFT_AUTOMATION_READ_ROOT` and
`PHOTOCRAFT_AUTOMATION_WRITE_ROOT` variables apply only to the desktop app (documented).

Without `--headless`, while ArtCraft Launcher › Settings › AI agents is on (suite flag `AI-MCP`), plain
`photocraft-cli mcp` can send calls to the open PhotoCraft window, only while that window's agent folders lie inside
the given roots; otherwise it stays headless until the client restarts it. A closed app is started, served headless,
or refused per `--when-closed <launch|headless|error>` (documented; not run). Scripts and disposable sessions pass
`--headless`. The launcher's **Add** button writes the client entry (`ArtCraft`) (documented); do not edit the
user's MCP config yourself. `agent_folders` returns `{read_folder, read_folders, write_folder}` for whichever
session answers (run headless).

Run headless on 0.25.0 (stdio JSON-RPC against scratch roots):

- Refusals: `doc_save {path:"/etc/x.pcraft"}` returns `automation path rejected: absolute paths must be inside the
  automation root: <path>`; a read outside the read roots says `... inside an automation read root: <path>`.
- Ambient commands: `command_run file.saveACopy` returns `uses ambient filesystem paths and is disabled; use
  capability-scoped document methods`. Use `doc_save`, `doc_export`, `doc_export_layers` instead.
- `doc_save` into a missing folder fails (`NotFound`); `doc_export_layers {dir}` creates its folder and fails
  (`AlreadyExists`) rather than overwrite.
- A document read from a read root needs an explicit `doc_save {path}` first (no path: `document has no path`).
- `doc_open` of an already open file returns that document with its unsaved edits (`alreadyOpen:true`), not a
  fresh read from disk.

**A refusal is the user's permission boundary, not an error to route around.** Preflight at the start:
`session_list` and `agent_folders`, then `doc_open`/`doc_save` on the real path. If refused, do
not retry the same call and do not switch to the CLI or another interface to reach the same files. Work
inside the granted folders (ask the user to place the file there), or tell the user once what to grant:
register the server with the roots and restart the client so the session picks them up, or switch
the launcher's agents setting on. Do not touch their config.

**Standalone CLI mode** is a different job, used only when the user asks for it (batch conversion, an offline
pipeline, a file they handed you): run `photocraft-cli` from Bash on a scratch or project copy, never on the
original. `convert`, `run` and `batch` do not restrict paths to a root (PhotoCraft `book/src/automation/cli.md`,
v0.25.0), so they are not a fallback for a denied MCP grant.

```bash
photocraft-cli convert /abs/work/photo.jpg /abs/work/photo.pcraft      # lossless layered project copy
photocraft-cli run /abs/work/photo.pcraft \
  --cmd layer.newAdjustmentLayer.curves --params '{"points":[[0,0],[128,142],[255,255]]}' \
  --cmd layer.setProps --params '{"name":"Curves lift"}' --out /abs/work/photo.pcraft --in-place
photocraft-cli convert /abs/work/photo.pcraft /path/to/tmp/preview.png  # flattened preview to look at
photocraft-cli info /abs/work/photo.pcraft --compact                    # layer tree JSON (ids, names, kinds)
photocraft-cli run --new '{"width":1920,"height":1080,"background":"#ffffff","name":"Poster"}' --cmd ... --out /abs/x.pcraft
```

Notes (0.25.0; the first four command lines above were run): `--cmd`/`--params` pairs repeat, `--out` and
`--in-place` once; `run --out` or `convert` output equal to the input is refused without `--in-place`; one failed
`--cmd` aborts and saves nothing; selection and history do not survive between runs (selection-dependent steps go
in the same run); layer ids persist in `.pcraft`. Output flags: `--format`, `--quality 1-100` (WebP lossy only with
it), `--tiff-layers`, `--tiff-compression`, `--metadata all|none|scrub`, `--gpu/--no-gpu`; also
`--no-system-fonts` and `--scratch-dir DIR` (from `--help`). `photocraft-cli commands` prints a per-group summary,
`commands GROUP` or `commands ID...` lists a group or shows params (`--all`, `--filter T`, `--json`);
`batch --actions F --in DIR --out DIR` and `droplet` process folders (not run). `serve` keeps one headless session
on JSON lines, takes the same root flags and without them denies file access. The ambient-path exports work in `run`
(`--cmd file.export.artboardsToFiles --params '{"dir":"/abs/out","format":"jpg","quality":8}'`, files named
`<document><artboard>.<ext>`, `quality` 0..12 there). Preview files go in a temp dir, not next to the user's files.

## 2. Workflow

1. **Brief**: what is the image for (web, print, social, thumbnail), target size/format, what must not
   change, where the original lives. Ask only what you cannot infer. For a look, composite or poster,
   also fix a **reference from outside photo editing** (a print process: risograph, cyanotype,
   newspaper halftone; a slide film's fade; a painter's light) and say what it lends (palette,
   contrast curve, grain, edge), plus **1-2 constraints** (two inks only; no global saturation boost;
   grain from one film stock; a fixed crop ratio). Purely corrective jobs skip this.
2. **Safe start**: never touch the original. `doc_open` it, then `doc_save` a project `.pcraft` copy under
   the write root (user-named path or project dir) and work there. New artwork: `doc_new` with the real target size.
3. **Plan the layer stack** before editing (section 3), then build it.
4. **Look variants** (looks, composites, posters; skip for corrective work or a given reference): 2-3
   treatments that differ in palette, contrast and texture, each as its own named layer group of
   adjustment layers over the same base, so only visibility changes between them (`layer.setProps
   {visible}`). Render each, save and open the project (section 7), then ask with the multiple-choice
   question tool (AskUserQuestion in Claude Code; else a numbered list), multi-select for blends. Never
   pick for the user. This rule covers creative directions, while technical options may carry a labelled
   recommendation. Inside a subagent, return the options (project path, group names, preview paths,
   brief) to the orchestrator, which asks the user. Keep the chosen group, delete the rest before final
   export.
5. **Verify loop** after each major step (section 5).
6. **Save** the layered `.pcraft` (keeps everything editable) and **Show and approve** (section 7).
7. **Final export** only after acceptance (section 6).

Scale work to the request: a one-line "brighten this" is one adjustment layer and a preview, not a
10-layer retouch.

## 3. Craft know-how: non-destructive first

- **Adjustments as adjustment layers** (`layer.newAdjustmentLayer.*`: levels, curves, hueSaturation,
  vibrance, colorBalance, exposure, selectiveColor, photoFilter, blackWhite, gradientMap, colorLookup...),
  never `image.adjustments.*` on the pixels unless baking is the point. They keep params editable
  (`layer.setAdjustment`) and take a mask: with a selection active the selection becomes the mask.
- **Filters as smart filters**: `layer.smartObjects.convertToSmartObject`, then the filter; adjust later
  with `layer.smartFilter.setParams`.
- **Retouch on a new empty layer** (`layer.new.layer`) with `sampleAllLayers:true` / `sampleLayer`
  options on healing, spot healing, clone stamp, `paint.remove {newLayer:true}`, so the photo stays
  untouched and the fix can be hidden.
- **Dodge/burn and local contrast**: a 50% gray layer in Overlay/Soft Light (`layer.new.layer
  {mode:"Overlay", fillNeutral:true}`) painted black/white at low opacity.
- **Masks over erasing**: `select.*` then `layer.layerMask.revealSelection` / `hideSelection`, paint on
  the mask with `paint.stroke {target:"mask"}`. Feather soft edges (`select.modify.feather`, or `feather`
  in `select.rect`); `select.modify.expand/contract/smooth` fix halos. `layer.removeBackground` does
  Select Subject to a mask in one step; refine afterwards. Isolated subject on transparent: export PNG/WebP.
- **Order of operations**: crop/straighten and size first (`image.crop`, `image.imageSize`), then
  exposure/white balance, colour, local fixes, then sharpen last, at output size
  (`filter.sharpen.unsharpMask`/`smartSharpen`, or `filter.other.highPass` in Overlay).
- **Resolution**: downscale freely, upscale rarely (and say so). Web: sRGB 8-bit RGB; print: 300 ppi at
  physical size (`image.imageSize {resolution, resample}`); keep CMYK/16-bit only if asked
  (`image.mode.*`).
- **Colour discipline**: keep one tonal intent (a look), neutralise casts before stylising, check skin
  tones are not clipped (use Levels/Curves points, not only Auto Tone). `image.autoTone/autoColor`
  are starting points, judge the preview. Every adjustment layer should trace back to the brief,
  the reference or a constraint; delete the ones that are there "to make it nicer".
- **Default tells** (avoid unless the brief asks): teal shadows with orange skin; HDR-style halos
  along skylines and edges from heavy local contrast; plastic, poreless skin from blur-based
  retouching; replaced skies that are bluer and brighter than the light on the subject; Orton-style
  glow; sharpening halos; cutouts with a soft drop shadow on a gradient backdrop; collages on a
  perfectly even grid; a centred white headline with a drop shadow over the busiest part of the photo.
- **Text and shapes**: `type.create {x,y,text,font,size,color,box?}` (check `type.fonts`) and
  `shape.create {kind,rect,fill,stroke}` stay editable vector/type layers until rasterized. Name layers
  (`layer.renameLayer`) and group (`layer.groupLayers`) so the stack reads.
- **Layer styles** for shadows/glows/strokes: `layer.layerStyle.dropShadow {distance,size,opacity,
  angle}`, `.stroke`, `.colorOverlay`, `.outerGlow` (non-destructive; `add:true` stacks).
- **Compositing**: `doc_place` / `file.placeEmbedded` brings a file in as a smart object (lossless
  scaling); match light direction, colour temperature, grain and edge softness before judging.
- **Do not fabricate evidence**: do not alter photos to mislead (documents, IDs, news imagery); object
  removal and cosmetic retouching are fine, faking a record is not.

## 4. Building blocks (details in the catalogue)

| Goal | Commands |
|---|---|
| New/open | `doc_new {width,height,background,mode,depth}`, `doc_open {path}`, `session_list`, `doc_select` |
| Crop / size | `image.crop {x,y,width,height,angle,targetWidth,targetHeight}`, `image.imageSize {width|percent,resolution,resample}`, `image.canvasSize {width,height,anchor,extensionColor}` |
| Tone/colour | `layer.newAdjustmentLayer.levels/curves/exposure/vibrance/hueSaturation/colorBalance/selectiveColor`, `image.adjustments.shadowsHighlights` |
| Select | `select.rect {x,y,width,height,ellipse,feather,mode}`, `select.subject`, `select.sky`, `select.quick {points,size}`, `select.brush {points,size,hardness,opacity,mode}`, `select.colorRange`, `select.magicWand {x,y,tolerance}`, `select.modify.*`, `select.saveSelection/loadSelection`, `select.deselect` |
| Masks | `layer.layerMask.revealAll/hideAll/revealSelection/hideSelection/apply`, `layer.removeBackground`, `layer.createClippingMask` |
| Retouch | `paint.spotHealing`, `paint.healingBrush`, `paint.cloneStamp`, `paint.remove`, `edit.contentAwareFill`, `paint.dodge/burn`, `filter.liquify`, `image.detectFaces` |
| Paint/fill | `tools.setColors`, `paint.stroke {points,size,hardness,color,target}`, `paint.gradient {from,to,colors}`, `paint.bucket`, `edit.fill {contents}` |
| Filters | `filter.blur.gaussianBlur/surfaceBlur/lensBlur`, `filter.sharpen.unsharpMask/smartSharpen`, `filter.noise.reduceNoise/addNoise`, `filter.other.highPass`, `filter.cameraRaw` |
| Layers | `layer.new.layer`, `layer.new.group`, `layer.duplicate`, `layer.setProps {opacity,blend,visible,fill,locked}`, `layer.moveTo`, `layer.align.*`, `layer.mergeDown`, `layer.flattenImage` |
| Transform | `edit.transform {scaleX,scaleY,rotate,dx,dy,rect|quad|matrix}`, `edit.transform.flipHorizontal` |
| Type/shape | `type.create`, `type.setStyle`, `shape.create` |
| Artboards | `layer.new.artboard {preset,name}`; export per board with `file.export.artboardsToFiles` (CLI only) or duplicate + crop (section 6) |

## 5. Verify loop (mandatory)

After each major step:

1. `doc_inspect` (MCP) or `photocraft-cli info FILE` (CLI): check layer names, kinds, opacity, mask
   presence, size, mode, history. Look for the active layer being the wrong one (most common error).
2. **Look**: `render_preview {max_side:1600}` (flattened PNG, default 1024; above 2048 is an error, not clamped;
   `max_side:0` returns the full document size, seen on an 800x600 image), or in standalone CLI mode `photocraft-cli convert proj.pcraft /path/to/tmp/preview.png`
   then Read it. Check halos on mask edges, banding, clipped highlights/blocked shadows, skin colour,
   over-sharpening, noise, stray selection fills, text legibility and position.
3. For fine detail, preview a crop: `image.crop` is destructive on the live doc, so use an `image.duplicate`
   copy (then `doc_close` it), or `command_run edit.undo` after looking (standalone CLI mode: a throw-away copy).
4. Fix with a command, `history.undo`/`edit.undo`, or by adjusting the layer's own params; repeat.
5. Before saving: layer names sensible, no empty/hidden junk (`layer.delete.hiddenLayers`,
   `file.scripts.deleteAllEmptyLayers`; not while unchosen look variants still need to stay), pixel
   size is what the brief asked.
6. **Unbiased eye** (looks, composites, posters; not small corrections), before section 7: a fresh
   subagent with a clean context, not a fork, gets only the before and after previews (plus a 100%
   crop of faces or edges), the brief with its reference and constraints, and the tells in section 3.
   As a photo editor who did not touch the file, it lists what looks like a filter preset or an
   AI-generated image, any visible artefact (halos, banding, cutout edges, mismatched light), and
   where the reference is lost, severest first, each with a one-line fix direction and no praise.
   Fix the serious items, and report what you reject and why. Inside a subagent, return the critique
   inputs (preview paths, brief, tells) to the orchestrator, which starts the reviewer.

## 6. Save and export

- **Native, layered, lossless**: `.pcraft` (`doc_save {path:"x.pcraft"}`; no path writes back to a
  `.pcraft`/PSD/PSB that is the document's own file). PSD keeps layers for Photoshop users;
  `doc_save`/`doc_export` warnings list what the format cannot hold.
- **Flat exports** by extension: `png` (lossless, transparency), `jpg` (`quality` 1-100; photos 82-90,
  web 75-85), `webp` (`quality` => lossy, none => lossless), `tif` (`tiffLayers` to keep layers),
  `exr`, `tga`, `dds`. Exports never replace the opened file unless saved in its own PSD/PCRAFT format.
- Per-layer assets: `doc_export_layers {dir,format,quality}` (one full-canvas file per layer, groups walked).
  It does **not** write one file per artboard. For artboards use `file.export.artboardsToFiles` (disabled in MCP,
  CLI `run` only, on a saved `.pcraft`), or in MCP per board: `image.duplicate {mergedOnly:true}` ->
  `image.crop` to the board's `rect` (`doc_inspect` reports `artboard.rect`) -> `doc_export` -> `doc_close`.
- Resized copies: `image.imageSize {width, resample:"bicubicSharper"}` on a duplicate (`image.duplicate` opens
  it as the active document), never on the master.
- Descriptive file names (`portrait-retouched-v2.pcraft`, `hero-1600w.webp`); report absolute paths.
- Save with `doc_save`/`doc_export` under the write root (the folder must already exist). A refusal is
  section 1's boundary: report it, do not route around it.

## 7. Show and approve (mandatory final phase)

Every task ends here, after the verify loop. The headless session has no window, so the user cannot
see the work until it is saved and the real app is opened on it.

1. **Save** the layered project `.pcraft` into the project directory or the path the user named, with a
   descriptive name, never over the user's original image unless they said so. Also write a flat preview
   or deliverable copy next to it if useful. Note the full absolute paths.
2. **Open PhotoCraft on that file, detached** (verified: `/usr/bin/photocraft`, `photocraft [FILES]...`):
   `setsid photocraft /abs/path/project.pcraft >/dev/null 2>&1 &`
   Native extension `.pcraft` (MIME `application/x-photocraft`); the app also opens PSD, PSB, PNG, JPG,
   TIFF, WebP, GIF, BMP, TGA, EXR, ... On Linux a second launch opens the file as a **new tab in the
   PhotoCraft already running** (`--new-instance` forces a separate window), so if the user already has
   it open do not launch again unless you need the new file shown. `setsid xdg-open file.pcraft ...`
   also works. If the app is already attached through a bridge (`--control`), just use that session.
   Do not leave extra instances you started running past the task if the user did not ask for the app.
3. **Stop and ask.** Give the full path and ask the user to accept or describe changes. No final
   export, delivery in other sizes/formats, or further steps before explicit acceptance. Silence or a
   vague reaction is not acceptance.
4. **Loop on changes**: apply them, redo the verify loop for what changed, save again, reopen/refresh
   (new tab or the already-open window, tell the user to reload if the file is already open), ask again.
5. **Inside a subagent** (cannot talk to the user): do steps 1 and 2, then return the file path(s), a
   short summary of what was done, and state clearly that **user approval is pending**. The orchestrator
   asks the user and relays changes; export/handoff waits for acceptance.

## 8. Top gotchas (more: `references/command-catalog.md`)

- A `wait:false` job locks its document until it ends; poll `jobs_list` before the next edit.
- `doc_export_layers` exports layers, not artboards (section 6).
- MCP file access is limited to the granted roots (section 1): on a refusal do not retry the same call and do not move to the CLI to bypass the grant; report what to grant.
- Filters refuse non-pixel layers; adjustments/shapes/type are not pixels. Select the pixel layer first.
- A selection feeds the next command and the next new mask/adjustment layer, which **consumes** it
  (`layer.layerMask.revealSelection` and `layer.newAdjustmentLayer.*` left `hasSelection:false`). A later
  `select.deselect` then errors "no selection": call it only when `doc_inspect` shows one, and keep it out of
  stop-on-error batches. Otherwise fills/filters stay limited to the selection.
- Fill/paint colour comes from `tools.setColors` (foreground) unless `color` is passed.
- Params are strict: unknown keys or out-of-range values are errors; read the `params` doc.
- `layer.new.layer` and others take `layer`/`name` forms only as documented; names can duplicate, use ids.
- `image.crop`, `image.imageSize`, `image.canvasSize` change the whole document; do them before layer work.
- `doc_save` of a flat format flattens the output only (layers stay in the open doc); the warning says
  what was lost. A saved JPG is not a project file.
- An opaque file (JPG or PNG) opens as "Background", one with transparency as "Layer 0"; `layer.layerMask.revealSelection`/`layer.removeBackground`
  turn the Background into "Layer 0". Name layers from `doc_inspect`, not from memory.
- `render_preview` max side is 2048 (larger is an error; `0` means full size); judge detail on crops.
- Do not leave test docs open: `doc_close`; never delete user files.
