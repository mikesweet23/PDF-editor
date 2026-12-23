# ADI Markup

A simple drawing markup tool for ADI Climate Systems. Open a PDF, JPEG or PNG, mark it up, measure it, and save or export it again.

It is a single file, `index.html`, that runs in the browser (Chrome or Edge recommended). Nothing is uploaded: files stay on your computer. It needs an internet connection the first time it loads, to fetch the PDF libraries.

## Using it

- **Run locally:** double-click `index.html`.
- **Host for the team:** put `index.html` on any web server, SharePoint or Teams site, or GitHub Pages (Settings → Pages → deploy from branch).

## Install as an app (PWA)

When ADI Markup is served over https, for example with GitHub Pages (**Settings → Pages → Deploy from branch → `main` / root**), it can be installed like a desktop program:

- **Chrome / Edge (Windows, Mac):** click the install icon at the right of the address bar, or **⋮ → Save and share → Install page as app**. It gets its own window, a desktop/Start-menu icon, and appears under **Open with** for PDF, PNG, JPEG and TIFF files.
- **iPhone / iPad:** Share → **Add to Home Screen**. **Android:** ⋮ → **Install app**.

### Updates – nothing goes stale

- The installed app always loads the **latest published version** when online. The stored copy is used only offline, or when the network takes longer than 5 seconds.
- A running app checks for a new version every 30 minutes and whenever its window is brought back into view.
- **No drawing open:** it updates itself straight away.
- **Drawing open:** an **Update available** box appears. **Update now** saves the drawing, reloads into the new version and reopens it; **Later** asks again in 2 hours.
- **Settings → App updates → Check now** checks on demand.
- When publishing, push `index.html` to `main`. Nothing else needs changing: updates are detected from the file itself.
- Bump `CACHE` in `sw.js` only if you add new core files that must work offline.

### Icons

`icons/` holds the app icon: SVG source, 192/512 PNG, a maskable 512 PNG for Android, an Apple touch icon and `favicon.ico`. The favicon is also embedded in `index.html`, so it shows even when the file is opened straight from the desktop.

## iPad, Apple Pencil and iPhone

Open the web address in Safari and use **Share → Add to Home Screen** to install it like an app (it updates itself the same way).

- **Select many, Copy and Paste:** **Select many** in the touch bar lets you tap markups to add them to the selection, or drag on empty space to box-select. **Copy** and **Paste** work on the whole selection. With several markups selected, colour, line width, text size, symbol size and the other settings in the bar change all of them at once: − / + step each one from its own size, while the slider or a typed value sets them all to the same size. Pasted HVAC symbols get the next free tag numbers.
- **Touch bar:** a floating bar appears on touch screens with **Undo / Redo**, **Finish** (for pipes, runs, areas and polygons), **Cancel**, **45°/90°** (the on-screen version of holding Alt), **Square** (the on-screen version of Shift) and **Delete**.
- **Apple Pencil:** the first button in the touch bar switches between **Pencil only** and **Finger draws**, and is remembered. It turns on by itself the first time a Pencil is used. In Pencil only, hands never draw, select or move anything: the Pencil always wins, even if your palm lands first. One finger pans and two fingers zoom; Settings can ignore single fingers completely, and can make freehand lines thicker when you press harder.
- **45°/90° button:** lines go at any angle. Tap the button to lock them to 45°/90°, or hold it with your other hand while drawing. Pipes start locked; the button frees them.
- **Magnifier:** appears above your finger while you place or drag a point.
- **Gestures:** pinch to zoom and two-finger drag to pan work in the middle of drawing a pipe without losing it. Two-finger tap = undo, three-finger tap = redo. Flick sideways to turn the page when the whole width is showing. Double-tap to finish a pipe or run, or to edit text.
- **Line width, text size and symbol size:** the − and + buttons step one size at a time (line: 0.25, 0.5, 0.75, 1…; text: 1, 1.5, 2…; symbols: 10%, 15%, 20%…), and the box next to them takes any exact value. The sliders snap to the same sizes. Select a placed HVAC symbol to resize it the same way with **Symbol size** in the bar above.
- **Bigger targets:** handles, rotate grip and buttons are larger on touch screens, and taps are more forgiving.
- **Saving:** on iPad and iPhone a **Share / Save** button opens the iOS Share sheet: Save to Files, Mail, Teams, OneDrive and so on.
- **Large drawings:** rendering stays within iOS limits (about 16 megapixels per image), so big A1/A0 sheets and exports don't come out blank.
- **iPhone layout:** tools run along the bottom, the side panel slides in as a drawer, and the HVAC symbols open as a bottom sheet. On a phone, Export lives inside **Save**.

