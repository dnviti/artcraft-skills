---
name: artcraft-documentation
description: "Multi-deliverable documentation for a system, infrastructure or codebase, built with ArtCraft apps: as-built document, runbook, risks and recommendations, open questions, architecture documentation from repositories, and customer guides with diagrams. Use when asked to document, restructure or hand over a system in several files, or to combine diagrams with Word, slide or PDF deliverables into one documentation set. Covers the deliverable split, form and date rules, the research, spec, build and verify pipeline, diagrams in VectorCraft or FigCraft, WordCraft assembly and render checks, native files, an optional audit of repeated content in a deck, and the mandatory show-and-approve phase. Single-app work belongs to the app skills (wordcraft-documents, vectorcraft-illustration, figcraft-design, deckcraft-presentations, designcraft-layout, pdfcraft-documents, gridcraft-spreadsheets). Not for API reference generated from code, or a single letter or memo."
license: MIT
metadata:
  author: dnviti
  version: "1.2.1" # x-release-please-version
---

# Documentation sets with ArtCraft

A documentation set is several deliverables about one system, drawn from the same verified facts. This skill sets the rules for the set (what goes where, how it reads, how dates work) and the pipeline that builds it. Each file type is made by its app skill, so load both.

Written against WordCraft 0.22.0 (`wordcraft-cli 0.22.0`), VectorCraft 0.27.0 (`vectorcraft-cli 0.27.0`) and DeckCraft 0.21.0 (`deckcraft-cli 0.21.0`). The CLI commands in sections 5, 7, 9 and 10 were run headless in throwaway folders (the section 10 scan on an unmodified DeckCraft sample deck). Not run: the desktop launch in section 11, the app MCP tools, and parallel VectorCraft workers.

## 1. Routing

| Need | Use |
|---|---|
| Set-level rules: split, form, dates, pipeline, diagrams | this skill |
| Word file (as-built, runbook, risks, guide) | `wordcraft-documents`; assembly steps in [references/wordcraft-assembly.md](references/wordcraft-assembly.md) |
| Flow, architecture or infographic diagram | `vectorcraft-illustration` |
| UI screen, mockup or interface figure | `figcraft-design` |
| Summary deck of the set | `deckcraft-presentations`; audit of repeated content in an existing deck: [references/deck-audit.md](references/deck-audit.md) |
| Magazine-style layout, facing pages, print-ready PDF | `designcraft-layout` |
| Existing PDF to edit, merge or redact | `pdfcraft-documents` |
| Inventory, cost or tracking table | `gridcraft-spreadsheets` |

## 2. Deliverables

Keep them apart. Each has its own file and its own document-control table.

| Deliverable | Answers | Contains | Never contains |
|---|---|---|---|
| As-built | How is it built, and how does it work? | Architecture, diagrams, components, roles, versions, interfaces, data flows, schedules, configuration facts | Risks, gaps, recommendations, open questions, guesses |
| Runbook | How do I operate it? | One procedure per task: purpose, when, steps, checks, and the warnings that belong to that task | Gap analysis, recommendations, architecture narrative |
| Risks and recommendations | What is fragile or missing, and what should change? | A short summary, then a register: ID, priority, finding, impact, action | A full system description |
| Open questions | What do we still need to know, and from whom? | One line per question: ID, question, who can answer it | Answers, guesses, notes about the investigation |

- A gap belongs in the risks document, a fix procedure in the runbook, a description in the as-built. Move each fact to the document that answers its question; do not copy it.
- Refer to another document by name ("see the risks and recommendations document"). Never put a risk or question ID into the as-built or the runbook.
- No open-questions section inside any other deliverable.

## 3. Form rules

