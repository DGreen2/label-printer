# Label Printer

A tiny web page for printing simple labels around the house (bins, shelves, cables, the pantry...) on a Zebra printer.
Type on the label and the text grows or shrinks to fill it. Pick a label size, landscape or portrait, and press **Print**.

- **Label sizes:** 2" x 3" (default), 2" x 4" and 4" x 6". These are the stocks as loaded in the printer: 3" wide x 2" tall,
  4" wide x 2" tall and 4" wide x 6" tall.
- **Orientation:** landscape (default) or portrait, as you see it on screen. If that is not how the stock is loaded
  (for example portrait on the 2 x 3, or landscape on the 4 x 6), the label is turned 90 degrees when it prints, so the text
  runs along the long edge. Your size and orientation are remembered on that device.
- **Text:** plain text, centered, bold; press Enter for a new line. Long text just gets smaller.
- **The preview matches the print:** the text is laid out the same way for the screen and for the printer.

## Printing (Zebra Browser Print)
Print draws the label as a picture at the printer's resolution, converts it to ZPL and sends it to the **default printer in
Zebra Browser Print** on the same computer / tablet. Install Zebra Browser Print and set the printer as its default.

**Settings (gear icon, saved on that device):**
- *Printing:* **Zebra Browser Print** (default), **Browser print window** (the normal print dialog, as a fallback; choose a paper
  size that matches, margins None, scale 100%) or **Preview only** (shows what would print and sends nothing).
- *Printer resolution:* 203 dpi (default; ZD621 standard) or 300 dpi. It must match the printer.
- *Left offset for the 3-inch-wide label (mm):* narrow stock sits in the middle of the print head, so the picture may need to be
  moved right. Raise this if the print is too far left on the 3" label.

Calibrate the printer whenever you change label stock (hold Pause and Cancel together for about 2 seconds).

## Files
- `index.html` - the whole app (no build step, no dependencies)
- `CNAME` - custom domain for GitHub Pages (`printer.djgreen.org`)

## Hosting
Publish the repo root with GitHub Pages (Settings > Pages > Deploy from a branch > `main` / `/ (root)`), set the custom
domain to `printer.djgreen.org`, tick **Enforce HTTPS**, and add a DNS `CNAME` record for `printer` pointing at
`YOUR-GITHUB-USER.github.io`. Zebra Browser Print can be called from an https page (the volunteer check-in tool does the same).

To try it locally: `python -m http.server 8780` in this folder, then open http://localhost:8780/
