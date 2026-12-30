# CadCraft gotchas (observed on 0.22.1, headless)

- Plain `cadcraft-cli mcp` acts on the user's open window while the ArtCraft Launcher lets agents use
  CadCraft (app docs); `mcp --headless` never does.

- `new_drawing` without `{metric:true}` makes an imperial drawing (inches, dimstyle `Standard`, text
  0.18). `{metric:true}` makes a metric one with dimstyle `ISO-25` (text 2.5, 2 decimals). `open` of
  a DXF/DWG keeps the file's units.
- `dimlinear` etc. on a 6000-unit drawing with either stock style produce text/arrows 0.18 or 2.5
  units tall: not visible. Define a scaled dimstyle (`dimstyle {name, scale, textHeight,
  arrowSize, extOffset, extExtend, textGap, decimals, current:true}`) before dimensioning, or
  restyle later with `dimstyle.update {handles}` / `dimstyle.overrides`.
- A `dimstyle` result lists style names only; read all fields with `dimstyle.list {name}`.
- `execute offset {handle, distance, side:[x,y]}`: handle must be a hex string. The `{last}`
  placeholder is a CLI-only feature (`cadcraft-cli run --cmd`). Through MCP take `handle` from the previous result.
- `layer.new`, `layer.current`, `zoom`, `units` return `null` on success; that is not an error.
- `command_line` returns the prompt state, not the created handle. Use `execute` when you need the
  handle. Its failures are not `isError`: they are in the result's `error` field.
- `save` silently overwrites an existing file the session did not open. A file changed on disk since
  `open` is refused (`changed on disk ... Nothing was saved`): `saveas` another name or reopen;
  `qsave {overwrite:true}` only with the user's permission. A `.bak` is written beside the file.
- `text` via `execute` without `height` came out 2.5 even with a fixed-height (125) text style: pass it.
- A new drawing has empty `Layout1` and `Layout2`; `publish` without `layouts` writes them and Model too.
- `layout.new {name}` returns `{name, viewport}`, but that default viewport keeps its size when
  `pagesetup` changes the paper (A4-sized on A3): use `viewport:false` and `mview {p1,p2}`.
  `viewport.set` without a handle or a selected viewport is an error (`no viewport given`). Switch with `layout.set {name:"A3"}` / `{name:"Model"}`. `render`,
  `find_text` and `query_entities` act on the active space: in a layout they do not see the model's
  objects (a layout `render` shows the sheet with its viewport).
- `pagesetup {layout, paper:"A3", landscape:true}`: papers are `"A4"|"A3"|"Letter"|"ANSI B"|...` or the
  device's names; sizes in mm; default margins 6.35 mm.
- `plot`/`exportpdf` return `{bytes, pages, path}`; without `path` they return base64 `data`.
- `block {name, base, handles}` needs real handles (or a selection): `no objects selected` otherwise.
- `hatch` uses internal points: the region must be closed (small gaps up to HPGAPTOL close), the
  hatch lands on the current layer and takes its colour.
- `open` on a non-DXF text file fails with `bad group code`; DWG is read natively. `warnings` in the
  open result lists what could not be read.
- `render` returns an image (and saves it when `path` is given); background is dark, ByLayer colour
  "white" shows white. A plot to PDF is black on white.
- `save {path:x.dwg}` writes DWG 2018 by default; use `saveas {path, version}` for older.
- Undo history: `undo {count:n}`; `u` is one step.
- With `cadcraft-cli mcp --automation-write-root DIR` / `--automation-read-root DIR` a path outside
  them fails with `automation path rejected: outside the write root ...`. That is the user's
  permission setting: write inside the root and ask, do not route around it. Without the flags nothing is
  confined.
- `paperUnits` of `pagesetup` (mm or inches) sets the layout's paper-space unit (since 0.21.0).
- `cadcraft-cli convert` and `run --save/--export` refuse an output that is an input file unless
  `--in-place` (observed for `convert`).
- Do not run `cadcraft-cli perf` (synthetic benchmark, heavy) or start the GUI app unless approving.
