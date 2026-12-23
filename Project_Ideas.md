### Image portfolio framer.

```text
╔═══════╗
║ ▗▄  ° ║
║▟██▙▄▟▙║
╚═══════╝
```

**Initial thoughts:**
- Does it embed photos? Does it export as a static image?

**Answer to the open question: do both.** Photos load locally in the browser (drag and drop, nothing uploaded). The framed result can then be exported two ways:
- **Static image:** PNG/JPEG for sharing, print, or socials.
- **Embeddable:** a self-contained HTML/SVG snippet or a small gallery bundle (zip) to drop into a personal site.

**Concept**
- Drop in one or more photos, pick a frame style, and get a polished "gallery wall" or single-frame presentation.
- Frame styles: thin black border, white museum mat, wood or metal frame (CSS/SVG textures), polaroid, film strip, and a drop shadow on a wall color.
- Layouts: single, diptych/triptych, and a grid or salon-style wall with an auto-packing layout.

**Tech spec**
- Stack: Vite + TypeScript, with React or Svelte for the UI. No backend.
- Rendering: SVG for the frame and mat (resolution independent), with the photo as an `<image>`/canvas layer.
- Export:
  - PNG: render to `<canvas>` at 2x-4x scale and call `canvas.toBlob()`.
  - SVG: serialize the DOM node with the image inlined as a base64 data URI.
  - Gallery bundle: `JSZip` plus a static HTML template.
- Metadata: `exifr` to read EXIF (camera, lens, aperture, date) and show it as an optional caption plate.
- Project state: one JSON document (`{ photos[], layout, frameStyle, matWidth, background }`) saved to `localStorage`, with import/export.
- Gotchas: very large images (downscale for preview, use full-res only on export), EXIF orientation, canvas memory limits on mobile.

**MVP:** one photo, 3 frame styles, mat width slider, PNG export.
**Stretch:** multi-photo wall layouts, captions from EXIF, print-size presets (8x10, 11x14) with DPI awareness, shareable link.

--
### Weather / Peleton / Phone usage Grid.

```text
┌───┬───┬───┐
│ ☼ │ ◎ │ ▯ │
├───┼───┼───┤
│░▒▓│▒█░│▓░█│
└───┴───┴───┘
```

**Initial thoughts:**
- What would data would go there

**Concept:** a personal "daily dashboard" made of a grid of tiles. The top row shows today's value (icon plus number). The bottom row shows the history as a heatmap or sparkline for each metric, like the shaded blocks in your sketch.

**What data goes in each tile**

