---
name: anicraft-animation
description: "Draw and animate 2D vector animation in AniCraft (ArtCraft's Animate-class studio: stage, layers, keyframes, classic/motion/shape tweens, symbols, bones, camera, sound; via the `anicraft` MCP server (mcp__anicraft__*) or `anicraft-cli`). Use whenever the user mentions AniCraft or the anicraft MCP tools, or asks for a frame-by-frame or tweened 2D animation, a bouncing/walking/looping character or logo, a cartoon, a sprite sheet, a GIF/APNG/WebP/WebM/MP4/Lottie/HTML5 export of a 2D animation, or to open or convert .anicraft, .fla or .xfl files. Covers stage setup, tweens and eases, verify-by-render, save, show-and-approve, and export. Belongs to AniCraft: layered motion graphics with effects, keying or 3D go to effectcraft-motion, cutting footage to filmcraft-video, static vector art to vectorcraft-illustration."
license: MIT
metadata:
  author: dnviti
  version: "1.2.0" # x-release-please-version
---

# AniCraft 2D animation

AniCraft is an open-source 2D vector animation studio (early alpha). A document (`.anicraft`, JSON; it also
opens `.fla` and `.xfl`) holds scenes, layers, keyframes, tweens and a symbol library. Every action is an
engine command. You drive it with the `anicraft` MCP server (headless, or the open window: section 0) or `anicraft-cli`.
This skill says what to build, how to check it, and how to hand it over.

Facts below are anchored to **AniCraft v0.4.0**: the release notes and `docs/mcp.md` at tag `v0.4.0`, and the
installed `anicraft-cli` 0.4.0 run headless in a scratch folder (`mcp` tool list, command registry, tween,
export and reopen workflows). The open-window mode, `--bridge`, plug-ins and `.fla`/`.xfl` import were not
exercised. Newer or older builds may differ: trust the live `anicraft_commands` output over this text.

- Commands worth knowing, with the params seen in v0.4.0: `references/command-catalog.md`
- Siblings: `effectcraft-motion` (compositing, effects, keying, 3D), `filmcraft-video` (edit footage; it can
  place an exported WebM/MP4), `soundcraft-audio` (audio only), `vectorcraft-illustration` (static artwork).

**Motion needs a reason.** Left alone you will tween a symbol from A to B with `Linear` or one `QuadInOut`
and call it done. Give the piece a physical source (a ball that squashes on impact, a paper puppet on
hinges) and a rule that bans the reflex move (one ease family for everything; no scale pop on entry). Brand
or user direction wins. If the user has no style, offer 2-3 short tests that move differently and let them
pick; never choose for them.

## 0. Tools and file access

Default MCP tools (v0.4.0 `tools/list`, six): `anicraft_commands {filter?}`, `anicraft_run {command, params?}`,
`anicraft_run_script {steps:[{command, params?}]}` (stops at the first error; earlier steps stay done),
`anicraft_document {}` (stage, scenes, layers, keyframes, library, current frame/layer/selection),
`anicraft_render {frame?, scale?}` (PNG, `scale` default 0.5), `agent_folders {}` (`read_folder`,
`write_folder`). Tools may be deferred: load their schemas first.

**Which document are you editing?** `anicraft-cli mcp` has two modes:

- **Headless** (`mcp --headless`, or `mcp` with a document or `--sample`; always with both roots): a document of its own, no
  window. Default for this skill.
- **The user's open window** (v0.4.0, from the docs): plain `mcp` while agents are allowed (AniCraft
  Preferences > Agents > Let AI agents use this window, or the Launcher's AI agents switch) edits the window
  live and keeps to the agent folders (`Documents/ArtCraft/Agents/AniCraft` by default); if AniCraft is closed
  it starts it (`--when-closed launch|headless|error`). So before the first edit call `anicraft_document`: if it
  holds work you did not make, ask before changing it. Never turn either switch on yourself.

