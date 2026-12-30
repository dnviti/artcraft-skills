# EffectCraft command catalogue (installed build 0.27.0, 770 commands, 308 effects)

Checked against EffectCraft v0.27.0 (github.com/storytold/effectcraft/releases/tag/v0.27.0) and the installed
`effectcraft-cli` 0.27.0 (headless MCP `tools/list`, `command_list`, `get_state`, `renderQueue.formats`). Every
command id below exists in that list; params not re-run on 0.27.0 come from the command docs.

Always confirm with `command_list {filter:"<text>"}` (the `params` doc is authoritative; `?` = optional,
`→` = what it returns; `compact:true` for ids and labels only, `schemas:true` for JSON Schemas). Families by id prefix:
layer 126, view 79 (UI), file 66, keys 37, comp 33, edit 27, effect 25, track 22, essential 22, renderQueue 21,
camera 20, prop 18, mask 18, time 17, text 14, roto 14, help 14 (UI), project 13, footage 12, app 12, puppet 10,
window 9, scriptui 9, anim 9, shape 8, library 8, shortcuts 7, path 7, mediaBrowser 7, playback 6, paint 6, markers 5,
learn 5, templates 5, prefs 5, objectMatte 5, face 5, script 4, render 4, material 4, warp 3, storage 3, paths 3,
light 3, jobs 3, liquify 2, expr 2, contentFill 2, command 2. View/window/help/shortcuts/prefs/learn commands are
panel/UI actions and do nothing useful headless.

## Project and comps
- `file.newProject`, `file.open {path}`, `file.save {path?}`, `file.saveAs {path}`, `file.saveCopy {path}`,
  `file.saveCopyAsXml {path:.ecprojx}`, `file.closeProject`, `file.revert`, `file.openDemoProject`
  (tools `open_project {path|demo|new}`, `save_project {path?}` do the same).
- `file.projectSettings {bitDepth:8|16|32, colorEngine:adobe|ocio, workingSpace:srgb|rec709|rec2020|p3|acescg|aces2065, linearize, hdr, outputSpace, renderer:gpu|software, timeDisplay}`.
- `comp.new {name,width,height,frameRate,duration(s),background(#hex|[r,g,b]),pixelAspect,shutterAngle,motionBlurSamples,renderer:classic3D|advanced3D,open}` -> `{comp}`;
  `comp.settings {comp?,...}`, `comp.open {comp}`, `comp.close`, `comp.workArea {start,end}`, `comp.trimToWorkArea`,
  `comp.setSwitch {switch:hideShy|motionBlur|frameBlending|draft3d, value}`, `comp.addMarker`, `comp.info`, `project.summary`.
- Project panel: `project.newFolder`, `project.rename`, `project.move`, `project.delete`, `project.usage`, `project.duplicate`, `file.removeUnusedFootage`, `file.reduceProject`, `file.collectFiles {folder}`, `file.consolidateFootage`.

## Footage
- `file.import {paths, sequence?, importAs?:footage|composition|compositionLayerSizes, layer?, page?, frameRate?, addToComp?, background?}` -> `{items, comps, errors, warnings}`; `file.importPlaceholder`, `file.importSolid`,
  `file.importLottie {path}`, `file.importProject {path}`, `file.importTimeline {path: xml|fcpxml|otio|edl|aaf|omf}`.
- `file.interpretFootage {items, frameRate, alpha:straight|premultiplied|ignore|guess, colorProfile, loop, pixelAspect, fields}`, `file.replaceFootage {path,item}`, `file.reloadFootage`.
- `footage.missing`, `footage.check`, `footage.relink {item,path}`, `file.relinkFootage {folder, dryRun, wait}`.
- Proxies: `file.createProxy {kind:still|movie, item|comp, resolution}`, `file.setProxy`, `file.useProxy`, `file.setProxyNone`.
- 3D models: `layer.newModel {path: gltf|glb|obj|stl|fbx}`.

## Layers
- Create: `layer.newText {text,name,position,box,font,style,size,fill,stroke,strokeWidth,tracking,leading,justify,allCaps,...}`,
  `layer.newSolid {name,color,width,height}`, `layer.newShape {kind:rect|rounded|ellipse|star|polygon|none,size,fill,stroke,strokeWidth,position,name}`,
  `layer.newNull`, `layer.newAdjustment`, `layer.newCamera {type,preset,zoom,position,poi,dof}`, `layer.newLight {kind,color,intensity,castsShadows}`,
  `layer.new3dPrimitive {kind:cube|sphere|plane|torus|cone|cylinder,...}`, `layer.addItem {item,time,index,position,duration}`, `layer.newContentAwareFill`, `layer.autoTrace`; offsets with `layer.timing {layer,start,in,out}` (comp seconds).
