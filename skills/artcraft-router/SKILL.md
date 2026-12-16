---
name: artcraft-router
description: "Choose the right ArtCraft skill(s) for a creative request that spans apps or has an ambiguous deliverable: landing page with custom icons, animated vector scene vs video overlay, procedural material vs painted mesh, podcast from a script, magazine with retouched photos, report or deck with data, 3D part plus drawing, or a documentation set (as-built, runbook, risks) with diagrams. Includes independent SolidCraft CAD. Skip when one app skill clearly matches."
license: MIT
metadata:
  author: dnviti
  version: "1.0.0" # x-release-please-version
---

# ArtCraft router

Load only the skills listed below for the request.

If the client shows one `ArtCraft` server instead of per-app tools, use `craft_list_apps {}` and select
the app ID before searching. `craft_find_tools {"app":"figcraft","query":"screenshot"}` searches that app
only; use `craft_describe_tool {app,tool}` for the schema, then `craft_call_tool {app,tool,arguments}`.
The app's own commands and approval steps stay the same. If access is off, ask the user rather than
registering another server to get around the setting.

## Primary skill by intent

| Request | Skill |
|---|---|
| UI, app/web screens, landing page, dashboard mockup, wireframe, design system, prototype, design to code | `figcraft-design` |
| Logo, icon set, badge, vector illustration, pattern, poster, business card, SVG/AI/EPS artwork | `vectorcraft-illustration` |
| Multi-page print: magazine, book, brochure, catalogue, spreads, PDF/X, IDML, EPUB | `designcraft-layout` |
| Slide deck, pitch, talk, .pptx | `deckcraft-presentations` |
| Raster retouch, background/object removal, compositing, layers, PSD | `photocraft-images` |
| Photo library, culling, keywords, albums, raw development, batch photo export | `lightcraft-photos` |
| Video editing on a timeline, captions, colour grade, video export | `filmcraft-video` |
| Motion graphics, animated titles, lower thirds, VFX, keying, Lottie | `effectcraft-motion` |
| 2D vector animation: animate symbols, frames and tweens on a stage | `anicraft-animation` |
| Tileable procedural material, node graph, parameter-driven PBR maps | `materialcraft-materials` |
| Texture a specific mesh: UVs, mesh-map baking, layered painting | `texturecraft-painting` |
| Audio editing, mixing, mastering, MIDI, songs, beats, sampled instruments | `soundcraft-audio` |
| Text to speech, synthetic voice-over or narration from a script | `soundcraft-tts` + `soundcraft-audio` (needed at the import/master step) |
| Single-flow document: letter, report, CV, contract, .docx | `wordcraft-documents` |
| Documentation of a system or codebase as a set of deliverables with diagrams and tables | `artcraft-documentation` |
| Spreadsheet, workbook, budget, financial model, pivot, .xlsx/.csv | `gridcraft-spreadsheets` |
| Existing PDF: merge, edit, fill, sign, redact, OCR, PDF/A | `pdfcraft-documents` |
| 2D technical drawing, floor plan, DXF/DWG, plot at scale | `cadcraft-drawings` |
| 3D part, enclosure, bracket, STEP/STL/3MF | `solidcraft-cad` |

Boundaries: screens never go to vectorcraft or photocraft; single-flow documents go to wordcraft, not
designcraft; cut footage in FilmCraft, composite titles and effects in EffectCraft, and animate vector symbols
in AniCraft. Edit recordings in SoundCraft; generate speech with `soundcraft-tts`. Retouch pixels in PhotoCraft;
organise photo libraries and develop raw files in LightCraft.

## Common combos

| Request | Primary | Add secondary when |
|---|---|---|
| Landing page or app UI with original icons/illustrations | `figcraft-design` | `vectorcraft-illustration` when drawing the custom assets |
| Brand identity | `vectorcraft-illustration` (the mark) | `figcraft-design` for UI/design system, or `designcraft-layout` for print collateral, once the mark is approved |
| Video with narration | `filmcraft-video` | `soundcraft-tts` + `soundcraft-audio` (import/master step) for a separately mastered voice-over; otherwise FilmCraft's own `tts.*` commands |
| Video with an animated title | `filmcraft-video` | `effectcraft-motion` when building the title |
| Podcast from a script | `soundcraft-tts` + `soundcraft-audio` (needed at the import/master step) | `soundcraft-audio` also covers music beds, multi-track mix and edits beyond the TTS master |
| Magazine with retouched photos | `designcraft-layout` | `photocraft-images` for pixel retouch, or `lightcraft-photos` for raw development |
| Texture a model with a custom procedural surface | `texturecraft-painting` | `materialcraft-materials` for the graph. Pass the `.mcmat` published by MaterialCraft 0.5.0 (TextureCraft 0.7.3 loads it), or exported texture maps for older TextureCraft builds. Keep the graph for future edits. |
| Deck with custom charts | `deckcraft-presentations` (native charts) | `gridcraft-spreadsheets` only if a workbook is a deliverable or the data needs modelling |
| Part plus drawing | `solidcraft-cad` | `cadcraft-drawings` when drafting the dimensioned 2D sheet (CadCraft redraws from the part's parameters) |
| Report with data | `wordcraft-documents` | `gridcraft-spreadsheets` when the numbers need a workbook |
| Documentation set or architecture docs (as-built, runbooks, risks, open questions) with diagrams | `artcraft-documentation` | `wordcraft-documents` when assembling each .docx, `vectorcraft-illustration` when drawing the diagrams, `deckcraft-presentations` for a summary deck |

## Rule

Load a secondary skill only when that step is actually reached, not upfront.
