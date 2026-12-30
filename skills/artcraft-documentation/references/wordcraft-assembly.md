# WordCraft assembly: build, swap, check

Verified headless with `wordcraft-cli` 0.22.0 and poppler's `pdftoppm` on the document these scripts build. The desktop app was not opened. For general editing (styles, lists, headers and footers), use the `wordcraft-documents` skill. This file covers the steps that need exact paragraph numbers: tables, captioned figures, a contents list, page breaks and figure swaps.

## Order of work

1. **Text and paragraph rules.** Insert the text, then apply headings, keep-with-next and page breaks while the paragraph numbers still match the plan.
2. **Tables and figures, bottom-up, from one list.** Put every table and figure slot in one list, sorted by target paragraph, lowest first. For a table: `edit.goto` the paragraph the table goes before, `insert.table`, then fill the cells with `edit.goto` in row order. For a figure: one empty slot paragraph, `insert.picture` (width in points, alt text), then `references.caption`.
3. **Contents last.** `edit.goto` the top slot, `references.toc`, then `references.updateFields`.
4. **Check.** Validate, convert the check PDF into `work/`, render, and read every page.

Each insertion shifts the paragraphs below it. Working bottom-up keeps the numbers of the earlier targets valid. The contents list adds lines below the top slot, so it goes last.

## Build script

Save as `build.json`. Each paragraph number is the number the document has when that command runs.

```json
{"commands":[
 {"command":"layout.size","params":{"name":"A4"}},
 {"command":"text.insert","params":{"text":"Equipment overview\n\nScope\nThe system has two services.\n\nInterfaces\n\nNext steps are in the runbook.","paragraphs":true}},
 {"command":"edit.goto","params":{"paragraph":3}},
 {"command":"para.heading1","params":{}},
 {"command":"edit.goto","params":{"paragraph":6}},
 {"command":"para.heading1","params":{}},
 {"command":"edit.goto","params":{"paragraph":6}},
 {"command":"para.pageBreakBefore","params":{"value":true}},
 {"command":"edit.goto","params":{"paragraph":5}},
 {"command":"para.keepNext","params":{"value":true}},
 {"command":"edit.goto","params":{"paragraph":7}},
 {"command":"insert.table","params":{"rows":2,"cols":2}},
 {"command":"edit.goto","params":{"paragraph":7}},
 {"command":"text.insert","params":{"text":"Name"}},
 {"command":"edit.goto","params":{"paragraph":8}},
 {"command":"text.insert","params":{"text":"Role"}},
 {"command":"edit.goto","params":{"paragraph":9}},
 {"command":"text.insert","params":{"text":"API"}},
 {"command":"edit.goto","params":{"paragraph":10}},
 {"command":"text.insert","params":{"text":"Serves client requests"}},
 {"command":"edit.goto","params":{"paragraph":5}},
 {"command":"insert.picture","params":{"path":"fig-stub.png","width":200,"alt":"Architecture overview"}},
 {"command":"references.caption","params":{"label":"Figure","text":"Architecture overview","position":"below"}},
 {"command":"edit.goto","params":{"paragraph":2}},
 {"command":"references.toc","params":{"levels":2,"title":"Contents"}},
 {"command":"references.updateFields","params":{"all":true}}
],"save":["doc.docx"]}
```

Verified result: 16 paragraphs on 2 pages. The contents entries are "Scope" (page 1) and "Interfaces" (page 2). The figure is 200 pt wide and 120 pt high, with the caption "Figure 1: Architecture overview" below it. Paragraph 8, the figure slot, carries keep-with-next. Paragraph 10, "Interfaces", carries page-break-before and starts page 2. The table has two rows and two columns.

## Swap a figure

Save as `swap.json`. Confirm with the listing script below that paragraph 8 is the picture before you run it.

```json
{"commands":[
 {"command":"edit.goto","params":{"paragraph":8}},
 {"command":"picture.change","params":{"path":"fig-square.png"}},
 {"command":"picture.altText","params":{"text":"Swapped figure"}}
],"save":["doc-swapped.docx"]}
```

