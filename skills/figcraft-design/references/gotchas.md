# FigCraft gotchas

Observed on `figcraft` v0.19.0 and v0.21.0 (headless) or documented in FigCraft's `docs/mcp.md` at those tags.

## Coordinates and layout
- `x`/`y` are relative to the **parent frame**; groups have no coordinate space (a layer in a group
  is placed in the group's frame). Use `absoluteBounds` for page positions.
- Inside an auto-layout frame, `x`/`y` are ignored: the flow positions children. To pin a badge or
  fixed header: `absolute: true` + `constraints`.
- `fill` on a child makes a hugging parent `fixed` on that axis; setting a parent to `hug` turns
  its filling children `fixed`. Decide sizing top-down.
- A layer moved out of auto layout keeps its size as `fixed`.
- Padding never lets a frame be smaller than the padding.
- Strokes inside an auto-layout frame take space (`strokesIncluded` defaults to true).
- Text created without `width` hugs a single line and can overflow; set `width` or
  `sizingH:"fill"` for paragraphs.
- `node.reparent`/`node.reorder` index counts **bottom first** (= first in auto-layout flow).

## Components
- A component set placed **inside** an auto-layout screen becomes a flow child and can overflow and
  get clipped (observed: a 385 px set inside a 345 px content area). Build mains on a separate
  page/area; place instances in screens.
- `component.create` on a `fill` child turned it `fixed` in the observed run: re-check sizing.
- `component.addVariant` without a property names variants `Property 1=Default`, `Property 1=Variant2`;
  `addVariant {property, value}` fails with "unknown variant property" until the property exists
  (`component.addProperty {type:"variant", name, default}`).
- Restyling a variant's fill only leaves the label colour unchanged (white text on a white outline
  button = invisible). Change every affected layer and re-screenshot.
- Instances refuse moving/resizing/adding layers inside them (outside slots). Edit the main, use a
  slot, or detach only if the user agrees.
- `edit.duplicate` of a main component creates an **instance**, not a new component.
- Swapping variants keeps overrides only where names and values match; name layers consistently.

## Styles and variables
- Any explicit edit to a bound field (fill, size, font size…) **detaches** the variable; editing a
  styled property unlinks the style. Re-bind or edit the token instead.
- In one call a style link wins over raw values it sets; apply deviations in a later call.
- `variable.export` formats (0.21.0 `list_commands`): `json`, `css`, `tailwind`; older builds rejected `tailwind`.
- Variable ids look like `"VariableID:1"`, collections `"VariableCollectionId:1"`; names also work
  in most params.
- `variable.setMode {mode:null}` returns a frame to Auto (inherits from parent/default mode).

## Batch and history
- A `batch` is all-or-nothing: one bad step rolls back everything; the error names the step.
- `{"$step": n}` is zero-based and may only point to earlier steps.
- Each `run_command` mutation is its own undo step; `undo` after a batch removes the whole batch.

## Text and fonts
- Default family is Inter; missing families render in a fallback silently. Check
  `text.fonts {family}` and `text.missingFonts`; after installing fonts `text.rescanFonts`.
- `lineHeight` takes `"auto"`, px or `"150%"`; `letterSpacing` px or `"2%"`.
- `text.fit` needs a fixed-width text box.

## Inspect, screenshot, export
- `inspect_document` truncates large trees (`truncated` key): drill down with `get_node`.
- `screenshot` without `ids` renders the whole page; default max side 1600 px, so small details
  blur on big pages. Target ids and raise `scale`.
- `screenshot {window:true}` only works attached to a visible app window.
- `inspect.code` languages on v0.19.0: css, html, react, leptos, vue, tailwind, swiftui, compose, arkui,
  flutter, uno, raw (older builds: css, html, react, leptos, swiftui, compose). `react` re-checked on 0.21.0.
- File paths for `export`, `save_file`, `image.place`, `variable.export {path}` are confined to the read/write
  roots the session has; once roots are set a relative path is refused (resolved from the server's working
  folder), so pass absolute paths inside them. A refusal is the user's boundary, not something to route
  around. Exports without `path` return data inline.
- A batch step that fails names its error and (default) rolls back the whole batch; `onError:"continue"`
  keeps the rest. `file.exportLayers` is unavailable ("no export settings") until a layer has export settings
  or assets.

## Files on disk (0.21.0)
- A save is refused when another app or `figcraft-cli` changed the file since it was opened or last saved
  (verified: `isError`, "the file changed on disk since it was opened or saved here"). Passing the same
  `path` in the call was also refused, although FigCraft's 0.21.0 notes say an explicit path skips the check.
  Revert to saved (reopen) to load the outside changes, or save a new copy. `file.save {overwrite:true}`
  replaces the outside changes (verified: the save then succeeded). Get the user's agreement first.
- Desktop windows reload files modified through `figcraft-cli` MCP (0.21.0 notes; documented, not run here).
- Mermaid: `mermaid_to_board` only builds flowcharts (`TD`/`TB`/`BT`/`LR`/`RL`) onto a board (`file.newBoard`),
  as one undo step, and returns a node-label→id map (verified). Other diagram kinds are refused by the schema
  (documented, not run).
- `export --layout flutter` writes one PNG per frame plus `2.0x/` and `3.0x/` folders (verified: 4 frames → 12 files).

## Session hygiene
- The headless server starts with one untitled document; it isn't saved unless you call
  `save_file`/`file.save`. Don't save or overwrite user files unless asked.
- Don't use third-party logos, product icons or copyrighted imagery in designs; use neutral
  placeholders or user-provided assets.