- Edit: `layer.settings`, `layer.setText {layer,range,text,font,size,fill,justify,...}`, `layer.setTransform {layers,prop:anchor|position|scale|orientation|rotation|opacity,value}`,
  `layer.setBlendMode {layers,mode}`, `layer.setTrackMatte {layer,matte,kind:alpha|alphaInverted|luma|lumaInverted}`, `layer.setParent {layers,parent,compensate}`,
  `layer.setSwitch {layers,switch:video|audio|solo|lock|shy|collapse|quality|fx|frameBlend|motionBlur|adjustment|threeD|guide,value}`,
  `layer.setComment`, `layer.precompose {layers,name,mode:move|leave}`, `layer.sequence {layers,overlap,duration,transition}`, `layer.addMarker`.
  Duplicate/split/trim/in-out/time-stretch commands: `command_list {filter:"layer.dup"}`, `"layer.split"`, `"layer.setIn"`, `"time."`.
- Shape contents: `layer.addShapeItem {layer,kind:group|rect|ellipse|star|polygon|path|fill|stroke|gfill|gstroke|trim|repeater|round|offset|pucker|twist|zigzag|wiggle|merge,group}`,
  `shape.newShape`, `shape.newPath {vertices,inTangents,outTangents,closed,fill,stroke}`, `shape.fillStroke`, `shape.dashes.add`, `shape.stroke.taper/wave`.
- Text animation: `layer.addTextAnimator {layer,properties:[anchor|position|scale|skew|rotation|opacity|tracking|fillColor|blur|...]}` -> `{animator}`,
  `layer.addTextSelector {animator,kind:range|wiggly|expression}`, `text.presets`, `text.fonts {query}`, `text.fontFeatures`.

## Properties and keyframes
- Tools: `get_layer {comp?,layer,time?,depth?,flat?}`, `get_property {layer,path,time?}`, `set_property {layer,path,value,time?,expression?}`,
  `add_keyframe {layer,path,time|keys:[{time,value}],value?,interpolation}`. Both take `timeBase: layer|comp`, default layer.
- Commands: `prop.get`, `prop.set {layer,path,value,time,timeBase:layer|comp}`, `prop.toggleAnimation`, `prop.addKey`, `prop.setExpression {layer,path,expression,enabled}`,
  `prop.reset`, `prop.separateDimensions`, `prop.pickWhip {layer,path,target:{layer,path}}`, `prop.convertExpressionToKeyframes`.
- Keys: `keys.select {keys:[{layer,prop,time}]}` then `keys.easyEase|easyEaseIn|easyEaseOut|toggleHold|interpolation|velocity|move|delete|timeReverse|wiggle|smooth|transform`;
  absolute: `keys.set {layer,path,time,newTime,value}`, `keys.setEase {layer,path,time,side:in|out,speed,influence}`, `keys.setSpatialTangents`; `motion.sketch {points}`.
- Layer references also accept `"@id"` (that id only, refused if gone; a bare number can fall back to a stack position).
- Time: `time.set {time|frame|timecode}`, `time.step`, `time.nextKey`, `time.go {to}`.
- Presets: `anim.builtinPresets {category}`, `anim.applyBuiltinPreset {preset,layers}`, `anim.savePreset {path}`, `anim.applyPreset {path,layers}`.
- Expressions: `expr.errors {comp,time}`; the engine is AE-style JS (wiggle, loopOut, linear, ease, thisComp.layer(...), effect(...)("Slider")).

## Effects
- Tools `add_effect {layer,effect,values}`, `list_effects {filter}`. Commands `effect.apply {effect,layers}`, `effect.applyLast`, `effect.remove {layer,effect}`, `effect.toggle`,
  `effect.reorder {effect,index}`, `effect.duplicate`, `effect.reset`, `effect.copy`/`effect.paste`, `effect.pickColor`, `effect.list {filter}` (param ids/ranges/options),
  `effect.warning`, `effect.plugins.list/load` (WASM plug-ins; refused when confined).
