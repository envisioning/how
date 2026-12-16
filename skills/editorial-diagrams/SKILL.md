---
name: editorial-diagrams
description: Build Envisioning-style responsive information-design diagrams using Hybrid HTML + SVG, monochrome + single brand accent, transferable mental models, and disproportionate label scaling so text stays legible at every screen width.
---

# Editorial diagrams

Use this skill whenever turning text, operating principles, or research into a diagram or visual model for web pages, handbooks, or essays.

## 1. Concept first: make it transferable

- **Teach a mental model, not an org chart.** A reader outside the company should be able to understand and borrow the idea in five seconds.
- **Name what you count.** If a diagram or caption mentions a count (for example, five experiments or four facets), list the exact items in the same view.
- **Envisioning first.** Lead with the underlying principle or habit. Specific internal tools come after as concrete examples.
- **No em dashes.** Use periods, commas, colons, or parentheses.

## 2. Color discipline: monochrome + one brand accent

- **Never use 3-4 competing category colors.** Reduce cognitive overhead to neutral ink (`currentColor` at full, muted, and hairline opacities) plus **one** brand accent (`var(--primary)`).
- **No lime wash in dark mode.** Lime tinted over the dark surface reads as olive at any opacity. In dark mode, mark the accent cell with a lime inset border and lime text instead of a fill.
- **Never put thin brand-lime text on light backgrounds.** Use `var(--primary)` for fills, pill backings, borders, dots, and active arrows. Keep all text in high-contrast `currentColor` so every label stays readable in both light and dark modes.

## 3. Hybrid HTML + SVG (disproportionate label scaling)

Do **not** trap dense labels inside a wide fixed `<svg viewBox="0 0 720 ...">`. When a fixed SVG shrinks to half-width or mobile, `10px` labels shrink linearly to unreadable `5px` text.

Instead, split structure and geometry cleanly:

- **HTML owns all text, grids, boxes, and axis labels.** Use CSS Grid / Flexbox with readable `text-xs` (`12px`) to `text-sm` (`14px`) copy. When the container narrows, the diagram compresses or stacks vertically while labels stay full-size (growing relatively as the diagram shrinks), wrap naturally, and remain selectable and accessible.
- **SVG owns only pure vector geometry** (curves, arrows, rings, radial network nodes, pyramids). Crop each SVG's `viewBox` tightly around the geometry and apply `vectorEffect="non-scaling-stroke"` on structural lines so hairlines stay crisp at every scale.
- **Reflow multi-column flows on small screens.** Three-stage horizontal ladders and 3-column pipelines must stack cleanly on narrow viewports.
- **Never reflow a matrix.** A 2x2 or any grid whose meaning comes from its axes stays a grid at every width. Stacked quadrants lose the axes and stop meaning anything. On narrow screens shorten the cell text and move the Y-axis into a thin vertical column instead.
- **Axis labels sit on what they name.** Each Y label is centred on its row and each X label on its column, inside the same grid as the cells. A label column that spans the axis captions too drifts off its row.
- **Keep matrices squarish.** Cap a 2x2 in width (about 40rem) and centre it, with near-square cells, instead of stretching it across a wide card.
- **Resolution at distance.** The overview shows the concept only (quadrant names, axes). The chapter page shows the full diagram with examples.

## 4. Micro-detail checklist (before shipping)

- **Symmetric axis grammar:** X-axis and Y-axis labels must use the exact same typographic hierarchy (for example, `CAPS` primary label with a `lowercase` subtitle underneath on both axes, never caps-in-parentheses on one axis and a subtitle on the other).
- **Clipped radial connectors:** Lines connecting to a translucent circle must align on the radial vector from the circle's midpoint and terminate cleanly at the circle's perimeter radius (never showing through the inside of the circle).
- **Flushed corners:** Shaded quadrant fills inside rounded containers must use `overflow-hidden` (HTML) or `<clipPath>` (SVG) so corners round flush with the outer border. An inset ring or border on a corner cell needs its own matching radius (outer radius minus the border width), because clipping cuts the ring off square.
- **Pixel-aligned headings:** Any pill or badge behind a heading must be outset by its horizontal padding so the text aligns flush with sibling headings and subtitles.
- **No decorative figure numbers:** Skip `Fig. 01` or `Model 02` prefixes unless prose explicitly cross-references them. Let the diagram title stand on its own.
- **Whole-card affordance:** When a diagram links to a deeper chapter, make the entire diagram card clickable with a clear pill CTA (`Read: <chapter> ↗`), not a faint corner link.
