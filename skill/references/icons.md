# Icons — what to use when, and how

Labels: **[official]** = Nothing's own materials · **[measured]** = device
screenshots (2026-11-14 set, plus the 2026-11-28 multi-device web set) ·
**[impl]** = reference-implementation values. Claim audit: `fact-check.md`
("Icon rules" section). Cross-links: construction basics also live in
`components.md`; hardware light is in `feedback.md`.

## The four tiers

| Tier | What it is | Construction | Use for |
|---|---|---|---|
| 1. Outline system icons | Geometric stroke icons, 24dp grid [impl] | 1.5–2.2 stroke, round caps + joins, `currentColor`, never filled, never multicolor [impl] | Navigation chrome, list-row leading icons, QS/tile icons, settings rows, media controls |
| 2. Dot-matrix status glyphs | True 9×9 dot grids [impl] | CSS grid, every lit cell a complete circle; gap scales with the dot unit; never `mask`/`clip-path`/dotted borders [impl] | Status/system identity accents: sync, live, notification identity, small system badges |
| 3. Dot-matrix hero glyphs | 25×25 grid — the Glyph Matrix dimension [official]; circularly masked, generated from geometric functions, never hand-drawn bitmaps [impl] | Same complete-circle rule at hero scale | Hero/device-grade identity moments: widget clock faces, timer faces, brand "recording light" moments |
| 4. Brand logotype | NDot 55 [official rule: logotype & product names ONLY] | Proprietary — **never ship it**; nothing in UI uses the logotype faces | Nothing's own branding only. For apps: no substitute logotype tier exists |

**Emoji are never icons.** Unicode symbol glyphs (⏮ ⏭ ✕ ◎ ❚❚) render as
platform emoji — colored, filled, font-dependent. Two shipped bugs in the
reference app came from exactly this. Icons are inline SVG or true dot-grids,
never text characters.

## Decision table — what icon when

| Moment | Tier | Notes |
|---|---|---|
| Row / list leading icon | Outline, 24dp | Monochrome outline, dim ink when inactive |
| QS / toggle tile icon | Outline | Inversion states — see below [measured] |
| Circle icon button | Outline in a circle chip | Measured circle-chip fill #1C1C1C dark [measured] |
| Inline confirmation (check, close) | Outline, 16–20dp | Same stroke family, never emoji |
| Status / system identity accent | Dot-matrix 9×9 | The "mechanical LED" moment; steps() animation |
| Hero identity (widget clock, timer face) | Doto numerals / 25×25 glyph | Hero display only in OS 5 — never a metric tile [official direction] |
| Device physical event (timer done, delivery, call) | Glyph rear-light via Glyph Developer Kit [official] | Requires Nothing's API key; don't fake it with screen flashes or sounds |
| Logotype / brand moment | NDot — Nothing's own material | Apps: skip entirely; no legal substitute |
| Emoji | never | renders as platform emoji |

## Color & states [measured]

- Dark: icons render in ink (`currentColor`); inactive = dim ink.
- QS tile ON: **solid white fill + black icon** — strong monochrome
  inversion, never colored. OFF tile: #1B1B1B (dark) / #D1D1D1 (light) with
  dim icon.
- Circle icon buttons: #1C1C1C fill; in light mode active fill is #1C1C1C
  with a white icon (inverted hierarchy vs dark).
- OS 5 wallpaper-adaptive color: icon accent hues recolor on the **home
  layer only** — measured #D71921 → #1294D2 on a blue wallpaper. App pages
  stay monochrome + signal red.
- Signal red in an icon = the recording-light budget: live / recording /
  sync / error only, 0–2 per screen. Never navigation chrome.
- Dim icons: 50% ink alpha; glow alpha (18%) is decoration only.

## Sizes & targets [impl unless noted]

- Leading row icons: 24dp; inline confirmations: 16–20dp; stroke 1.5–2.2dp.
- List rows measure 44dp tall on device [measured] — keep touch targets
  ≥44dp app-side [impl]; never a bare 16dp icon as the whole target.

## Animation

- OS 5 status bar uses custom-designed system icons with "more expressive
  animations" for signal / Wi-Fi / battery [official].
- App-side: animate transform + opacity only; mechanical `steps()` timing
  for LED-style pulses (the chip dot runs 1s steps(4)); no springs, no
  color-change hover; `prefers-reduced-motion` collapses everything [impl].

## Accessibility

- Never signal with color alone — pair the red dot with position/glyph/label.
- Icons that carry status get a text alternative (`aria-label`); decorative
  icons get `aria-hidden`.
- Icon-only buttons keep the 44dp target and a visible focus ring (hairline).

## Shipped-bug list (each of these really shipped)

1. Unicode symbols as icons → rendered as platform emoji on device.
2. Android ARGB literals copied into CSS (`#1FFFFFFF`) → parsed as
   RRGGBBAA = opaque cyan hairline. Convert the format, never copy the
   literal.
3. `mask`/`clip-path` dot grids → clipped dots into partial circles. Only
   complete circles survive.
4. Framework default drop-shadow under a borderless toolbar → reads as a
   grey band on true black. Kill it.
