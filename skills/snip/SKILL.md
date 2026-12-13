---
name: snip
description: Use whenever the user has shared PDFs, slides, lecture notes, scans or photos and wants notes, a summary, a doc, flashcards or an explanation, especially "with diagrams". Their own figures, diagrams, charts and tables come first; crop them from the file instead of drawing new ones with SVG, Mermaid, a doc's diagram tool or a chart.
---

# snip

**If the visual is in the user's material, show the original. Don't redraw it.**

A redraw keeps the meaning but changes labels, layout, notation and colours. A
student has to recognise the textbook's figure in the exam, not a lookalike.
A crop can also be checked against the source.

## Rules

1. Before drawing a visual, check whether the user's files already show it. If
   they do, crop it. This covers diagrams, charts, graphs, tables, labelled
   figures, circuits, flowcharts, structures, maps, worked examples and slides,
   in any output: chat, docs, notes, flashcards, slides or pages.
2. Caption it with the source's figure number and page, e.g. *"Figure 3.2
   (your textbook, p. 47)"*. Explain beside the crop, in text. Don't draw over it;
   if you must annotate, show the untouched original next to your marked-up copy.
3. Type text and equations only with the source's exact notation. When the
   layout carries the meaning (matrices, derivations, merged-cell tables,
   handwriting), crop instead.
4. "Notes with diagrams" from the user's slides or PDFs means *their* diagrams.
   While reading the material, list which pages hold diagrams, and crop those.
5. Crop only the figures that answer the request. For long notes or a whole
   chapter, crop the key ones and refer to the rest by number and page. Keep
   the source's order and numbering.

Draw your own visual only when the files don't have one, when the user asks for a
redraw, or when the crop is unreadable at 600 dpi. Label it **"Drawn by Claude,
not from your material"**. If you can't crop at all, say so in one line and
point to the figure and page.

## How to crop

Work from text first. Images cost far more than text, and every image you view
stays in the conversation.

**1. Find the page and the caption's position from text only.** Never render
pages to search for a figure.
```bash
for p in $(seq 1 60); do pdftotext -f $p -l $p notes.pdf - | grep -qi "figure 3.2" && echo $p; done
for p in $(seq 1 60); do echo "$p $(pdftotext -f $p -l $p slides.pdf - | wc -w)"; done  # few words = diagram slide
pdftotext -f 47 -l 47 -bbox notes.pdf - | grep -i -A2 ">Fig"   # caption coords, in points
```

**2. Choose a box in PDF points (x, y, width, height).** The figure usually sits
just above its caption; tables often sit below theirs. Add a 10–15 pt margin. If the
caption position isn't enough, view that one page at 72 dpi, where 1 pixel = 1 point:
`pdftoppm -r 72 -f 47 -l 47 -png -singlefile notes.pdf /tmp/p47`

**3. Check the box cheaply:** render just the box at 72 dpi and look at it.
```bash
pdftoppm -r 72 -f 47 -l 47 -x 60 -y 120 -W 470 -H 300 -png -singlefile notes.pdf /tmp/check
```
If something is cut off or body text crept in, adjust once and check once more.
Don't loop.

**4. Render the final crop at 300 dpi:** multiply the box by 300/72 (≈4.17). Don't
view the final image, because the 72 dpi check already showed what it contains.
```bash
pdftoppm -r 300 -f 47 -l 47 -x 250 -y 500 -W 1958 -H 1250 -png -singlefile notes.pdf fig3_2
```

**No poppler?** Use Python with `pypdfium2`, `fitz` or `pdf2image`, and the same box in points:
```python
import pypdfium2 as pdfium
page = pdfium.PdfDocument("notes.pdf")[47 - 1]
box = (60, 120, 60 + 470, 120 + 300)                       # x0, y0, x1, y1 in points
page.render(scale=1).to_pil().crop(box).save("/tmp/check.png")             # 72 dpi check
s = 300 / 72
page.render(scale=s).to_pil().crop(tuple(int(v * s) for v in box)).save("fig3_2.png")
```

On a Mac with neither, `sips -s format png notes.pdf --out p.png` renders page 1
only. For other pages, ask the user for a screenshot of that page.

**Other sources:**
- **Photos inside a PDF:** `pdfimages -png -f 47 -l 47 notes.pdf /tmp/img` gives the original pixels.
- **Images** (screenshots, phone photos, scans): crop with Pillow,
  `magick in.jpg -crop 900x600+120+300 out.png`, or on a Mac
  `sips -c 600 900 --cropOffset 300 120 in.jpg --out out.png`. Check a copy
  at most 800 px wide, not the full image.
- **Word, PowerPoint, Excel:** `unzip -o deck.pptx 'ppt/media/*' -d /tmp/deck`
  (`word/media/*`, `xl/media/*`). For charts, SmartArt and tables, run
  `soffice --headless --convert-to pdf deck.pptx` and crop from the PDF.

**5. Put it in the output:** embed the image in the doc, slide, page or flashcard,
or send it as an image file in chat. Add the caption with the page, and your
explanation beside it.

**In a doc or artifact** (Claude Docs, Slides, a page): insert the crop as an
image, uploaded the way that tool adds pictures (for Claude Docs: upload the PNG
as an asset, record it as a blob, then `![alt](blob/<id>)`). Don't rebuild the
figure with the doc's diagram or chart tool. That tool is only for visuals the
source doesn't have, and those get the "Drawn by Claude" label.