## Features

| Area | What you can do |
|---|---|
| Open | PDF (all pages), JPEG, PNG, TIFF (including multi-page TIFFs, LZW/Deflate/JPEG/CCITT), WebP, GIF, BMP and saved `.adimarkup.json` projects. Drag and drop or use **Open**. **Select or drop several images at once** to get one page per image (in filename order, phone photos turned the right way up), ready to step through and mark up. Images dropped onto an open drawing can be placed on the page, added as new pages, or opened as a new document. |
| New / blank canvas | **New** (header) opens a window to **open another drawing**, start a **blank canvas** (A4–A0, portrait or landscape, drawing scale such as 1:50 set automatically, optional 5 mm or 10 mm grid) to draft a concept from scratch, or **close** the current drawing. If there are unsaved changes you're asked to **Save first**, **Don't save** or **Cancel**. Blank canvases are true-size PDFs, so measuring, symbols, schedules and exports all work as normal. |
| Pages | **+ Add page** (Pages tab, or **+ Page** next to the page numbers) inserts a blank page after the current one, with the same size and scale (and grid, on a blank canvas). **+ Image pages** adds one or more images after the current page, each as its own page. **Delete page** removes the current page. **Move up / Move down**, or dragging the page pictures, changes the order. All page changes can be undone. A JPEG, PNG or TIFF drawing is turned into a PDF the first time you change its pages; markups and scale carry over. |
| Scale | Use the **No scale / Scale** button at the bottom. Either type the drawing scale (1:50, 1:100…) for PDFs, or draw along a known dimension and type its length. You can set the scale per page or for all pages. |
| Measure | Length, multi-point run (total length), and area (m² plus perimeter). Choose mm or m. Page totals appear on the Markups tab. |
| Draw | Line, arrow, rectangle, ellipse, polygon and freehand. Lines go at **any angle**, with the angle shown as you draw, and click into place when nearly level, upright or at 45°. **Hold Alt (or Shift) to lock to 45°/90°**, or use the **45°/90°** button to keep the lock on. Pipes work the other way round: locked unless you hold Alt. Lines snap exactly onto existing end points. All of this can be changed in Settings. Shift draws squares and circles. |
| Cloud markup | A "bubbly" cloud drawn as a box or an ellipse/circle, with its own outline and fill colour and an attached note. Use it to flag an area for change, an instruction or documentation. Optional rev tag. Double-click a cloud to add or edit its note. |
| Colours and rotation | Every shape has an outline colour, plus a fill colour with strength (none, light, medium, solid). Rotate any selected markup by dragging the round handle above it (Shift snaps to 15°), with the ⟲/⟳ buttons, by typing an angle, or with `[` and `]`. |
| Colour code | Swatches with meanings (red = remove, green = new, etc.), which you can edit in Settings. The **Colour key** tool places a legend on the drawing. |
| Text | Text boxes and callouts (arrow plus note). **Edit text in the drawing (D):** click any word or line of text in a PDF to change it. The old text is whited out and an editable text box appears in its place, at the same size, colour and angle. Clear the box to delete the text. (Scanned drawings have no real text: use White-out and Text instead.) |
| Eraser | **Eraser (Z):** drag over lines and marks in the drawing to rub them out. Set its size with the Line slider. The **Rub out on** list (top right) chooses what it rubs out: **Everything** (covers the drawing and any markups under it), **Drawing only** (rubs out the drawing but leaves your markups) or **a single markup layer** – only that layer is rubbed out, and the rub-outs move with it. Erasing everything or the drawing makes eraser strokes you can select, move or delete; ↺ in the layers list undoes the rubbing out on a layer. |
| Layers | Selecting a markup opens a small **Layers** panel (top right) listing the layers stacked at that spot, top first – for example a pasted copy and the original under it. Click a row to select that layer (Shift+click to add), **▲ / ▼** move it in front of or behind the layer it overlaps, **⌫** rubs out part of that layer only, **🗑** deletes it. Tick **All** to list every layer on the page; ▾ collapses the panel. |
| Highlight | Highlighter pen and highlight box. |
| Stamps | APPROVED, APPROVED AS NOTED, REVISED, FOR COMMENT, NOT FOR CONSTRUCTION and more. Each stamp includes ADI Climate Systems, your initials and the date. |
| Move part of a drawing | **Move part of drawing** tool: box an area, then drag it to its new position. The original spot is whited out. |
| Images | Insert a signature, logo or photo, or paste one with Ctrl+V. |
| Sign | **Sign** tool (G): draw, type or upload your signature once and it's saved in your browser. Click to place it on any drawing, optionally with a "Signed by … · date" line. Each person's browser keeps its own signatures; nobody else can see them. It's an image of a signature, not a certificate-based digital signature. Signatures can be resized (proportions kept), rotated and deleted. |
| HVAC symbols | **HVAC symbols** tool (Q) opens a panel of 94 schematic symbols in nine groups. **Valves:** isolating, ball, butterfly, globe, non-return, DRV, commissioning set, drain valve, drain to waste (tundish), drain cock, safety/relief, lockshield, PRV, TRV, TMV, double check (with bleed), double block and bleed, solenoid, flushing bypass. **Control valves:** 2-port, 3-port mixing/diverting, zone valve, PICV, DPCV. **Pumps & ancillaries:** pump, twin pump, strainer, bypass valve, flexible connection, air vent, expansion vessel, flow and heat meters. **Water treatment:** dirt separator, air separator, air & dirt separator, low loss header (plain rectangle), magnetic filter, side-stream filter, vacuum degasser, dosing pot. **Plant & equipment:** heat exchangers, chiller, cooling tower, boiler, CHP, ASHP, GSHP, buffer vessel, pressurisation unit, water softener, HW cylinder/calorifier, HIU, cold water storage tank, booster set, solar thermal, immersion heater. **Heat emitters & terminals:** radiator, UFH manifold, FCU, fan convector, trench heater, chilled beam. **Ventilation & air conditioning:** AHU, VAV box, fan, MVHR, VRF/split indoor and outdoor units. **Sensors & controls:** test point, temperature/pressure sensors, pressure switch, differential pressure, flow switch, gauge, thermometer, room and outside air sensors, frost stat, BMS controller. **Pipework:** rise, drop, connect to existing, pipe break, continuation, anchor, guide, expansion bellows, reducer, capped end, flow arrow. Click to place (keep clicking for more), choose horizontal/vertical runs and a size. **Rotate & flip** in the symbols panel sets how the next symbol goes down (⟲/⟳ 90° and 15°, or type an angle; `[` `]` also rotate), with a preview: **⇋ Reverse** flips a symbol along the pipe (e.g. reverses a non-return valve), **⇅ Other side** flips it across the pipe (actuator, stem or drain on the other side). Lettering on the symbol stays readable. A placed symbol can be rotated and flipped the same way from the bar above when it is selected (several at once too); `F` reverses and `Shift+F` flips to the other side. **Tags are numbered automatically** (IV1, IV2…, P1, DRV1…), and a **Size** (e.g. 28mm) can be set before placing or on any selected symbol. A **valve & component schedule** is added to the page with the first symbol and fills in automatically (symbol, description, size, quantity, tags such as IV1–IV3). It also lists **pipework** drawn with the Pipe tool (service, size and measured length) and ends with an editable **note** (default: a pipe-sizing note; select the schedule to change or clear it). Drag it anywhere or delete it (it stays off for that page unless re-ticked in the panel). **Tags: on/off** (bottom bar, also in the symbols panel and the Document tab) hides or shows every symbol tag and the schedule for the whole document, on screen and in exports, and is saved with the project. Symbol counts are on the Markups tab and every symbol is in the CSV schedule. The symbols follow common UK schematic conventions; check them against your project's legend. |
| Pipe services | **Pipe** tool (J): pick a service (LTHW flow/return, CHW flow/return, CWS, MCWS, HWS, HWS return, condensate, gas, refrigerant), optionally a size, then click along the route and double-click to finish. Each service has its own colour and line style, and labels such as "LTHW F 28mm" repeat along long runs and keep clear of crossings. **Run → Pair** draws flow and return together along one route (LTHW F/R, CHW F/R, HWS/HWSR; other services draw two of the same), with a choice of which side the picked service sits and a **Gap** (tight to extra wide). The pair turns corners together and is saved as two pipes, so each has its own length in the schedule. **Crossovers:** where a pipe crosses one drawn before it, it hops over with an arch, and one arch spans a whole flow & return pair. A pipe that ends on another is treated as a connection, not a crossing. With a scale set, lengths per service show on the Markups tab and in the CSV. |
| Pages | Thumbnails, page navigation, rotate page. |
| Save | **Save** opens a window where you can rename the file, set the date, and choose **Save project** (an editable `.adimarkup.json` file you reopen with **Open**) or export a PDF, PNG, JPEG or CSV. A badge next to the name shows **Not saved** or **Saved**, and a confirmation appears at the top of the screen when a file is saved. Exported PDFs contain the markups as real lines and searchable text, so they stay sharp at any zoom (parts rubbed out with the eraser, and pictures, go in as images). The app also backs up your last 8 drawings in the browser as you work: find them under **Recent drawings** on the welcome screen. |
| Export | PDF (all pages, original drawing kept as vectors), PNG, JPEG, and a CSV schedule of every markup and measurement. |
| Rename and date | Rename in the header or the Document tab. Today's date is filled in automatically and used in file names (`Name_2026-11-04.pdf`). An optional ADI footer stamp (name, date, initials, rev) is added to each page. |

