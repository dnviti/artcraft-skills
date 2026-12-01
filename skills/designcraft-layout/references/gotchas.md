# DesignCraft gotchas (observed on 0.14.0; re-run on the installed 0.22.0 where marked "0.22.0")

- **Roots**: MCP launched with roots confines open/save/place/export (and the files a document links); a path outside
  returns `automation path rejected: outside the write roots ...`. That is a permission denial: do not work around it with
  the unconfined routes below. Without roots (stock `designcraft-cli mcp`) access is unconfined (tested on 0.14.0). The
  standalone CLI `run`/`script` routes are never confined: use them only for CLI work the user asked for, in a scratch
  directory, not to bypass an MCP grant.
- **`designcraft --help`** on the GUI binary is treated as a file name, starts the app and writes a log
  under `~/.config/designcraft/`. Use `designcraft-cli`.
- `frame.create {content:"text", text}` returns `{id, story}`; `frame.create {content:"graphic"}` returns `{id}`;
  `shape:"rectangle"` with `content:"graphic"` gives a colour box once `object.fill {swatch}` runs.
- Text frames made with `frame.create` have one column and no inset unless `object.textFrameOptions` says
  otherwise (0.22.0: `inspect` shows `columns:1`); the document's `columns` applies to the grid/guides and to autoflowed frames.
- A headline in a box that is too small returns `overset` (preflight: "Overset text: N characters").
  Enlarge the frame or reduce size, the text is never lost.
- `file.place {path, frame, autoflow:true}` -> `{overset, pagesAdded, story, warnings}`. 0.14.0 refused `page` + `rect` (no frame) with
  `autoflow:true` (`autoflow works only from a frame on a document page`); on 0.22.0 the same call for a .txt created the frame
  and flowed the text (11 pages added in a 1-page A5 test), so check the result instead of relying on the old refusal.
- Imported text keeps the document's default paragraph style unless you `style.paragraph.apply` after
  (select the story first with `selection.set` on the frame) or pass `styleMap`.
- Parent items: create with `spread:{kind:"parent", index:0}`; they only show on pages after
  `layout.pages.applyParent`. In facing spreads the left parent page is x 0..W, the right W..2W; an item at x=36 shows on left pages only.
- Page-number marker in text is U+E000. Footers should sit inside the bottom margin region of the page
  that is not covered by autoflowed frames (autoflow frames span the whole margin box).
- `render_page` renders printing items only (no guides, no non-printing layers); bleed is excluded unless
  `bleed:true`. Scale is pixels per point (default 1 = 72 ppi); use 1.5-2 for reading small text.
- `inspect_document` can be long: it lists every item; use `get_story` for text and keep the doc small when testing.
- `edit.undo` after a failed `batch` to revert applied steps; `batch` is not atomic.
- Saving: `save_document` without `path` writes back to the document's own file; for a new document a path is required.
- Export PDF: images are included at their placed resolution; `flatten` controls transparency rasterisation (`high|medium|low|ppi`);
  `standard:"x1a"` converts everything to CMYK/spot (no RGB, no transparency); other presets keep live transparency (0.22.0 notes).
  `pages` is 1-based, `render_page`/`export_png` `page` is 0-based. 0.22.0: a 4-page A5 `x4` export with parent folios and
  `bleed:true, marks:true` validated clean with `validate-pdf`; an x1a export validates as x1a and fails the x4 checks.
- Fonts: Liberation Serif/Sans/Mono are installed (`fc-list`); the default text face is a serif. `font.list` reports only the faces
  the document uses (exercised on 0.22.0: `[]` on a new document), with `matchStatus` and `source`; use `fc-list` for installed families.
- Desktop-only tools (`screenshot`, `click`, `ui_*`) fail on the headless MCP; use `render_page`.
- Table commands without a table selection need `table` (and `story` when a table id repeats in several stories).
- Story and text offsets are UTF-8 byte offsets.

## Release 0.22.0 notes that touch layouts (GitHub release v0.22.0, 28 Nov 2026)

Release-doc evidence, not exercised: right-to-left binding and paragraph direction controls (`new_document {binding:"rightToLeft"}`
is in the 0.22.0 schema), `anchored.insert` accepts text frames, live transparency kept in non-X-1a PDF presets, Compress Images
also compresses greyscale images coloured by a swatch, Croatian hyphenation, hidden frames and layers hide their character marks.