- Diagrams carry the document. Each diagram appears once, with a reading guide of 3 to 6 lines below it. The text supports the diagrams.
- Prefer tables to prose and long bullet lists. Keep a table to about six columns and fifteen rows; split it beyond that. A section introduction is two sentences at most.
- Facts only. No "probably", "to check" or guessed purpose. What you could not confirm goes into the open questions, not into the as-built text.
- Deliverables carry no evidence references (file and line, command output). Raw material stays in the working folder.
- Do not describe how the facts were gathered (tools, access, read-only status). Access steps appear only in a runbook procedure that needs them.
- Decommissioned systems disappear completely: no notes, and no configuration that still points to them.
- Leave out credentials, secrets and personal data. Mask identifiers when the reader does not need the full value.
- Each deliverable has one audience. Include what that audience needs and nothing else.
- Write in the audience's language, with its date and number formats. Define each acronym once.
- Page breaks only before a heading that would otherwise separate from its table or figure, or to start a major part. Do not break before every chapter.
- Length guide: about 25 pages for an as-built document, about one page per runbook procedure, and short risk and question documents. Adjust to the system; do not pad.
- Use one name per system and per component across all deliverables. Check that counts in the text and in captions agree before you build.

## 4. Customer guides

- Screenshots come from the customer's own UI. Crop or mask personal data and anything that identifies an account. Never capture the operator's own tabs, sessions or consoles.
- Use visible placeholders for values you cannot show (for example `[ORDER-NUMBER]`), and list them in the approval request.
- A guide describes what the customer does, not how the operator reached the system. Keep operator steps and credentials out.
- Diagrams and screenshots follow sections 7 and 9. Section 11 applies before anything is handed over.

## 5. Dates and versions

- Set one state date for the whole set, the delivery date, and use it in every header, cover and document-control row.
- Event dates (when a change was made) and real expiry dates keep their own values. A bulk date replacement must never touch them.
- Set file times to the delivery date so that the document date and the file metadata agree. Use the epoch form: `touch -d "@$(date -d 'YYYY-MM-DD 09:00' +%s)" file.docx` (GNU `date`). Some agent shells have a built-in `touch` that reads a plain `-d 'YYYY-MM-DD 09:00'` as UTC, while the epoch form gives the same time in both; check the result with `stat -c '%y' file.docx`.
- Document control keeps the revision history (version, date, status, change). Do not rewrite past rows.
- Files already sent keep their names and dates. A rebuilt set takes a new name only for a new version.

## 6. Architecture documentation from repositories

Run four stages in order: research, spec, build, verify. If your agent can run subagents, research slices can run in parallel; otherwise run them one after another.

1. **Research.** One slice per subsystem, for example ingestion, analysis, interfaces, platform and deployment. Read code and configuration; do not start services. Every slice writes the same output: a components table, an interfaces table, data stores, numbered flows (each flow becomes one sequence diagram), configuration and operating facts, and open points marked as inference.
2. **Spec.** One writer reads all slice outputs and writes one spec: the final text and table cells; a figure spec per diagram (canvas size, lanes, nodes, edges with the meaning of each line style, numbered messages, legend); one accent colour and a small palette; and a reconciliation table of contradictions between slices, each either resolved or moved to the open questions.
3. **Build.** Figures first, from the figure specs (section 7). Then the document: text and tables, then figure slots and captions, then the exported images inserted into their slots (section 9).
4. **Verify.** Render every page and read it. Check that each figure appears once, that names and numbers match the spec, that no page is nearly empty, and that every image is present. Then section 11.

Keep intermediate files in the working folder, never in the deliverables folder.

## 7. Diagrams and graphics

- Draw every diagram and infographic in ArtCraft: VectorCraft for diagrams and vector graphics, FigCraft for UI screens and interface figures. Load the app skill first.
- A script may write the SVG. When the `.vectorcraft` master and every export come from ArtCraft, the figure counts as ArtCraft work; say in the report that the SVG was script-generated. A graphic drawn only in code (a graph layout tool, a plotting library, a hand-written SVG) that is not imported and exported through ArtCraft is never presented as ArtCraft work.
- Import and export from the master:

  ```bash
  vectorcraft-cli convert fig.svg fig.vectorcraft
  vectorcraft-cli convert fig.vectorcraft fig.png --scale 2
  vectorcraft-cli convert fig.vectorcraft fig.pdf
  ```