- Categories and examples: Keying (Key Light, Color Difference Key, Screen Key, Linear Color Key, Color Range, Advanced Spill Suppressor, Key Cleaner, Inner/Outer Key, Extract, Unmult),
  Matte (Matte Choker, Simple Choker, Refine Hard/Soft Matte, Roto Brush & Refine Edge, Object Matte), Blur & Sharpen (Gaussian, Fast Box, Directional, Radial, Camera Lens, Bilateral, Sharpen, CC Vector Blur),
  Color Correction (Curves, Levels, Color Balance, Lumetri-style, Hue/Saturation, Tint, Tritone, Colorama, Exposure, Apply Color LUT in Utility), Distort (Bulge, Displacement Map, Mesh Warp, Turbulent Displace, CC Lens, Corner Pin),
  Generate (Gradient Ramp, 4-Color Gradient, Fill, Fractal Noise via Noise & Grain, Lightning, Beam, Circle, Grid, Audio Spectrum/Waveform, CC Light Rays/Sweep/Burst),
  Simulation (CC Particle World, CC Particle Systems II, CC Snowfall/Rainfall/Bubbles, Caustics, Wave World, Card Dance, Shatter-style), Stylize (Glow, Cartoon, Mosaic, Find Edges, CC Vignette, Roughen Edges),
  Time (Echo, Posterize Time, Pixel Motion Blur, Timewarp, Time Displacement), Transition (Gradient Wipe, Linear Wipe, Iris Wipe, Block Dissolve, CC Glass Wipe...), Perspective (Drop Shadow, Bevel Alpha, 3D Camera Tracker, CC Sphere),
  Expression Controls (Slider/Angle/Color/Point/Checkbox/Dropdown/Layer Control), Audio (EQ, Reverb, Delay, Compressor...), Immersive Video (VR ...), Utility (Apply Color LUT, Color Profile Converter, HDR Compander).
- Layer styles (drop shadow, glows, bevel, satin, overlays, stroke): `command_list {filter:"style"}`.

## Masks, roto, tracking
- `layer.addMask {layer,shape:rect|ellipse|rounded|polygon|star,rect,mode}`, `mask.new {layer,vertices,inTangents,outTangents,closed,mode}`, `layer.setMask {mask,mode,inverted}`,
  `mask.addVertex/setVertex/moveVertices/deleteVertices/convertVertex`, `mask.featherPoint.add/set/remove/list`, `mask.interpolate`, `mask.remove`.
- Roto: `roto.stroke {layer,kind:fg|bg|refine,points,frame}`, `roto.propagate {direction,wait}`, `roto.span`, `roto.freeze`, `roto.options`, `roto.models`,
  `roto.model.select {id: classical|mobilesam|sam2.1-hiera-tiny|sam2.1-hiera-small|sam2.1-hiera-base-plus|sam2.1-hiera-large}`, `roto.model.download|install|remove`
  (classical is built in; the others are optional, `roto.models` shows their folder under `~/.config/effectcraft/models`), `objectMatte.apply {layer,point,box}` / `.propagate` / `.freeze`.
- Tracking: `track.new {layer,kind,position,rotation,scale,target}`, `track.setPoint {tracker,point,center,featureSize,searchSize}`, `track.options {channel,blur,adaptEveryFrame,action}`,
  `track.analyze {direction,start,end,wait}`, `track.apply {dimensions}`, `track.status`, `track.motion`, `track.stabilize`, `track.mask {method,wait}`, `track.warpStabilizer {layer,wait}`, `warp.analyze`,
  `track.camera {shotType,solveMethod,wait}`, `camera.points`, `camera.createFromSolve {kind:text|solid|null|shadowCatcher|camera}`, `camera.setGroundPlane`, `face.*` (face tracking models).
- Others: `puppet.addPin/movePin/recordPin/follow`, `paint.stroke`, `layer.newContentAwareFill`, `contentFill.*`.

## 3D and cameras
`layer.newCamera/newLight/new3dPrimitive/newModel`, `layer.setSwitch threeD`, `comp.renderer {renderer:advanced3d|classic3d}`, `camera.orbit/pan/dolly`, `camera.orbitNull`, `camera.fromModel`, `camera.stereoRig`, `camera.linkFocusToLayer`, `material.*`, `light.*`.

## Templates and Essential Graphics
`essential.setPrimary {comp}`, `essential.addProperty {comp,layer,path,name,group}`, `essential.addMedia`, `essential.list`, `essential.set {layer,control,value}`,
`essential.exportTemplate {comp,path:.ectemplate,name}`, `essential.importTemplate {path,comp,addToComp}`, `templates.list`, `templates.create {id|path}`, `templates.saveAs {name,...}`.

## Render and export
- `renderQueue.add {comp,comps,template,format:h264|hevc|av1|prores|uncompressed|webm|png|jpeg|tiff|exr|tga|gif|wav|aiff,output,log,quality,resolution:full|half|third|quarter|scale,timeSpan:workArea|comp|custom,start,end,duration,frameRate,skipExisting,storageOverflow,channels:rgb|rgba|alpha,bitrate,webmBitrate,keyframeInterval,proresProfile,exrCompression,exrBitDepth,profile,level,rateControl,webmCodec:vp9|av1,audioBitrate,opusApplication,audio:auto|on|off,proxyUse,effects,motionBlur,colorDepth,...}` -> item;
  `renderQueue.setRenderSettings`, `setOutputModule`, `setOutput {path}`, `render.addOutputModule` (extra outputs), `renderQueue.render {wait:true,allowMissing?}`, `renderQueue.setRender {item,render}`, `renderQueue.progress`, `renderQueue.list/stop/remove/move/duplicate`, `renderQueue.formats`, `renderQueue.templates`, `renderQueue.saveTemplate`.
