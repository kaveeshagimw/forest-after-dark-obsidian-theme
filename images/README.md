# Images

| File | Purpose |
| --- | --- |
| `screenshot.png` | **512x288.** The community directory listing image. Regenerate it with `scripts/screenshot.ps1`. |
| `gallery-reading.png` | Dark: a typed note's label, title, properties, prose, headings, table. Source of `screenshot.png` (cropped to the note column). |
| `gallery-lists.png` | Dark: checklist, leaf bullets, numbered list, minor headings, callouts. |
| `gallery-callouts.png` | Dark: woodland callouts, code block, footnote. |
| `gallery-graph.png` | Dark: graph view on the contour map, with fireflies. |
| `gallery-light-reading.png` | Light: a typed note's label, title, properties, prose, headings, table. |
| `gallery-light-lists.png` | Light: table, checklist, leaf bullets, numbered list, minor headings. |
| `gallery-light-callouts.png` | Light: woodland callouts, code block, footnote. |
| `gallery-light-graph.png` | Light: graph view on the contour map, with fireflies. |

Raw captures (`Screenshot *.png`) are git-ignored; only renamed copies are
committed.

## Taking them

1. Copy `docs/showcase.md` into a vault and open it in Obsidian with this theme.
2. Switch to Reading view with `Ctrl+E`.
3. Capture the window with `Win+Shift+S` and save the capture in this folder.
4. Rebuild the listing image:

   ```powershell
   .\scripts\screenshot.ps1 -Source images/gallery-reading.png -Top 50
   ```

   The committed `screenshot.png` was instead cropped by hand to the note
   column, so the text stays legible at 512x288.
