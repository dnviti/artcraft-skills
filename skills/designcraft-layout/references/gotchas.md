# DesignCraft gotchas (re-run on 0.23.0 unless marked otherwise)

- **Roots**: since 0.23.0 `designcraft-cli mcp` refuses to start without both automation roots (only `--connect PORT`
  needs none). They confine open/save/place/export and the files a document links; a path outside returns
  `automation path rejected: outside the write root ...`. That is a permission denial: do not work around it with
  the unconfined routes. The standalone CLI `run`/`script` routes are never confined: use them only for CLI work the
  user asked for, in a scratch directory, not to bypass an MCP grant.
- A linked image outside the read roots opens as `status: "missing"` in `links.list` and a `missingLink` preflight
  error, although the file is there.
- **`designcraft --help`** on the GUI binary is treated as a file name, starts the app and writes a log
  under `~/.config/designcraft/` (observed on 0.14.0, not re-run). Use `designcraft-cli`.
- `frame.create {content:"text", text}` returns `{id, story}`; `frame.create {content:"graphic"}` returns `{id}`;
  `shape:"rectangle"` with `content:"graphic"` gives a colour box once `object.fill {swatch}` runs.
- Text frames made with `frame.create` have one column unless `object.textFrameOptions` says otherwise; the
  document's `columns` applies to the grid/guides and to autoflowed frames (one frame per column).
- A headline in a box that is too small reports `overset` (preflight: "Overset text: N characters"). Enlarge the
  frame or reduce the size, the text is not lost; exports warn that those characters are left out.
- `file.place {path, frame, autoflow:true}` -> `{overset, pagesAdded, story, warnings}`. `page` + `rect` also
  autoflows, but fails with `autoflow works only from a frame on a document page` while a parent-page frame is
  selected (for example the folio you just created): `edit.deselectAll` first.
- Imported text keeps the styles of the source (Markdown: `Normal`, `Heading 1`, `List Paragraph`) or the default
  style; restyle with `style.paragraph.apply` (select the frame with `selection.set` first) or pass `styleMap`.
- Parent items: create with `spread:{kind:"parent", index:0}`. New pages already have `A-Parent`, so they show at
  once; no `layout.pages.applyParent` is needed for it. In facing spreads the left parent page is x 0..W, the right
  W..2W; an item at x=36 shows on left pages only (page 1 is a right page).
- Page-number marker in text is U+E000 (`\u0018` renders as a box). Footers should sit in the bottom margin, which
  autoflowed frames (they span the margin box) do not cover.
- Quotes: `frame.create`, `story.setText` and `set_story_text` keep straight quotes as sent; `text.insert` (unless
  `raw:true`) and `type_text` make them curly. `--` stays two hyphens: type real dashes.
- `find.find`/`find.change` with `grep:true` is case-sensitive (`(?i)` turns that off); plain search is not.
- In `batch`/script params `$$` writes a literal `$` (`"$$1"` passes the GREP group `$1`); `"$0.x"`/`"${0.id}"`
  are references to earlier results.
- `render_page` renders printing items only (no guides, no non-printing layers); bleed is excluded unless
  `bleed:true`. Scale is pixels per point (default 1 = 72 ppi); use 1.5-2 for reading small text.
- `inspect_document` can be long: it lists every item; use `get_story` for text and keep the doc small when testing.
- `edit.undo` after a failed `batch` to revert applied steps; `batch` is not atomic.
- Saving: `save_document` without `path` writes back to the document's own file; a new document needs a path (the
  extension is added). If the file changed on disk since it was opened or saved, saving is refused
  (`onDiskChanged`), also with the same `path`: reopen it.
- Export PDF: `standard:"x1a"` converts everything to CMYK/spot (no RGB, no transparency); other presets keep live
  transparency; `flatten` controls rasterisation (`high|medium|low|ppi`). `pages` is 1-based,
  `render_page`/`export_png` `page` is 0-based.
- Fonts: without fonts set, text uses the bundled Source Serif 4. `font.list` reports only the faces the document
  uses (`[]` on a new document), with `matchStatus` and `source`; use `fc-list` for installed families.
- Open-window tools (`screenshot`, `click`, `ui_*`) and UI commands (`view.*`, ...) fail headless; use `render_page`.
- `table.insert` needs a text insertion point (`text.select` first). Other table commands without a table selection
  need `table` (and `story` when a table id repeats in several stories).
- A table wider than its frame keeps its column widths and runs past the edge: `preflight.run` says nothing.
- Story and text offsets are UTF-8 byte offsets.

## Release 0.23.0 changes that touch layouts (GitHub release v0.23.0, 20 Dec 2026)

Release notes, not exercised: right-to-left and Indian-language composition and hyphenation, footnote text searched by
Find/Change, object style and character/paragraph style keyboard shortcuts, `.ai` artboard choice, linked files
rechecked when the app regains focus, PDF image downsampling settings. Composition changes (line fitting, optical
kerning, table spacing, auto-fit) mean an older document can reflow: render and re-run preflight after reopening it.