- Stills: `comp.saveFrameAs {path:.png,time,scale}`, `comp.saveFrameAsPsd`, `comp.saveFrameAsExr`, tool `render_frame {time,max_side,path,transparent,inline}`; `times:[...]` (up to 64) with `columns`, `labels` returns one contact-sheet PNG.
- `render.preRender {comp,output,format}`, `render.saveCurrentPreview`.
- Interchange: `file.exportLottie {comp,path:.json|.lottie,includeExpressions,textAsShapes}`, `file.exportTimeline {comp,path,format:xml|fcpxml|otio|edl|aaf|omf,prerender,precomps,background}`,
  `file.importAep {path,dryRun,allowLosses,applySettings}` / `file.exportAep {path,dryRun,allowLosses}` (After Effects projects; both return a report of what is lost; read it with `dryRun:true` first),
  `camera.exportBlender {path:.py,comp,layer,effect,sensorWidth,unitScale,startFrame,includePoints}` (3D Camera Tracker solve).
- Folder watching: `file.watchFolder {folder}` renders queued `.ecproj`s and writes `<project>.status.json`.
- CLI (standalone work the user asked for): `effectcraft-cli render [--comp C] --out FILE --format F [--start S --end E | --work-area] [--fps N] [--resolution ...] [--quality best|draft] [--channels rgb|rgba] [--jpeg-quality N] [--bitrate KBPS] [--prores PROFILE] [--profile main|main10] [--level auto|4.1] [--rate-control bitrate|quality] [--video-quality N] [--keyint FRAMES] [--audio auto|on|off] [--webm-codec vp9|av1] [--audio-bitrate KBPS] [--opus-app audio|voice] [--exr-compression C] [--exr-depth half|float] [--progress] [--queue] [--allow-missing] [--allow-missing-effects]`,
  `render-frame [--comp C] [--time S|--frame N] [--max-side PX|--scale K] [--out F.png] [--transparent]`, `render --template T.ectemplate --values V.json`, `run --commands FILE|-`, `replay SCRIPT.jsonl`, `bench`.

## Plug-ins and community library
`effect.plugins.list/load/install` (WebAssembly effects; `install` copies into the Plug-ins folder, refused when confined), `effect.helpers.list/scan/load` (out-of-process native effect helpers),
`library.list/refresh/preview/install/update/uninstall/missing/loadInstalled` (community catalogue; `install` and `update` download from GitHub, ask first). Command docs only, not exercised here.

## Jobs
`jobs.list`, `jobs.wait`, `jobs.cancel` for background work (`wait:false` variants: import probing, tracking, roto, render).

## Verified behaviours (smoke test, 0.27.0 headless)
- `comp.new` -> `{comp:id}`; `layer.newSolid`/`newText` -> `{layer:id}` (uids).
- `add_keyframe` with `keys` + `interpolation:"easyEase"` replies with the key list (in/out Bezier).
- `add_effect` Gaussian Blur `{blurriness:5}` -> params paths `effects/#1/blurriness`, `dimensions`, `repeatEdge`.
- `renderQueue.add {format:"h264",output:abs.mp4,resolution:"half"}` then `renderQueue.render` -> 320x180 @12 fps 2 s became a 160x90, 24-frame H.264 (verified with ffprobe).
- `effectcraft-cli script --eval '1+1'` -> `2` (standalone CLI; MCP sessions refuse `script.run` / `run_script`).
- `render_frame {times:[0,1,2,3], columns:2, max_side:100}` -> one 200x112 sheet; PNG sequence, H.264, HEVC, AV1, VP9 WebM, ProRes 4444 (`yuva444p12le`), WebM with `alpha_mode`, Uncompressed, GIF, TGA and EXR renders completed; default bitrate H.264 15000 kbps, HEVC/AV1/WebM 10000 kbps.
- Headless confinement: without roots `save_project` fails (`automation write roots: none`); with roots, saving or rendering outside them or to a relative path fails; `run_script` is refused.
- `file.exportLottie`, and `file.exportAep` (`dryRun`, then `allowLosses`) followed by `file.importAep {dryRun:true}` returned reports on a small solid/text comp.
