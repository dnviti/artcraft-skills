# PdfCraft task map (tool names and params from `tools/list` of the installed 0.22.0; ids 1-based pages, top-left points)

Load schemas first: ToolSearch `select:mcp__pdfcraft__<tool>,...`, or on a `--compact` server `tool_search {name}` then
`tool_call {name, arguments}`. Every tool except open/create/combine/batch/printers takes `doc`. Marked "(v0.23.1)":
not in the installed 0.22.0 (`tools/list` of the official v0.23.2 binary, 217 tools).

## Session and files
- `doc_open {path, password?}` -> {doc, pages, editable, encrypted}; `doc_create {from:"blank", pages, width, height}` |
  `{from:"images", paths, dpi?}` | `{from:"text", text|path}` (WinAnsi only); `doc_list`; `doc_close {doc, discard_changes?}`
- `doc_save {doc, path?, full?, flatten_fill_sign?}`: with `path` = new full-rewrite file; without = in place (incremental)
- `doc_info` (metadata, pages, bookmarks, annotations, fields, links, layers, attachments, fonts, security, repair notes)
- `doc_set_info {key:"Title"|"Author"|"Subject"|"Keywords"|custom, value}`; `doc_initial_view`; `page_number {from,to,style,prefix}`
- `edit_undo`, `edit_redo`

## Pages
- `page_delete {pages}`, `page_move {pages, to}`, `page_rotate {degrees, pages?, subset?, orientation?}`,
  `page_duplicate`, `page_reverse`, `page_replace`, `page_insert_blank {at, width?, height?}`,
  `page_insert_file {path, at, pages?}`, `page_extract {pages, out?, open?, separate?, out_dir?, delete?}`,
  `page_set_box {box: crop|trim|bleed|art|media, margins [l,b,r,t] | rect, pages?}` (omit both to reset)
- `doc_combine {paths, pages?:["1-3",null], passwords?, groups?, field_conflicts: rename|merge, out?, open?}`
- `doc_split {doc, out_dir, every|before|bookmarks|max_mb}` -> `<name>-partK.pdf`
- `doc_create_multiple` (several docs from files), `doc_batch {paths,out_dir,steps:[convert,ocr,optimize]}`

## Reading
- `text_extract {pages?, rect?, format?:"html"}`, `text_find {query, limit, skip, start_page, stop_at_limit}` -> rects, `complete`/`next`,
  `text_lines`, `text_paragraphs {page}`, `text_word_count`, `text_fonts`, `text_styles`, `doc_export_text {path}`
