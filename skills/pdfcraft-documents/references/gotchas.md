# PdfCraft gotchas (exercised on the installed 0.22.0 unless marked otherwise)

- Nothing is written until `doc_save`; edits are in memory. A new doc from `doc_create` has `path:null` until saved.
- `doc_save` with `path` -> full rewrite to the new file, the document then points to that file. Without `path` -> in place.
  The original stays safe only when you always pass a new path.
- `redact_mark` is only a mark (`marks_pending`). `doc_audit_redactions` before applying reports `unapplied-mark`;
  after apply and save it reports `count:0`. In testing, `redact_apply` removed the text from the content stream
  (`strings`/`pdftotext` on the saved file find nothing) and drew black boxes (with overlay text in red).
- Pattern `email` removes the whole address (`pattern` also takes `phone`, `credit-card`, `ssn`, `date`, `iban`; `regex`
  with optional `validate: luhn|mod97|iban` is for your own patterns); `words:["Mario Rossi"]` matches only that phrase,
  so add variants ("M. Rossi", "ROSSI") yourself. Labels like "Name:" stay: say so. One selector per `redact_mark` call
  (exercised: two selectors in one call are refused).
- `redact_apply` returns `save_as` (`<name>_Redacted.pdf`), `identification` (what became of PDF/A and PDF/UA claims) and
  `still_holding` (bookmarks, attachments, comments, XMP that still hold removed text). A saved redacted file still had 3
  `doc_hidden_info` metadata items in the exercised run: sanitise when privacy matters.
- `sign_document` returns the path it wrote (`out`) and leaves a signature that shows `status:"unknown"` for self-signed IDs.
  After signing, further edits create a new revision or invalidate it.
- `form_add_field` rects are top-left origin; `form_detect_fields` returns bottom-left rects; `doc_compare` rects too.
- `form_fill` regenerates appearances; Thai is drawn from the built-in face, other glyphs the field font can't draw are saved
  but display `?` (see `warnings`).
- `doc_protect` / `doc_remove_hidden` take effect on the next save; `doc_unprotect` requires the permissions password.
- `doc_optimize` refuses signed documents and writes a copy; `doc_reduce` writes nothing if the result is not smaller (`written:false`).
- `text_edit` / `page_add_text` use standard fonts or fallback faces: matching a document's exact embedded font is not guaranteed.
- `doc_compare` is `enabled:false` in `command_list` until two docs are open.
- Scanned pages: `text_extract` empty; OCR (`ocr_recognize`, English models only) adds invisible text, the image is unchanged.
- `ocr_recognize` skips pages that already contain text unless `skip_text_pages:false`.
- Tool schemas may be deferred: ToolSearch by exact name (compact server: `tool_search {name}` then `tool_call`);
  `command_list` output is ~68 KB unfiltered (always use `filter`).
- Output PNGs from `render_preview` are saved under the session tool-results folder; they are not part of your project.
- Opening the app: if a PdfCraft window is already running, `pdfcraft file.pdf` hands the file to it (no new process).

## Release differences: installed 0.22.0 vs official v0.23.2

Sources: release notes of tags v0.22.0, v0.23.0, v0.23.1, v0.23.2; `docs/mcp.md` (identical at v0.22.0 and v0.23.2); source diff
v0.22.0..v0.23.1 of `crates/automation` and `apps/pdfcraft-cli`; `tools/list` of the installed 0.22.0 (216 tools) and of the
official v0.23.2 `pdfcraft-cli` (217 tools, the only difference being `bookmark_suggest`). Unless marked "exercised", an entry
is schema or release-doc evidence, not a run. "Exercised on v0.23.2" means run headless with that CLI.

- `bookmark_suggest {doc}` (v0.23.1 onward; exercised on v0.23.2, where a plain-text document gives empty `bookmarks` and a
  note; 0.22.0 answers `unknown tool`, exercised): read-only proposal of a bookmark
  tree from tagged headings (`source:"structure"`) or from text size/weight (`source:"layout"`); apply it with
  `bookmark_import`. On 0.22.0 use `text_styles` + `bookmark_from_text_styles`, or `bookmark_from_structure`.
- `accessibility_autotag_apply` (exercised on both): 0.22.0 tags headings and paragraphs; v0.23.1 also marks running
  headers/footers as artifacts and returns `running_text` and `running_count`.
- `opacity` outside 0..1 (`comment_add`, `comment_edit`, ...): v0.23.1 onward refuses it (`opacity must be between 0 and 1`,
  exercised on v0.23.2 with a rectangle at opacity 2); 0.22.0 accepted the same call (exercised), and the source diff says it
  clamped the value (not checked).
- `page_add_text` with Cyrillic: 0.22.0 refuses it (`the standard fonts can't draw "П" (U+041F)`, exercised); v0.23.2 accepts
  it (exercised headless; the render was not inspected).
- `doc_open` and edit results gain `warnings` listing JavaScript errors of a form's scripts (v0.23.1, source diff).
- `doc_save` in place on a file that cannot be replaced (read-only, extended attributes): v0.23.1 adds "save a copy with Save
  As (doc_save with a new path)" to the error; the edit stays unsaved (source diff).
- `doc_print` gains `marks` (`all|trim|bleed|registration|color_bars|page_info`) and `marks_weight` (0.1-4 pt) for printed
  copies only (v0.23.1, schema exercised via `tools/list`; not with `as_image`, `color_management:"app"` or `area`); a caller
  `media` option is replaced by the laid-out paper. In 0.22.0 use `doc_printer_marks` to add marks to the file itself.
- Desktop app `--control`: 0.22.0 takes a control file (`pdfcraft --control FILE`, `pdfcraft-cli ui --control FILE ...`);
  v0.23.x takes a loopback port plus a token (`--control PORT --control-token-file FILE`). Only needed to drive the real
  window; the show-and-approve step does not need it.
- v0.23.0 / v0.23.1 notes are otherwise desktop-only: Finder/Open With, tab groups and split panes, clearer in-place save
  refusals, Windows installer and startup fixes, floating scrollbars, clicking a blank part of the page commits the
  paragraph being edited, Add Text can use installed fonts, drawn signatures keep orientation on rotated pages (signatures
  imported by 0.23.0 are repaired when their profile is available), Wayland Flatpak clipboard.
- v0.23.2 notes (release notes only, documented, not run): F11 full-screen workspace; Add Text draws Greek and Cyrillic with the
  bundled Inter font (desktop app); a form-field focus fix; OCR text selection; stamp placement; Web build clock and host save.
