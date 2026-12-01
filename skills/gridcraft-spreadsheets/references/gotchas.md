# GridCraft gotchas (re-checked against 0.20.0; items marked "not re-run" carry over from 0.12.1)

- `list_commands` without `search` returns ~124 KB (391 commands): always filter.
- `screenshot` errors in headless mode ("no UI in headless mode"). Verify via
  `file.exportPdf {path, fitToPage:true}` + `pdftoppm -png -r 80 -f 1 -l 1 x.pdf out` + Read the PNG.
  Charts, conditional formats, fills and column widths all render in that PDF (not re-run).
  `file.printPreview` shows how many pages/scale the print would take (a wide sheet = several pages;
  re-run: a 17-column sheet was split into column pages A:J, K:Q, ... on portrait Letter).
- `insert.pivotTable` creates a new sheet BEFORE the current one and activates it. After it, calls
  without sheet prefix target the pivot sheet (0.20.0: `evaluate_formula "=SUM(E2:E4)"` returned 0 while
  `=SUM(Sheet1!E2:E4)` returned the total; 0.12.1 returned null).
  Use `Sheet1!A2:A4` prefixes or `sheet.activate {sheet:"Sheet1"}`.
- `read_range {formatted:true}` returns every value as a display string ("120"), even numbers; do
  numeric checks on the unformatted read.
- `data.validation`, `view.*` and a few commands return `null`/small objects on success: verify with
  `inspect_workbook` (validations, conditionalFormats, freeze counts per sheet).
- Strings in `write_range` parse like typed input by en-US rules (`"05.04.2026"` -> a date, `"2.500"` ->
  2.5, `"007"` -> 7; the reply's `converted` lists each). For other locales or text IDs: `range.setValues {parse:false}` or format the column Text first.
- Formulas: English names, comma separators. Cross-sheet refs `Sheet2!B3`; quote names with spaces
  `'My Sheet'!B3`.
- `sort_range` without `range` sorts the current region around the selection; header detection is
  automatic unless `header` is given. Always pass the whole block and `header:true`.
- `data.removeDuplicates`, `home.deleteRows/Columns`, `edit.clearAll` are destructive: undo exists but
  the user's file must not be the one being modified in place.
- csv/tsv saves only the active sheet; formulas are saved as values; charts and formats are lost.
  Opening a CSV turns `007` into 7: use `file.open {path, csvAsText:true}`.
- The headless session is shared and starts with an empty `Book1`: opening a file replaces that blank,
  `new_workbook` and later opens add workbooks and make the new one active (`list_windows`, `doc`).
  Close yours (`file.close {force:true}`) at the end so the next task starts clean.
- `.xls` imports values, formulas and number formats; `.xlsb`/`.ods` only worksheet data and cached results.
  Check the warnings and save as xlsx: saving `.xls`/`.ods` is refused with an explicit message.
- Workbook scripts from a file are not trusted until `automate.trustScripts`; don't do it unasked.
- `gridcraft --help` starts the app machinery (logs a line, then exits); prefer `gridcraft-cli --help` for CLI usage
  (the latter re-run in 0.20.0; the former not; subcommand `--help`, e.g. `gridcraft-cli mcp --help`, is an `unknown option` error).