## Keyboard shortcuts

| Key | Tool | | Key | Tool |
|---|---|---|---|---|
| V | Select | | T | Text |
| H / Space | Pan | | O | Callout |
| L | Line | | S | Stamp |
| A | Arrow | | I | Image |
| G | Sign | | Q | HVAC symbols |
| J | Pipe service line | | | |
| R | Rectangle | | K | Colour key |
| E | Ellipse | | Y | Highlighter |
| P | Polygon | | B | Highlight box |
| F | Freehand | | W | White-out |
| C | Cloud markup | | X | Move part of drawing |
| M | Measure | | N | Run |
| U | Area | | D | Edit text in the drawing |
| | | | Z | Eraser |

| Shortcut | Action |
|---|---|
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+S | Save (Ctrl+Shift+S to save as) |
| Ctrl+D | Duplicate the selected markups |
| Ctrl+C / Ctrl+V | Copy and paste markups, one or many (works across pages). With the mouse over the drawing, Ctrl+V pastes where the pointer is |
| Ctrl+X | Cut the selected markups |
| Ctrl+A | Select every markup on the page |
| Shift+click | Add a markup to the selection, or take it out |
| Shift+drag | Box-select: drag right for markups fully inside the box, drag left for anything the box touches |
| Del | Delete the selected markup |
| Arrow keys | Nudge the selected markup |
| `[` / `]` | Rotate the selected markup 15° (with Shift: 90°) |
| Alt (hold) | Draw or drag straight lines at any angle; without it they lock to 0° / 45° / 90° |
| Mouse wheel / + / − / 0 | Zoom / zoom in / zoom out / fit page |
| Page Up / Page Down | Change page |

## Settings

The ⚙ button lets you set your initials, upload the company logo (used in the header and footer stamp), choose default units, and edit the colour key meanings. Settings are stored in the browser on each computer.

## Notes

- PDF export keeps the original drawing as vectors and lays the markups over it, so text and linework stay sharp.
- White-out covers text visually. The original text is still inside the PDF underneath, so someone could still copy or search it.
- Libraries: [pdf.js](https://mozilla.github.io/pdf.js/) 3.11.174 and [pdf-lib](https://pdf-lib.js.org/) 1.17.1 from cdnjs. For TIFF files only, [UTIF.js](https://github.com/photopea/UTIF.js) 3.1.0 (jsDelivr) and [pako](https://github.com/nodeca/pako) 2.1.0 (cdnjs) are loaded when needed.
- Marked-up images can be exported as PDF (all pages), PNG or JPEG.
