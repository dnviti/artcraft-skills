# AniCraft command catalog (v0.4.0)

Read from `anicraft-cli commands` of the installed 0.4.0 (437 commands; `mutates` flags in the JSON).
Find the live list with `anicraft_commands {filter}`; never call it unfiltered in a long session. Params
marked `?` are optional. Frames are 0-based in params. Most commands act on the current layer, frame and
selection when `layer`/`frame` are omitted: pass them explicitly.

## Document and files

| Id | Params |
|---|---|
| `file.new` | `{width?, height?, fps?}` (blank 1280x720, 24 fps) |
| `file.new_sample` | `{which?: demo\|interactive\|arm}` |
| `file.new_from_template` / `file.templates` | `{template?\|path?}` / `{folder?}` |
| `file.open` / `file.save` / `file.save_as` | `{path, confirm?}`; open: `.anicraft`, `.fla`, `.xfl`, Lottie `.json`/`.lottie`; save: `path?` |
| `doc.set_stage` / `doc.info` | `{width?,height?,fps?,background?:"#rrggbb"}` / `{}` |
| `file.import` | `{path (svg/png/jpg/bmp/webp/gif/psd/wav/ogg/mp3), x?, y?, cx?, cy?, layer?: new\|active, match_stage?}` |
| `file.import_to_library` | `{path, name?}` |
| `file.import_video` / `file.video_info` | `{path, mode?: frames\|reference}` / `{path}`; needs the user's ffmpeg |
| `file.drop` | `{paths, to: stage\|library\|timeline, ...}` |
| `edit.undo` / `edit.redo` | `{}` |

## Drawing and symbols

`draw.rect {x,y,w,h,radius?,fill?,stroke?,stroke_width?,object?}`, `draw.ellipse {x,y,w,h,...}`,
`draw.star {cx,cy,outer,shape?,sides?,...}`, `draw.line {x0,y0,x1,y1,...}`, `draw.path {d,...}`,
`draw.freehand {points,mode?}`, `draw.brush {points: [[x,y,pressure?]..], preset?}`, `draw.erase`,
`draw.rect_primitive {x,y,w,h,radius?\|radii?}`, `draw.oval_primitive`, `modify.primitive`,
`draw.object_drawing {on?}`, `paint.lasso_fill {points}`, `paint.bucket {x,y,color?}`, `paint.set_fill {type: solid\|linear\|radial\|bitmap, color?, stops?}`,
`text.create {text,type?,x?,y?,font?,size?,color?}`, `text.fonts`.
`raw.select_area {points, add?}`, `raw.select_wand`, `modify.smooth/straighten/optimize/distort/create_object`,
`modify.distribute_to_keyframes/break_apart_to_layers/layers_to_symbol`, `array.create {mode: linear\|radial\|grid, count, ...}`,
`array.create_timeline {duration}`, `library.new_symbol {name?, kind?}`, `library.symbol_frames`,
`modify.convert_to_symbol {name?, kind?}`, `modify.group`, `modify.break_apart`, `library.place {symbol,x?,y?}`,
`symbol.edit {id?|symbol?}` / `symbol.exit {all?}`, `element.select {ids}`, `element.set_transform {x?,y?,sx?,sy?,rotation?}`,
`element.set_alpha {alpha: 0..1}`, `element.set_color_effect`, `element.set_filters {filters}`, `element.set_blend {mode}`,
`element.set_loop {loop?: loop\|play_once\|single_frame, first_frame?, keyframe?}`, `element.rename`, `instance.set_name`.

## Timeline, tweens, eases