- `text_replace {find, replace, all?, case_sensitive?, whole_words?, pages?}` (paragraph rewrap, `skipped_by` for what it can't edit)
- `page_render {page, dpi}` (PNG), `render_preview {page, max_side}`, `page_images`, `doc_export_images`, `doc_export_all_images`

## Editing content
- `page_add_text {page, text, at|rect, width, font: helvetica|times|courier, size, bold, italic, color, align}`
  (editable later with `content_update`; `content_list/copy/delete`, `object_list/move`)
- `text_edit {page, paragraph|line, text?, font, size, color, align, underline, line_spacing, dx, dy, width}`
- `page_add_image {page, path, at|rect, ...}`, `image_edit`, `image_save`, `image_hit`
- `doc_watermark {text|file, pages?, rotation, opacity, scale, behind, font_size, color, replace}`,
  `doc_background`, `doc_header_footer {header_left|center|right, footer_*, tokens <<1>> <<n>> <<Page 1 of n>>
  <<yyyy-mm-dd>> <<Bates Number#6#1#PREFIX#SUFFIX>>, shrink, replace, pages, margins}`, `doc_remove_marks {kind}`,
  `stamp_custom` / `comment_add {type:"stamp", stamp:"approved"}`
- `link_add/edit/delete/list/open`, `links_from_urls`, `links_remove`; `bookmark_add {title, page, parent?, position?}`,
  `bookmark_list/rename/move/delete/set_page/set_style/export/import/copy`, `bookmark_from_structure`,
  `bookmark_from_text_styles {levels}` (after `text_styles`), `bookmark_suggest {doc}` (v0.23.1: proposes a tree, apply with
  `bookmark_import`); `attachment_add {path}` / `attachment_edit` / `attachment_delete {name}`; `layer_set`

## Comments / review
`comment_add {page, type: note|highlight|underline|strikeout|squiggly|replace|rectangle|oval|line|arrow|ink|textbox|stamp|
polygon|cloud|polyline|callout|caret|attachment, find|quads|rect|from/to|points|at, contents, color, author, all}`,
`comment_list`, `comment_edit`, `comment_reply`, `comment_set_status`, `comment_mark`, `comment_lock`, `comment_delete`,
`comments_summarize`, `comments_hide`, `comment_image_preview`.

## Forms
- `form_fields` (name, type, value, options, page, rect, required, read-only); `form_fill {values}`; `form_reset`
- `form_add_field {page, type: text|date|checkbox|radio|combo|list|button|image|signature, rect, name?, options?, group?,
  export?, multiline?, editable?, caption?}`; `form_add_field_table`; `form_delete_field`; `form_set_props`;
  `form_set_image`; `form_tab_order`; `form_calculation_order`; `form_actions`/`form_set_actions`/`form_set_script`
  (JS: `js_enabled`, `js_run`, `js_document_scripts`); `form_merge_data`
- `form_detect_fields {pages?, add?:true}` for printed blanks (rects bottom-left!)
- `doc_export_data {path, what: all|comments|fields}` (.xfdf/.fdf/.xml/.csv/.txt), `doc_import_data {path}`
- `doc_flatten {comments?, fields?}`; `xfa_to_static`

## Redaction and privacy
- `redact_mark {doc, rect+page | find | words[] | pattern: phone|email|credit-card|ssn|date|iban | regex (+validate: luhn|mod97|iban) |
  whole_pages, pages?, page?, case_sensitive?, whole_words?, overlay?, code_set: foia|privacy-act + codes, fill?}` (exactly one
  selector per call)
- `redact_apply {pages?}` (removes text, images, vectors, comments, fields under marks; internal verification may fail the call;
  returns `save_as`, `still_holding`, `identification`), `redact_clear`
- `doc_audit_redactions` (faux redactions: `covered-text`, `hidden-under-white`; plus `unapplied-mark`; fails closed on unreadable content)
- `doc_hidden_info` / `doc_remove_hidden {categories?}`: metadata, attachments, comments, form-fields, hidden-text,
  hidden-layers, bookmarks, links-actions-scripts, private-data

## Signing
- `sign_id_create {name, password(>=8), path.p12, key: rsa2048|rsa3072|rsa4096|p256, years, organization, email, country}`
- `sign_document {doc, id(.p12), password, out, page+rect | field, certify?, reason, location, contact,
  graphic:{image|text|strokes}, appearance, labels}` (PAdES B-B SHA-256; saves to `out`)
- `sign_list` (status valid|unknown|invalid|unsigned, changes after signing), `sign_trust {paths|clear}`,
  `sign_keychain_ids`, `sign_windows_ids`
- `fill_sign_add {page, type: text|check|cross|dot|line|date|signature|initials, at, text|path, font_size, format}`
  (visual Fill & Sign marks, not cryptographic; `doc_save flatten_fill_sign:true` bakes them in)

## OCR / camera
`ocr_status`, `ocr_recognize {pages?, dpi?, language:"en", engine: ocrs|tesseract|auto, strategy: primary|confidence|rover,
skip_text_pages?, force_ocr?, deskew?, denoise?, binarize?, auto_rotate?, region?, output_mode: searchable|editable, out?}`,
`ocr_words {retain_review?}` + `ocr_review_apply {review, corrections}`, `ocr_dictionary`, `ocr_recognize_files`,
`page_enhance_camera`, `page_enhance_scan {pages, level}`.

## Accessibility
`accessibility_check {rules?, categories?, pages?, all?}` (all:true adds colour contrast), `accessibility_report {path}`
(HTML), `accessibility_fix {rule: primary-language|title|tab-order, value?}`, `accessibility_figures`,
`accessibility_set_alt {figure, alt|decorative}`, `accessibility_tags/tag_content/set_tag_property/move_tag/
mark_tag_artifact`, `accessibility_find_untagged`, `accessibility_autotag_preview/apply/form_fields`,
`accessibility_review_record/html/save/load`, `view_reading_colors`.

## Compare
`doc_compare {doc:<newer>, other:<older>, visual?, limit?}`, `doc_compare_mark`, `doc_compare_report {path}`.

## Standards, size, print
`pdfa_verify {level}`, `pdfa_convert {level}`, `print_readiness`, `doc_optimize {path, preset, color, gray, discard...}`,
`doc_reduce {path}`, `doc_audit_space`, `doc_print`, `printers`, `printer_options`.

## Security
`doc_protect {open_password?, permissions_password?, printing, changes, copy, accessibility, compatibility}` (applied at next
save), `doc_unprotect`, `doc_revisions`, `doc_open_revision`.

## Measure / other
`measure_distance/perimeter/area/scale/info/list/export`, `action_list`/`action_run` (Action Wizard), `command_list`/
`command_run`/`command_batch`.

## Print production and other tools (schemas only; not exercised unless stated)
`doc_printer_marks {trim, bleed, registration, color_bars, page_info, make_room}` (marks in the file; `doc_remove_marks kind:printer_marks`),
`doc_fix_hairlines`, `doc_convert_colours {to: gray|rgb|cmyk}` (no ICC/press profile), `doc_backdrops`, `doc_bates_multi` (one Bates
sequence over several files, `dry_run`), `doc_print {..., marks?, marks_weight?}` (marks: v0.23.1), `print_color_profiles`.
Fonts: `text_font_files` (openly licensed faces), `text_font_import` -> `font_resource` for `text_edit`; `text_edit_layout` (measure a draft),
`text_prepare` (make Form XObject text editable), `text_script` (super/subscript). Forms: `page_templates`, `page_template_spawn`,
`page_template_set_hidden`, `form_focus`, `js_*`. Misc: `doc_rename`, `standards_remove_id`, `page_transition_set`, `view_reading_colors`,
`model_add` (3D), `doc_batch {steps:[convert,ocr,optimize], dry_run}`, `doc_export_office` (.docx/.pptx/.html/.rtf/.md; `html_mode`).