- **Only the aggregated ArtCraft server?** If the `anicraft_*` tools are not exposed directly but
  `craft_list_apps`, `craft_find_tools {app, query}`, `craft_describe_tool {app, tool}` and
  `craft_call_tool {app, tool, arguments}` are (Launcher's "AI agents" server), take the app id from
  `craft_list_apps {}`, search with `app` set to it (`query:"tween"`), `craft_describe_tool` for the schema, then
  `craft_call_tool` with the same tool names and arguments as listed here. If it answers that AI agents are turned
  off, tell the user to enable Launcher > Settings > AI agents; never flip that switch yourself. The four
  `craft_*` schemas were read from `craft-ai-mcp --stdio`; AniCraft's own tools through it were not exercised.
- Not one tool per command: find the id with `anicraft_commands {filter:"tween"}`, then `anicraft_run`.
  `anicraft_run_script` steps use `command`; `macro.run` and the CLI `run` script use `cmd` instead.
- **Frames in JSON params are 0-based** (also `from`/`to` of the exports, verified: `0..23` wrote 24 frames).
  CLI flags (`--frame`, `--from`, `--to`) are **1-based**, as in the timeline. Error messages may print the
  1-based number (frame 0 reported as "frame 1").
- **A headless server needs both roots** and exits with code 2 without them: `--automation-read-root DIR`
  (repeatable) and `--automation-write-root DIR` (add `--headless` so it never takes over an open window).
  Reads only inside a read root, writes/exports/saves only
  inside the write root; a refused path comes back as a tool error naming the root. If a path is refused,
  put the files in an allowed folder, or tell the user once which flag to widen (re-register the MCP
  server); never edit their config yourself. Do not switch to `anicraft-cli exec`/`run` or the bridge just to
  get around a refusal: those are separate, unrestricted routes, used only when the user asked for the CLI or
  authorized work in a scratch folder.
- `--bridge PORT` (window started with `anicraft --control PORT`) is deprecated in 0.4.0; a window started
  that way is not found by plain `mcp`.
- Over `mcp`/`serve` every `ffmpeg` param is refused: the program (WebM, video import) comes from
  `ANICRAFT_FFMPEG` or the PATH.
- Commands that lose unsaved work or replace a file refuse until params carry `"confirm": true`. Ask the
  user before adding it, except for scratch files you made.
- A failing command is a tool error and changes nothing; `edit.undo` reverts the last step.

## 1. Workflow

1. **Brief**: purpose and destination (GIF/WebP/APNG loop, WebM/MP4, Lottie, sprite sheet, HTML), stage size,
   fps, length, palette, existing artwork (SVG/PNG/audio import). Defaults: 1280x720, 24 fps (the new-document
   defaults), background `#ffffff`; set with `doc.set_stage {width,height,fps,background}`.
2. **Plan** in a few lines: layers (background to foreground), symbols, timing sheet in frames
   (frames = seconds x fps), the one memorable move, the physical source and the rule.
3. **Build**: stage, drawn assets, symbols, then keys and tweens, then sound, then polish.
4. **Verify** after each block (section 3). 5. **Save**, then **Show and approve** (section 5).
6. **Export** only after acceptance (section 6), unless the user asked for the file up front.

Scale to the request: a looping bouncing ball is one layer, one symbol and two keyframes, not a rig.

## 2. Building blocks

- **Draw**: `draw.rect/ellipse/star/line/path/freehand/brush {... fill, stroke, object}`; colours are
  `#rrggbb[aa]` (`#e33` is refused). Pass `object` explicitly: `true` is a drawing object, `false` a raw shape
  that merges with what is under it (when omitted, the Object Drawing setting decides; it was on in a fresh
  headless session). `draw.rect_primitive/oval_primitive` keep radii and angles editable. Text: `text.create`.
  Import: `file.import {path (.svg/.png/.jpg/.bmp/.webp/.gif/.psd/.wav/.ogg/.mp3)}` or `file.import_to_library`.
  `file.open` also reads a Lottie `.json`/`.lottie` as a new document (read `left_out`).
- **Symbols**: `modify.convert_to_symbol {name, kind:graphic|movie_clip|button}` on the selection (drawing
  something selects it). Empty symbol: `library.new_symbol {name, kind}` (opens it; `symbol.exit` returns).
  Reuse with `library.place {symbol,x,y}`. Name every layer (`layer.rename`) and symbol.
- **Classic tween** (symbol instance A to B): put the object on frame 0, `timeline.insert_keyframe {frame:N}`,
  **`timeline.goto {frame:N}`** (inserting does not move the playhead, so the edit would land on frame 0),
  change the object there (`element.set_transform {x,y,sx,sy,rotation}`), then
  `timeline.create_tween {frame:0, easing}`. This also accepts a raw shape (0.4.0); convert to a symbol for
  clean scale/rotation tweens. `timeline.create_shape_tween` morphs raw shapes (hints: `tween.add_hint`).
- **Motion tween** (per-property keys, path): `timeline.create_motion_tween {frame:0}` (a one-frame span grows
  to one second; raw art, bitmaps, groups or several objects become one symbol, type set by `kind`, reported as
  `symbol`), then `motion.set_key {property:x|y|scale_x|rotation|alpha|..., frame, value}`,
  `motion.set_ease {easing, property, frame}`, `motion.set_path {d}`, `motion.info {frame}` (shape, keys,
  eases, values). `timeline.resize_span`, `motion.split/join` retime.
- **Eases**: preset names (`Linear`, `QuadInOut`, ... `ElasticInOut`), `{classic:-100..100}`,
  `{bezier:[x1,y1,x2,y2]}`, `{custom:[[x,y],..]}`, `{saved:name}` for `timeline.set_easing`, `motion.set_ease`,
  `ease.set`. `ease.list` shows presets and saved eases; `ease.save {name}` keeps one for reuse. Vary eases
  by property group (`ease.separate`) rather than one ease on everything; overshoot sparingly.
- **Timeline**: `timeline.insert_frame/remove_frame/insert_keyframe/insert_blank_keyframe/move_spans`,
  `timeline.reverse_frames`, `timeline.stagger_frames`, `timeline.convert_to_frame_by_frame {every}` (tweens to
  keys), `timeline.next_keyframe/prev_keyframe`, `layer.new/new_folder/toggle_mask/add_motion_guide/set_parent/
  set_opacity/set_onion`, `layer.set_effects` (colour, blend, filters on a whole layer), `scene.*`.
- **Repetition**: `array.create` (linear, radial, grid from one selected instance), `array.create_timeline`.
- **Rigs and depth**: `bone.add/pose/solve/set_spring/paint_weights`; `layer.set_parent` follows a parent
  layer's object; `camera.add/set` plus `layer.set_depth`/`layer.set_attached` for pans and parallax.
- **Sound**: `sound.place {sound, layer, frame, sync}`, `sound.analyse`, `sound.lip_sync`,
  `sound.to_keyframes` (audio to a property), `sound.split`; `in_sec`/`out_sec` on `sound.set`/`sound.place`.
- **Data tables**: `data.import_table` + `data.bind` drive a property from a CSV/JSON column; `data.bake`.
- **Reuse**: `macro.run {steps:[{cmd,params}]}` runs steps as one undo step that rolls back on failure;
  `file.new_from_template`; `file.templates` lists templates.

## 3. Verify loop (mandatory)

After each block, not only at the end:
1. **Numbers**: `anicraft_document` (layers, keyframes with `start`/`duration`/`tween`/`motion`, `movie_frames`,
   library). Typical slips: a span shorter than intended, a tween on the wrong layer, a keyframe at the
   wrong 0-based frame, the selection acting on another layer.
2. **Look**: `anicraft_render {frame, scale:0.5}` (PNG, exactly as exported) at the first frame, a mid-motion
   frame, the end frame and, for fast moves, 2-3 neighbours. For motion also `motion.info {frame}`.
   Check legibility, clipping at the stage edge, squash/stretch pops, overshoot, loop seam (last frame to
   first), and text/gradient edges.
3. **Cheap clip**: export a quarter-scale GIF (`file.export_gif {path, scale:0.25}`) in a scratch folder and
   check the result's `frames`, `width`, `height`.
4. Before saving: no stray test layers, names sensible, stage size/fps right, `movie_frames` as planned.
5. **Fresh-eyes review** (anything beyond a small edit): a fresh subagent with clean context gets only a
   frame strip (frames every 2-4 frames across the key moves), the plan with the motion source and rule,
   and this list of tells; it plays animation director who did not make this and lists what looks like a
   preset or template, timing/legibility failures and loop pops, ordered by severity with a one-line fix
   direction each; no praise. Address severe findings; report what you skip. Inside a subagent, return the
   strip, plan and tells to the orchestrator.

Default tells: the same ease on every tween; everything slides in with a fade; a bounce with no squash and no
shadow; the logo that spins in; constant-speed loops with a visible seam; every item offset by the same stagger.

## 4. Save

`file.save_as {path}` (path inside the write root; descriptive name such as `logo-bounce-v1.anicraft`), later
`file.save`, which refuses if the file changed on disk since you last saved (use a new name). Never replace the user's existing document unless asked. The headless session is lost when the
server stops: save before finishing. Unsaved or replaced files need `confirm`, see section 0.

## 5. Show and approve (mandatory final phase)

The headless session has no window, so the user cannot see the work until it is saved and the real app opens.
(Open-window mode: the edits are already on screen; save, skip step 2 and ask.)

1. **Save** the `.anicraft` in the project directory (absolute path noted); optionally also a small preview
   GIF or still beside it.
2. **Open AniCraft on that file, detached** (desktop entry: `Exec=anicraft %f`, MIME
   `application/x-anicraft`): `setsid anicraft /abs/path/project.anicraft >/dev/null 2>&1 &`. If the user
   already has AniCraft open, tell them to open the file there instead of launching a second copy.
   Do not leave an instance you started running unless the user wants it; close nothing they opened.
3. **Stop and ask**: give the full path, ask the user to accept or describe changes. No final export (other
   formats, sizes, Lottie, video) before explicit acceptance. Silence or a vague reaction is not acceptance.
4. **Loop on changes**: apply, redo the verify loop for what changed, save, reopen/reload, ask again.
5. **Inside a subagent** (cannot ask): do steps 1-2, return the path(s) and a short summary (stage, fps,
   frames, layers, symbols) and state **awaiting user approval**.

## 6. Export (after acceptance)

`anicraft-cli formats` lists the built-ins; each maps to a command taking `path` (or `dir`), `from`/`to`
(0-based, "movie frames", all scenes in order), `scale`, `confirm`:

| Goal | Command | Notes |
|---|---|---|
| Looping web graphic | `file.export_gif`, `file.export_apng`, `file.export_webp` | APNG/WebP: full colour, transparent by default (`background:false`); `loop` true/false/count. Above 50 fps a GIF keeps fewer frames at the same running time |
| Still | `file.export_png {frame, background}`, `file.export_svg {frame}` | `background:false` = transparent PNG; a frame past the current scene's end is refused |
| Frames | `file.export_png_sequence {dir}`, `file.export_svg_sequence {dir}` | writes `frame_00001.png...`; empty folder |
| Game sprites | `file.export_sprite_sheet {path,columns,padding}` | `path` must be `.png`; writes a `.json` frame map (durations in ms) beside it |
| Video | `file.export_video {path (.mp4/.m4v/.mov/.webm), audio, crf?, max_bitrate?}` | MP4 uses the built-in H.264/AAC encoder (no ffmpeg); WebM, 4:2:2/4:4:4 or lossless need ffmpeg with that encoder. Result says `encoder` |
| Vector | `file.export_lottie {path}` | keyframes and Bezier eases, placed bitmaps; read `notes`/`report` for what was left out |
| Web page | `file.export_html {path}` | one self-contained page, sound embedded |
| All configured | `publish.settings_set`, `file.publish` | default settings wrote only `<name>.html` next to the document; a failed format makes the call a tool error |

Results report `written`, `frames`, `width`, `height`: check them. Rendering is CPU only; use a small `scale`
for drafts. Existing target: pass `confirm:true` only for files you may replace; the source document is never
replaced by an export.

## 7. Gotchas

- Default stage is 1280x720 at 24 fps, white: set the real size before drawing.
- `anicraft_render` defaults to 0.5 scale; pass `scale:1` to judge small type or thin strokes.
- Out-of-range `from`/`to` does not fail (the range is clamped); read the returned `frames`.
- Stroke or fill drawn with `object:false` merges with raw shapes beneath it; use `object:true` for assets.
- A Lottie exported by AniCraft from a classic tween, reopened with `file.open`, came back as a blank
  one-frame document (`left_out`: animated groups held). Keep the `.anicraft` as the source; do not verify a
  Lottie export that way.
- Release notes list a known issue: legacy `.fla` import drops classic-tween easing (tweens become linear).
- Several selected layers or a stale selection change what a command touches: `layer.select {layer}` first.
- A document can exceed one frame's work allowance; the result then has `left_out:true` and a `warning`.
- Real-time scripts: only a subset of ActionScript runs (timeline control); keep logic out of the animation.
- Early alpha: if a feature misbehaves, find another route and tell the user once.
- Cleanup: delete only scratch files you created.