| Id | Params |
|---|---|
| `timeline.insert_keyframe` / `insert_blank_keyframe` | `{layer?, frame?, count?, advance?}` |
| `timeline.insert_frame` / `remove_frame` / `clear_keyframe` | `{layer?\|layers?\|all_layers?, frame?, count?}` |
| `timeline.move_keyframes` / `move_spans` / `resize_span` | `{from,to?,by,layer_by?}` / same + `copy?` / `{frames, scale_keys?}` |
| `timeline.create_tween` | `{layer?\|layers?, frame?, count?, easing?}` classic tween |
| `timeline.create_motion_tween` | `{layer?, frame?, kind?: graphic\|movie_clip\|button}` (raw art, bitmaps, groups or several objects become one symbol) |
| `timeline.create_shape_tween` | `{layer?\|layers?, frame?, count?, easing?}`; `tween.add_hint/move_hint/hints` |
| `timeline.remove_tween` | `{layer?\|layers?, frame?, count?}` |
| `timeline.reverse_frames` / `convert_to_frame_by_frame` | `{layer?\|layers?, frame?, count?}` / same + `every?` |
| `timeline.stagger_frames` | `{layers\|layer?, interval (-100..100), ...}` |
| `timeline.set_frame_effects` | colour effect/filters on keyframes |
| `timeline.set_easing` | `{easing: preset\|{classic}\|{bezier}\|{custom}\|{saved}\|{plugin}, group?}` |
| `timeline.set_orient` / `set_keep_area` / `set_label` | `{orient\|keep_area\|label,...}` (keep_area = squash and stretch that keeps area) |
| `timeline.goto` / `next_frame` / `prev_frame` | `{frame}` |
| `timeline.next_keyframe` / `prev_keyframe` | `{layer?\|layers?\|all_layers?}` |
| `motion.set_key` | `{property: x\|y\|scale_x\|scale_y\|rotation\|skew\|alpha\|brightness\|tint..\|filter.<slot>.<prop>, frame, value}` |
| `motion.set_ease` / `remove_key` / `move_keys` | `{easing, property?, frame?}` / `{property?, frame?}` / `{keys,by}` |
| `motion.set_path` / `clear_path` / `orient` / `add_point` / `pin_point` | SVG path data `{d}` in stage space; anchors |
| `motion.split` / `motion.join` / `motion.info` | `{layer?, frame?}` |
| `ease.list` / `ease.info` / `ease.set` / `ease.save` / `ease.separate` | easing editor; `ease.add_point/move_point/move_handle` shape a curve |

Easing names are the presets (`Linear`, `QuadIn` ... `ElasticInOut`); `ease.list` returns the exact set.

## Layers, camera, rigs, sound

`layer.new/new_folder/delete/rename/select/move/toggle_visible/toggle_lock/toggle_outline/toggle_mask/set_type/set_opacity/set_onion/set_color/set_height/set_properties/properties`,
`layer.add_motion_guide`, `layer.effects` / `layer.set_effects {layers?, alpha?, blend?, filters?, clear?}`, `layer.set_parent {parent, layer?}` (`layer.parents`), `layer.set_depth {depth, key?}`,
`layer.set_attached`, `camera.add/set/info {x?,y?,zoom?,rotation?,frame?}`, `scene.new/duplicate/select/...`,
`bone.add/add_in_shape/bind/pose/solve/set_limits/set_spring/enable_springs/paint_weights/info`,
`sound.place {sound,layer?,frame?,sync?}`, `sound.set/remove/split/analyse/lip_sync/to_keyframes` (`set`/`place` take `in_sec`, `out_sec`), `layer.set_volume`.

## Data, macros, scripts

`data.import_table/set_table/bind/bake/list`, `macro.run/save/history/list` (steps use `{cmd, params}`),
`script.set/check/list` (ActionScript 3 subset kept as text; timeline-control scripts run),
`control.test_movie {frames?, events?}` (simulated play with input events).

## Export commands

`file.export_png/svg/png_sequence/svg_sequence/sprite_sheet/gif/apng/webp/video/lottie/html/audio/plugin`,
`file.export_formats`, `publish.settings_get/set`, `file.publish {formats?, confirm?}`.
CLI equivalent (flags 1-based): `anicraft-cli export FILE --format ID --out PATH [--from N --to N --frame N --options JSON]`,
`formats`, `render`, `render-seq`, `gif`, `apng`, `webp`, `info`, `new --out F [--width --height --fps]`.

## Observed in v0.4.0 (scratch runs, headless)

- Symbol + keyframe 23 + `timeline.goto` + `set_transform` + `create_tween`, and `create_motion_tween` +
  `motion.set_key`, worked; GIF, APNG, WebP, sprite sheet, PNG/SVG sequences, Lottie, HTML, MP4/M4V/MOV
  (`encoder: built-in`) and WebM (`ffmpeg`) wrote files.
- Refused with explanatory errors: writing outside the write root, `ffmpeg` over MCP, replacing an export
  without `confirm`, exporting over the source document (even with `confirm`), saving over a file changed on
  disk. 4:4:4 MP4 failed on a machine whose ffmpeg lacked libx264.
- A 60 fps GIF of 24 frames stored 20.
- Not exercised: open-window and bridge modes, plug-ins, `.fla`/`.xfl` import, data tables, bones, sound.