- For Office use, export a PNG at 300 ppi for print (150 for screen-only documents):

  ```bash
  vectorcraft-cli run --in fig.vectorcraft --cmd document.exportForOffice --params '{"path":"fig-office.png","ppi":300,"transparent":true}'
  ```

- Read the `warnings` array of every export (`convert` to PNG, PDF or SVG, and `document.exportForOffice`). A font that is not installed is written in a fallback font, and the export warns about it; fix the font before you report. Saving an SVG as `.vectorcraft` did not warn, so an empty list at that step proves nothing about fonts.
- `--outline-text` writes SVG text as paths. It has no effect on PDF output: the file is byte-identical, and the result warns that `outlineText` was not used. Do not rely on it for PDF text.
- Fix one accent colour and a small palette before drawing, and reuse them in every figure.
- Run one VectorCraft worker at a time (parallel use was not tested).

## 8. Native files and folders

- Keep each native file beside its exports: `.vectorcraft` beside the `.svg`, `.png` and `.pdf`; `.docx` beside its PDF; `.deckcraft` beside its `.pptx` or PDF; the project file of any other app beside its renders.
- Cleanup removes temporary files only. Never delete a native file, source data or a user's original.
- Suggested layout: `deliverables/` (what you send), `diagrams/` (native diagram files and their exports), `work/` (research output, specs and scripts; never delivered).

## 9. WordCraft assembly and checks

The build script, the swap script, the paragraph listing and the gotchas are in [references/wordcraft-assembly.md](references/wordcraft-assembly.md). In short:

- Text and styles first. Then tables and figure slots together, bottom-up, from one list. Contents last. Each insertion shifts the paragraphs below it; read the numbers from the listing script, not from memory.
- Table: `edit.goto` the paragraph it goes before, `insert.table`, then fill the cells in row order.
- Figure: an empty slot paragraph with keep-with-next, `insert.picture` (width in points, alt text), then `references.caption` with `"position": "below"`.
- A heading that must start a page: `para.pageBreakBefore` with `{"value": true}` on that paragraph (without `value` it toggles).
- Contents: `references.toc`, then `references.updateFields`.
- Swap an image: `picture.change` replaces the file and keeps the width and the alt text; run `picture.altText` if the new figure needs a new description.
- Check: `wordcraft-cli validate doc.docx`, then `mkdir -p work`, `wordcraft-cli convert doc.docx work/doc-check.pdf`, `pdftoppm -r 80 -png work/doc-check.pdf work/page`, and read every page image. The check render stays in `work/` and is never delivered; the deliverable PDF waits for acceptance (section 11).
- Change a document by editing its build script and rebuilding. The script addresses paragraphs by number, so a hand edit can shift them.

## 10. Deck audit (optional)

Use it when a deck was merged from several sources and repeats slides, shapes or text. The scan is read-only: [references/deck-audit.md](references/deck-audit.md) lists the findings and how to act on each. Make changes on a copy. In a DeckCraft project, delete slides with the app's commands (for example `slide.delete`), not by editing the XML. Verify the copy with `deckcraft-cli info FILE` and `deckcraft-cli render FILE --all OUT_FOLDER`.

## 11. Show and approve (mandatory final phase)

The steps below are documented, not run: the verification of this skill opened no desktop window.

1. Save the native files and their exports in the project folder. Use absolute paths in every message.
2. Open the saved native file so the user can read it. For WordCraft: `setsid wordcraft /abs/path/document.docx >/dev/null 2>&1 &` (or `setsid xdg-open /abs/path/document.docx`). If the file is already open, do not start a second copy.
3. Stop and ask the user to accept it or describe the changes. Silence is not acceptance.
4. Do not export final PDFs or the finished set before explicit acceptance.
5. On changes: apply them, re-verify (validate, render, read every page), save, reopen, and ask again.
6. A subagent returns its file paths marked "user approval pending"; the orchestrator asks the user.
7. Only one agent drives a desktop app or the clipboard at a time.