| Tile | Today (top row) | History (bottom row) | Source |
|---|---|---|---|
| Weather ☼ | temp, condition, precipitation | 30-day high/low heatmap | [Open-Meteo](https://open-meteo.com) (free, no API key) |
| Peloton ◎ | workouts today, minutes, output | GitHub-style activity heatmap | Peloton CSV workout export (reliable). The unofficial API is undocumented and could break. |
| Phone ▯ | screen time, pickups | daily screen-time bars | Manual CSV, or an iOS Shortcut that POSTs to a webhook. Neither iOS nor Android has a public API for this. |

Other tile ideas: steps/sleep (Apple Health export), commits (GitHub API), spending (ties into the payments map), mood (one tap a day).

**Tech spec**
- Tile contract: each tile is `{ id, title, fetch(): Promise<Series>, render(series) }`, where `Series = { date, value }[]`. New tiles are then a single file.
- Storage: start with local JSON/CSV files in `/data`. Add SQLite or a Google Sheet later.
- Stack: static site (Vite + TS or Astro). Use a small serverless function or cron script to fetch and cache data where an API key or CORS blocks the browser.
- Viz: CSS grid for the layout, plus a tiny heatmap/sparkline component (SVG or `<canvas>`). Use intensity levels 0-4 like a contribution graph.
- Display: dark, low-power "always on" view that would work on a spare tablet or e-ink display.

**Honest caveat:** phone usage and Peloton are the hardest to automate. Start with weather (easy win), then add CSV imports for the other two.

**MVP:** 3 tiles, with weather live and the other two fed by sample CSVs.

--
### Mapping with payments

```text
  ╭───╮
  │ $ │
  ╰╮ ╭╯
░▒░░▼░░▒░
```

**Initial thoughts:**
- Where we locally spend a lot of money

**Concept:** map your card transactions to see spending hotspots by neighborhood, merchant, and category. For example: "where do we spend the most within 5 miles of home?"

**Data pipeline**
1. **Ingest:** bank/credit-card CSV exports (the simplest and most private option). Plaid is possible later but adds cost, setup, and a real security burden.
2. **Clean:** normalize merchant names (strip `SQ *`, `TST*`, store numbers) and parse date, amount, and category.
3. **Geocode:** merchant name to lat/lng. Options are Nominatim (free, 1 request/sec, so cache aggressively), Photon, or Mapbox/Google Places (better results, paid). Bias searches to your home area so "Target" resolves to the local store.
4. **Cache:** store `merchant -> {lat, lng, place_id}` so each merchant is geocoded once. Add a manual override table for misses and online-only merchants.
5. **Visualize.**

**Tech spec**
- Map: MapLibre GL JS with free tiles (OpenFreeMap or Protomaps), plus `deck.gl` for layers.
- Layers: a heatmap, an H3 hex-bin layer (spend per hex), and proportional circles per merchant. Add a time slider and a category filter.
- Storage: SQLite, or DuckDB-WASM to query CSVs directly in the browser. Keeping it all local is a good privacy story.
- Stack: Vite + TS front end. Python or Node scripts for the one-off clean and geocode step.
- Data model: `transactions(id, date, amount, merchant_raw, merchant_clean, category, lat, lng)`.

**Privacy notes:** keep the data local and git-ignored (add `data/` to `.gitignore`). Never commit real transaction files. Consider a "fuzz location" toggle for screenshots.

**MVP:** one month of CSV, geocode the top 50 merchants, show a circle map.
**Stretch:** per-neighborhood totals, "local vs chain" split, month-over-month comparison.

--
### Collor palette generator

```text
┌──┬──┬──┬──┐
│██│▓▓│▒▒│░░│
│██│▓▓│▒▒│░░│
└──┴──┴──┴──┘
```

**Initial thoughts:**
- Big list of good color combinations
- Basic chart types to visualize color combinations

**Concept:** generate, browse, and preview color palettes. The key feature is previewing palettes on real chart types, not just as swatches.

**Generating palettes**
- Work in **OKLCH** (perceptually uniform) rather than HSL, so lightness steps look even. Use the [`culori`](https://culorijs.org) library.
- Harmony modes: analogous, complementary, triadic, split-complementary, and monochrome ramps.
- Generate from a seed color, from an uploaded image (k-means or median-cut extraction), or randomly with constraints (min contrast, max chroma).
- Palette types: **categorical** (distinct hues), **sequential** (light to dark), and **diverging** (two hues meeting at a neutral). Each needs different rules.

**The "big list"**
- Start with a curated JSON file: `{ name, type, colors[], tags[], source }`.
- Permissively licensed seed sources: ColorBrewer, Open Color, Radix Colors, and Tailwind's default palette. Check licenses before copying anything else.
- Allow favoriting, tagging, and "similar palettes" via color distance (ΔE in OKLab).

**Preview chart types**
- Swatch strip and gradient ramp.
- Bar chart (grouped and stacked), line chart, scatter, donut, and heatmap.
- Mini UI mock (button, card, text on background) to check contrast.

**Checks and export**
- Contrast: WCAG 2 ratios and ideally APCA. Flag text/background pairs that fail.
- Color-blind simulation (protanopia, deuteranopia, tritanopia), with `culori` or a matrix filter.
- Export: CSS custom properties, Tailwind config, JSON, and an image of the palette.

**Tech spec:** Vite + TS + a small chart lib (or hand-rolled SVG, which is trivial for these charts). State is the palette array, kept in the URL hash so palettes are shareable.

**MVP:** seed color, 4 harmony modes, bar/line/donut preview, copy as CSS vars.

--
### Fun retor desktop for apps

```text
┌───────────┐
│ ▣  ┌────x┐│
│ ▣  │ >_  ││
│ ▣  └─────┘│
└────┬─┬────┘
   ──┴─┴──
```

**Initial thoughts:**
- A desktop interface for exploring apps
- Double click to open app details and information
- Check out posthog for inspiration

**Concept:** a retro OS-style desktop (icons, draggable windows, taskbar) used as a portfolio or catalog of your apps and projects. PostHog's website uses a similar OS-style desktop UI, so it's a good reference for interactions and tone.

**Interactions**
- Desktop icons with single-click to select and double-click to open.
- Draggable, resizable, focusable windows with z-order and minimize/close.
- Taskbar or dock showing open windows, plus a start menu or "About this computer" window.
- Window content for each app: description, screenshot carousel, tech stack, links (repo, live demo), and status.
- Easter eggs: a working fake terminal window (`>_` in your sketch) with commands like `ls apps`, `open <app>`, and `help`. Add boot-up animation, sound toggle, and a Trash with "deleted" ideas.

**Tech spec**
- Stack: Vite + React + TS with Zustand for window state. Vanilla JS is also fine for a small version.
- Window manager state: `windows: { id, appId, x, y, w, h, z, minimized }[]`, plus actions `open`, `close`, `focus`, `move`, `resize`.
- Dragging and resizing: `react-rnd`, or custom pointer events.
- Styling: retro CSS libs such as `98.css`, `XP.css`, or `System.css` (classic Mac) save a lot of time.
- Content: a single `apps.json` (`{ id, name, icon, description, screenshots[], links[], tags[] }`). Rendering from data means adding an app is one entry.
- Mobile: fall back to a simple list or full-screen windows, since drag and drop desktops don't work well on small screens.
- Accessibility: keyboard focus, `Enter` to open, `Esc` to close, and ARIA roles for dialogs.

**MVP:** 4 icons, double-click opens a draggable window with details, close button, and a z-order fix.
**Stretch:** terminal app, wallpaper picker, persisted window positions, theme switcher (Win98 / Mac System 7).

--
### SVG producer for plotter

```text
╞═════╤═════╡
│     ▼     │
│ ╱╲  ╱     │
│╱  ╲╱      │
└───────────┘
```

**Initial thoughts:**
- Add in some data, get data from simple spreadsheets and get a viz output
- Different basic chart types to visualize data
- Sample data to pull from

**Concept:** a CLI or small web tool that turns CSV data into plotter-friendly SVGs, which are great for pen plotters like the AxiDraw.

**Plotter constraints that shape the design**
- Use **strokes only, no fills**. A pen can't fill, so solid areas become **hatching** (parallel lines at an angle and spacing).
- Use **single-line text**. Normal fonts draw outlines, so use Hershey single-stroke fonts (for example `hersheytext` or `opentype` converted to centerlines).
- Work in physical units (mm) with real page sizes (A4, A3, Letter) and margins. Set the SVG `width`/`height` in mm and use a matching `viewBox`.
- Use **one `<g>` per pen color**, ideally with Inkscape layer attributes, so the plotter software can pause for pen swaps.
- Reduce pen travel: merge connected segments, remove duplicate lines, and reorder paths. `vpype` does this well (`linemerge`, `linesort`, `reloop`).

**Chart types:** line, bar (hatched), scatter (small circles or crosses), area (hatched), radial or polar, and a "generative" variant such as noise-offset lines (Joy Division style) for fun.

**Tech spec**
- **Option A, Node/TS:** `papaparse` for CSV, `d3-scale` and `d3-shape` for geometry, and a small SVG string builder. Good if it will later become a web tool.
- **Option B, Python:** `pandas` + `svgwrite` or `vsketch`, with `vpype` to optimize the output. This has the best plotter tooling.
- Suggested CLI:
  ```text
  plotviz data.csv --chart line --x date --y value --page A4 --margin 15 --out chart.svg
  ```
- Config file (`chart.yaml`): chart type, column mapping, page size, pen layers, hatch angle/spacing, and title.
- Pipeline: `CSV -> parse -> scale to page mm -> chart generator -> paths -> optimize -> SVG`.

**Sample data to pull from**
- Gapminder (life expectancy and GDP), NASA GISS global temperature anomaly, NYC Open Data or other city open data, Our World in Data CSVs, and your own Peloton and weather data from the dashboard idea.
- Keep 3-4 small CSVs in `/samples` so the tool works out of the box.

**MVP:** CSV in, line chart and hatched bar chart out, A4 page, single pen layer.
**Stretch:** multi-pen layers per series, axis ticks with Hershey labels, live preview in the browser, direct plot via the AxiDraw CLI.

--
### Data Viz Project

```text
┌──┬──┐     █
├──┼──┤   ▄ █
├──┼──┤ ▂ █ █
└──┴──┘ █ █ █
```

**Initial thoughts:**
- Basic data source. Maybe job tracker spreadsheet.
- Connect and use table library (AG Grid?) and charting library (Evil Charts?)

**Concept:** a small dashboard with an editable table of job applications on one side and charts that update live from the same data on the other.

**Data source: job tracker**
- Columns: `company`, `role`, `status` (Wishlist / Applied / Screen / Interview / Offer / Rejected / Ghosted), `applied_date`, `source` (referral, LinkedIn, etc.), `salary_min`, `salary_max`, `location` / `remote`, `contact`, `next_step`, `notes`.
- Start with a local CSV or JSON seed file of 30-50 fake rows. Later, read from a published Google Sheet CSV URL so you can edit the data in a spreadsheet.

**Chart ideas**
- Funnel (Applied to Screen to Interview to Offer) and status breakdown (donut).
- Applications per week (bar) and cumulative applications (line).
- Response time distribution and salary range by company (range bars).
- Sankey from source to outcome.

**Tech spec**
- Stack: Vite + React + TypeScript, Tailwind + shadcn/ui.
- Table: **AG Grid Community** (free) gives sorting, filtering, inline editing, and column resizing. Note that AG Grid's *integrated charts* are Enterprise-only, so use a separate chart library.
- Charts: Evil Charts is a good fit if you're already using shadcn. As far as I know it's a shadcn-style component set built on Recharts, but verify before committing. Recharts, Tremor, and Observable Plot are alternatives.
- State: one shared `rows` array (Zustand or React context). Table edits update the store, and charts derive their data from it with `useMemo`. Wire AG Grid's `onCellValueChanged` to the store.
- Data layer: `loadRows()` returns a typed `JobApplication[]` and hides whether it came from CSV, JSON, or a Sheet. Validate with `zod`.
- Interactions: clicking a chart segment filters the grid (for example, clicking "Interview" filters to those rows). Use grid external filtering for this.

**MVP:** seed CSV, AG Grid with editable status, two charts (status donut, applications per week) updating live.
**Stretch:** cross-filtering, persist edits to `localStorage`, export to CSV, dark mode.

--
### Cross-project notes

**Shared pieces worth building once**
- **CSV loader and typed schema:** used by the dashboard grid, payments map, SVG plotter, and data viz project.
- **Sample data folder:** one set of fake or open datasets reused across projects.
- **Color palettes:** the palette generator can feed chart colors for the data viz and plotter pen colors.
- **Retro desktop as a front door:** it can link to every other project as an "app".

**Suggested order (quick wins first)**

| Order | Project | Effort | Why |
|---|---|---|---|
| 1 | Data Viz Project | Small | Well-trodden stack, quick visible result |
| 2 | Color palette generator | Small-medium | Self-contained, no external data |
| 3 | Retro desktop | Small-medium | Mostly UI and content, fun to build |
| 4 | SVG producer for plotter | Medium | Clear scope, especially with `vpype` |
| 5 | Image portfolio framer | Medium | Canvas and export details take time |
| 6 | Weather / Peloton / Phone grid | Medium | Data access is the hard part |
| 7 | Mapping with payments | Medium-large | Geocoding quality and privacy need care |

**Open questions to decide**
- Web-only (hosted on GitHub Pages or Vercel) or also local scripts?
- One monorepo for all of them, or one repo each?
- TypeScript everywhere, or Python for the plotter and data cleaning?