`picture.change` replaces the image. In the verified run the 200 pt width stayed, and the 300 × 300 image gave a 200 × 200 pt picture (2540000 × 2540000 EMU) in place of the 200 × 120 pt stub. A 600 × 100 replacement kept the 200 pt width too (200 × 33 pt). `picture.change` also kept the old alt text, so `picture.altText` is needed only when the new figure needs a new description; it gave "Swapped figure" in the verified run.

## Paragraph listing

Run it before any `edit.goto` on an edited file. Each line shows the number `edit.goto` uses, the style, the keep flags, the first 40 characters and, for pictures, the size in points.

```python
import sys, zipfile
import xml.etree.ElementTree as ET

W = '{http://schemas.openxmlformats.org/wordprocessingml/2006/main}'
WP = '{http://schemas.openxmlformats.org/drawingml/2006/wordprocessingDrawing}'
root = ET.fromstring(zipfile.ZipFile(sys.argv[1]).read('word/document.xml'))
for n, p in enumerate(root.iter(W + 'p'), 1):
    ppr = p.find(W + 'pPr')
    style, flags = '', []
    if ppr is not None:
        st = ppr.find(W + 'pStyle')
        style = st.get(W + 'val') if st is not None else ''
        flags = [c.tag[len(W):] for c in ppr if c.tag[len(W):] in ('keepNext', 'pageBreakBefore')]
    text = ''.join(t.text or '' for t in p.iter(W + 't'))[:40]
    ext = p.find('.//' + WP + 'extent')
    size = f' picture {int(ext.get("cx")) // 12700}x{int(ext.get("cy")) // 12700} pt' if ext is not None else ''
    print(n, style, flags, repr(text) + size)
```

## Run and check

Keep `build.json`, `swap.json`, the listing script (saved as `paragraphs.py`), `fig-stub.png` and `fig-square.png` in one folder. The verified run used a 5:3 stub, inserted 200 pt wide, and a square 300 × 300 image.

```bash
wordcraft-cli run --script build.json                  # writes doc.docx
wordcraft-cli validate doc.docx; echo "validate=$?"    # 0 = pass
wordcraft-cli info doc.docx                            # pages and paragraphs
mkdir -p work
wordcraft-cli convert doc.docx work/doc-check.pdf
pdftoppm -r 80 -png work/doc-check.pdf work/page       # work/page-1.png, work/page-2.png
magick montage work/page-1.png work/page-2.png -tile 2x work/sheet.png  # quick overview only (ImageMagick, optional)
python3 paragraphs.py doc.docx
wordcraft-cli run --file doc.docx --script swap.json   # writes doc-swapped.docx
wordcraft-cli validate doc-swapped.docx; echo "validate=$?"
python3 paragraphs.py doc-swapped.docx
```

Read every page image before you report. One page can also be rendered with `wordcraft-cli render doc.docx first.png --page 1 --scale 1` (verified: exit 0, 596 × 842 px).

## Gotchas

- `edit.goto` is 1-based and counts paragraphs in document order, including table-cell paragraphs. Every insertion above a target shifts its number.
- `insert.table` puts the table before the targeted paragraph, as the build shows.
- `text.insert` with `"paragraphs": true` splits the text on newlines. Each break counts as Enter, so AutoCorrect can change the text (a lowercase `x` became `X`); put `{"command":"tools.autocorrect","params":{"enabled":false}}` first when the wording must stay as typed.
- `para.keepNext` and `para.pageBreakBefore` toggle when `value` is left out; pass it.
- `insert.picture` is inline in the caret's paragraph. Give each figure an empty slot paragraph of its own.
- `para.heading1`, `para.keepNext` and `para.pageBreakBefore` apply only to the targeted paragraph.
- `references.caption` with `"position": "below"` puts the caption under the picture.
- `references.toc` inserts the field `TOC \o "1-2" \h \z \u`. Run `references.updateFields` after it, as the build does.
- `layout.size` with `{"name": "A4"}` writes `w:pgSz` 11906 × 16838 twips.
- Run the commands from the folder that holds the scripts and images, as in the verified run. `run --file doc.docx --script swap.json` works on an existing document.
- `validate` exits 0 on PASS and 1 on FAIL or an unreadable file (verified; INCOMPLETE is also 1 per the help, not run). A usage error exits 2 (verified).
- In the command catalogue but not run here: `edit.find`, `edit.replace`, `edit.replaceAll`, `para.spacing`, `file.exportPdf`.
