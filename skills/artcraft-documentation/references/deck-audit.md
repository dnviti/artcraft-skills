# Deck audit: repeated slides, shapes and text in a .pptx

Use this when a deck was merged from several sources and repeats content. The order is: scan (read-only), decide, edit a copy, then verify the copy against the original.

Verified headless with `deckcraft-cli` 0.20.0 and the Python 3 standard library, on a DeckCraft sample deck and on a copy in which the first shape of slide 1 was copied onto slide 1 and slide 2. The scan writes nothing.

## 1. Scan

Save as `deck-audit.py`:

```python
import hashlib, re, sys, zipfile
from collections import Counter
import xml.etree.ElementTree as ET

A = '{http://schemas.openxmlformats.org/drawingml/2006/main}'
P = '{http://schemas.openxmlformats.org/presentationml/2006/main}'
SHAPES = {P + 'sp', P + 'pic', P + 'graphicFrame', P + 'cxnSp', P + 'grpSp'}


def number(name):
    return int(re.search(r'(\d+)\.xml$', name).group(1))


def paragraphs(root):
    texts = (''.join(t.text or '' for t in p.iter(A + 't')).strip() for p in root.iter(A + 'p'))
    return {t for t in texts if t}


zf = zipfile.ZipFile(sys.argv[1])
print('testzip:', zf.testzip())
names = zf.namelist()
slides = sorted((n for n in names if re.fullmatch(r'ppt/slides/slide\d+\.xml', n)), key=number)
print('slides:', len(slides))

media = {}
for n in names:
    if n.startswith('ppt/media/'):
        media.setdefault(hashlib.sha256(zf.read(n)).hexdigest(), []).append(n)
print('identical media:', [v for v in media.values() if len(v) > 1] or 'none')

on_slides = Counter()
for s in slides:
    root = ET.fromstring(zf.read(s))
    shapes = Counter()
    for tree in root.iter(P + 'spTree'):
        for el in tree:
            if el.tag in SHAPES:
                for c in el.iter(P + 'cNvPr'):
                    c.attrib.pop('id', None)
                    c.attrib.pop('name', None)
                el.tail = None
                shapes[ET.tostring(el)] += 1
    print(f'{s}: shapes={sum(shapes.values())} repeated={sum(1 for c in shapes.values() if c > 1)}')
    on_slides.update(paragraphs(root))

for text, count in on_slides.most_common():
    if count > 1:
        print(f'on {count} slides: {text[:70]!r}')
```

Run it:

```bash
python3 deck-audit.py deck.pptx
```

What the output means:

- `testzip: None` means Python's `ZipFile.testzip()` found no damaged member. Otherwise it names the first one.
- One line per slide gives its shape count and how many shapes repeat. Shapes match when their XML is identical after the `id` and `name` attributes are dropped. A copy that was moved or resized is therefore not counted as a repeat (from the code; not tested).
- `on N slides:` lists each paragraph text that appears on more than one slide.
- `identical media:` lists media files stored more than once, with the same bytes.

On the verified sample deck every slide printed `repeated=0`, and no `on N slides:` line appeared.

Not scanned: speaker notes, chart parts, slide layouts and slide masters.

## 2. Decide

| Finding | Usual action |
|---|---|
| Repeated shape on one slide | Delete the extra copy. |
| Same paragraph on several slides | Keep it where the argument needs it; reword or delete the others. |
| Identical media | Report it. Removing a copy means re-pointing its references, so do not delete the file by hand. |

Before you delete a slide, check the slide list with `deckcraft-cli info deck.pptx` (the `slides` and `sections` keys).

## 3. Edit a copy and verify

1. Copy the file you will edit and leave the original alone. Keep its extension: `cp deck.pptx work.pptx`, or `cp deck.deckcraft work.deckcraft` for a project.
2. Delete from the copy and save to a new file, with the app's commands, not in the XML. Slide indices start at 0. Verified on a DeckCraft sample saved as `.pptx`: 8 slides become 7, and the original stays at 8. A `.deckcraft` project takes the same command with `--in work.deckcraft` (verified earlier on a sample project):

   ```bash
   deckcraft-cli run --in work.pptx --cmd 'slide.delete={"index": 4}' --save deck-clean.pptx
   ```

3. Compare the slide counts and renders:

   ```bash
   deckcraft-cli info deck.pptx | jq '.slides|length'
   deckcraft-cli info deck-clean.pptx | jq '.slides|length'
   deckcraft-cli render deck.pptx --all before
   deckcraft-cli render deck-clean.pptx --all after
   ```

   `--all` writes one PNG per slide (`slide-01.png`, and so on) into the folder you name. Read the images of the slides you changed.

4. Scan the copy again with `python3 deck-audit.py deck-clean.pptx`. The removed findings must be gone, nothing new may appear, and `testzip: None` must still hold.
