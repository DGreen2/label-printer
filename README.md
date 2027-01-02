# Label Printer

A tiny web page for printing simple labels around the house (bins, shelves, cables, the pantry...) on a Zebra printer.
Type on the label and the text grows or shrinks to fill it. Pick a label size, landscape or portrait, and press **Print**.

- **Label sizes:** 2" x 3" (default), 2" x 4" and 4" x 6". These are the stocks as loaded in the printer: 3" wide x 2" tall,
  4" wide x 2" tall and 4" wide x 6" tall.
- **Orientation:** landscape (default) or portrait, as you see it on screen. If that is not how the stock is loaded
  (for example portrait on the 2 x 3, or landscape on the 4 x 6), the label is turned 90 degrees when it prints, so the text
  runs along the long edge. Your size and orientation are remembered on that device.
- **Text:** type on the label; press Enter for a new line. The **Text size** toggle in the top bar has two modes:
  - **Auto-fit** (default): every line is the same size, centered and bold, as big as fits the label. The size it chose is shown under the label in points.
  - **Custom**: a one-row bar appears above the label. Tap a line, then set that line's **size in points** (A- / A+ or type the number), **bold** and **alignment** (left / center / right). Sizes are real points, so you can make other labels look the same. A red "Too big for the label" appears if the text overflows. Switching to Custom starts every line at the size Auto-fit had chosen.
  - **Selecting several lines** (both modes): **Ctrl+A** selects every line; **Shift+Down / Shift+Up** selects the current line and the ones below / above it, one more per press. Selected lines are highlighted. Then **Ctrl+C** copies all of them (as separate lines), **Ctrl+X** cuts them, and typing, **Delete** / **Backspace** or **Ctrl+V** replaces them. In Custom mode the bar's size, bold and alignment buttons change every selected line at once (**A- / A+** move each line from its own size; a typed size sets them all). A click, an arrow key or **Escape** drops the selection.
- **The preview matches the print:** the text is laid out the same way for the screen and for the printer.
- **Same font everywhere:** the label text uses a bundled font (Open Sans, `fonts/`), so the preview, the print and the size limits are the same on every
  device. The page waits for the font (about 47 KB, cached after the first visit) before laying out or printing; if it cannot load within 4 seconds it falls
  back to the system font.

## Printing (Zebra Browser Print)
Print draws the label as a picture at the printer's resolution, converts it to ZPL and sends it through **Zebra Browser Print**
(installed on the same computer / tablet) to the printer you choose. If a device does not have it yet, Settings > **Download** offers Zebra's own installers for Android (.apk) and Windows (.zip).

**Printer status chip (next to the title).** It shows the printer's name and whether it is ready, for example `ZD621 wifi • Ready`. Tap it (or hover it) for the details: IP address,
resolution and the length of the label stock the printer is set up for (for example 2.0" tall). It turns amber for *Out of paper*, *Head open* or *Paused*, and red when
the printer or Browser Print cannot be reached (with the reason shown when you tap it). It refreshes every 30 seconds and right before each
print, and Print refuses to send while the printer is out of paper, open or paused. If the printer's label length does not match the
size you picked (for example 2" stock but 4" x 6" selected), a yellow warning appears under the title.
(The printer measures label *length* only, with its gap sensor. It has no way to measure label width: the "print width" it reports
just follows the last job that was sent, so it is not shown.)

**Settings (gear icon, saved on that device):**
- *Printing:* **Zebra Browser Print**, **Browser print window** (the normal print dialog, as a fallback; choose a paper size that
  matches, margins None, scale 100%) or **Preview only** (shows what would print and sends nothing).
- *Printer:* any printer Browser Print knows about, listed with its name and IP address (or how it is connected), or "Browser Print default". This only chooses where this page sends labels; to change
  Browser Print's own default, use the Browser Print app on that device.
- *Printer resolution:* **Automatic** (read from the printer, the default), or force 203 / 300 dpi.
- *Margin around the text (inches):* how far the text stays from every edge of the label; default 0.08", adjustable in steps of 0.01 (0 to 0.5). It applies to Auto-fit, Custom, the preview and the print.
- *Left offset for label (mm; used on the 3-inch-wide stock):* narrow stock sits in the middle of the print head, so the picture may need to be
  moved right. Raise this if the print is too far left on the 3" label.

Calibrate the printer whenever you change label stock (hold Pause and Cancel together for about 2 seconds).

## Files
- `index.html` - the whole app (no build step, no dependencies)
- `fonts/` - the bundled label font (`OpenSans-latin-var.woff2`, Latin characters only; covers regular and bold) and its licence (`OFL.txt`, SIL Open Font License 1.1)
- `CNAME` - custom domain for GitHub Pages (`printer.djgreen.org`)

## Hosting
Publish the repo root with GitHub Pages (Settings > Pages > Deploy from a branch > `main` / `/ (root)`), set the custom
domain to `printer.djgreen.org`, tick **Enforce HTTPS**, and add a DNS `CNAME` record for `printer` pointing at
`YOUR-GITHUB-USER.github.io`. Zebra Browser Print can be called from an https page (the volunteer check-in tool does the same).

To try it locally: `python -m http.server 8780` in this folder, then open http://localhost:8780/
