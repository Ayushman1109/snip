# ✂️ snip

**why redraw figure when figure already there**

A one-file Claude skill. When you give Claude your own material (textbook
PDFs, lecture slides, notes, scans, photos of a whiteboard), Claude shows the
**original** figures, diagrams, tables and charts, cropped from your file
with the page number. It stops redrawing them.

Redraws usually keep the meaning but change the labels, layout, notation and
colours. That matters when you're studying: the exam shows the textbook's
version, so that's the one you need to recognise.

| Without snip | With snip |
|---|---|
| Claude re-creates "Figure 3.2" as its own SVG or Mermaid diagram | Claude crops Figure 3.2 from p. 47 and labels it with the page |
| Labels renamed, arrows moved, colours changed | Exactly what's in your book |
| You can't tell what came from the source | Anything Claude draws itself is marked "Drawn by Claude" |

## Install

### claude.ai (web / desktop app)

1. Download [`snip.zip`](https://github.com/Ayushman1109/snip/releases/latest/download/snip.zip)
2. In Claude, open **Settings → Capabilities → Skills** and upload the zip

### Claude Code: skills installer

```bash
npx skills add Ayushman1109/snip -g
```

This works for Cursor, Codex, Gemini CLI and other agents too. Pick them when the installer asks.

### Claude Code: plugin

```bash
claude plugin marketplace add Ayushman1109/snip
claude plugin install snip@ayushman1109
```

Or inside a session: `/plugin marketplace add Ayushman1109/snip`, then `/plugin install snip@ayushman1109`.

### Manual

Copy `skills/snip/` into `~/.claude/skills/`.

## Use

Nothing to run. Share your notes or PDF and ask as usual:

> explain figure 4.3 from my biology notes
> make flashcards from chapter 2 of this pdf
> summarise this lecture deck for my exam

Claude finds the figure in your file, crops it at print quality, and shows it with
its figure number and page. Its explanation goes beside the crop.

It needs no setup. Claude crops with tools that are usually already there
(poppler's `pdftoppm`, Pillow, `sips` on macOS, `unzip` for Office files) and
falls back through them in order.

## Light on usage

- Only a short description stays loaded. The instructions load only when you've shared files and a figure is coming.
- Claude finds figures from the PDF's text first and never previews pages to search.
- It checks each crop at 72 dpi, a few hundred tokens or less, and adjusts at most once.
- It crops only the figures your question needs, and refers to the rest by figure number and page.

That's usually about the same as a redraw or less, since a drawn SVG or diagram is a lot of output.

## Make it always on

The skill triggers whenever you've shared material and a visual is coming. To
make it the rule everywhere, add this line to your claude.ai preferences or to
`CLAUDE.md`:

```
Use the snip skill: show figures from my files as crops of the original, never redrawn.
```

## What it won't do

- It doesn't redraw unless you ask, or the source is unreadable even at full
  resolution. In that case you get the crop *and* a redraw labelled as Claude's.
- It doesn't paint over your figure. Explanations go beside it.

## Repo layout

```
.claude-plugin/
  marketplace.json   lets `claude plugin marketplace add` find it
  plugin.json        plugin name, version, author
  icon.png
skills/snip/
  SKILL.md           the skill itself, the only file Claude reads
LICENSE
README.md
```

## License

[MIT](LICENSE)
