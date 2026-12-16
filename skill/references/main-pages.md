# Main pages — hero + grid anatomy [impl]

Measured from the Nothing X app (Nothing Ear (a) device page + Phone (3) Glyph
page), frame-stepped from screen recordings recorded 2026-09. This is the
layout Nothing's own companion app ships for its MAIN pages — treat it as the
reference anatomy for any Nothing-styled app's primary screens. All values
[impl] unless noted; measured px are given at recording scale and rounded to
the dp the tokens support.

Nothing publishes no layout spec; every number here is a measurement from the
recordings, not official.

## Page anatomy (top → bottom)

1. **Page title** — top-left, large (NType-scale H1), body face. Avatar/action
   buttons top-right as 44dp circular chips (`#1A1A1A` fill, white glyph).
2. **Hero zone** — one of the two treatments below; occupies ~40–50% of the
   viewport height, full-bleed width, centered subject.
3. **Readout row** (device pages only) — device name centered under the hero,
   then a battery/status trio: three hairline bars with mono numerals below.
4. **Section kicker** — uppercase dim label ("Tools", "Triggers", "System").
5. **Control grid** — see Grid below.
6. **Bottom pill navigation** — floating, centered; see below.

## Hero — two treatments (the "both animations" rule)

Both exist in the same app; pick by page subject, never mix on one page.

### A. Physical device hero (device-detail pages)

- A **photographic product render**, centered, ~45% of viewport height,
  floating on true black. The one sanctioned exception to the
  "no photographic assets" rule: photography lives ONLY in this slot, only on
  device-detail pages, and only the product itself — never decorative photos.
- The render is **static** — no idle looping animation. Presence + life comes
  from the readouts (battery bars) and the control cards below.
- Scroll: the hero scrolls away with content (normal document flow, no
  pinning, no parallax).
- State changes (connect/disconnect, case open) crossfade the render —
  280ms standard curve, opacity only.

### B. Live glyph hero (system/pages with a live surface)

- The hero is the **dot-matrix surface itself** (25×25 Glyph Matrix spec) —
  an ambient, looping **pattern morph**: hold a pattern ~2–3s, then flip to
  the next as discrete dot flips (~140ms per dot, staggered), never a smooth
  crossfade or pulse. Mechanical LED behavior — the grid is a display, not a
  gradient.
- Dark backdrop (device back / near-black surface `#141414`); the matrix is
  the brightest element on the page.
- `prefers-reduced-motion`: hold one pattern, no morph loop.

### Readout row (treatment A pages)

- Device name centered, body face, ~18–20px.
- Status trio: three columns, each = hairline bar (2dp, track white 14%,
  fill white, round caps) + mono numeral label below (`L 100%` — letter +
  Geist Mono/Doto numeral). Bars are data encoding — never accent red.

## Grid

- **Two-zone rhythm**: full-width cards for grouped/primary controls
  (mode selectors with their own button row), **2-column grid** for simple
  toggle/info cards. Nothing X uses 2 columns as the default density; a
  single full-width card never sits alone in the 2-col grid — it spans both.
- Grid gap ≈ 8–12dp; card radius = lg of the active style (24 classic /
  28 OS 5); card padding 16dp.
- Simple card anatomy: title (16/600, top-left) + status line (13, dim)
  top, **control zone pinned to the card bottom** — toggle (right-aligned),
  icon (left-aligned), or mini visual. Cards have a generous empty middle:
  the control sits at the bottom edge, ~48dp tall zone. Min card height
  ≈ 120–140dp.
- Mode-selector card (full-width): title + status top; bottom row of 44dp
  circular buttons, selected = inverted (white fill/black icon, dark mode)
  — same inversion rule as everywhere else, never accent-tinted.
- Section kickers separate groups; groups are separate cards, not list rows.
- OS 5: cards frost + one hairline; classic: borderless `#1A1A1A` on black.
  Geometry is style-invariant.

## Bottom pill navigation

The floating pill bar from the Glyph page is the reference **bottom
navigation** pattern:

- **Container**: pill (`radius 999`), `#1A1A1A`-scale surface (one hairline in
  OS 5), height ≈ 56dp, padding 6dp, floats centered, 16dp above the bottom
  edge + safe-area inset, above content (content scrolls under it — give the
  scroll container matching bottom padding).
- **Items**: 2–5, icon-only (24dp outline icons — no labels; `aria-label`
  carries the name). Unselected = dim-white icon on the container.
- **Selected item = a raised knob**: a full circle in the page background
  color (black knob in dark mode / white in light) with the icon in ink
  contrast. This is the inversion rule in nav form — active is a *knob*, not
  a color. Never accent-fill the knob.
- **Motion**: the knob slides between slots — 280ms standard curve
  (`cubic-bezier(0.4,0,0.2,1)`), transform only; icons crossfade opacity
  140ms. Mid-travel the knob stretches ~1.3–1.5× width (the selected icon
  rides inside it) and settles back — measured from Nothing X. Press
  feedback = scale 0.97 on the target item.
- This replaces a standard tab bar on main pages that have a hero zone; apps
  may keep a normal header tab strip on secondary/settings pages.
- Haptic: CLICK tick on selection change (see feedback.md).

### Page switch (pill navigation) [measured — Nothing X]

- The page body **crossfades IN PLACE**: the new page fades in over the old,
  ~200ms — both are superimposed for a frame or two. NO horizontal slide,
  no zoom, no parallax push.
- Chrome persists: the pinned header and the pill nav do NOT fade — only the
  page body crossfades beneath them.
- The knob slides to the new slot simultaneously (see Motion above), the
  selected icon riding inside it.
- Scroll position resets to top for the incoming page.

## Scroll behavior (measured, both recordings)

- **Page header is pinned**: title + top-right actions stay fixed; content
  scrolls beneath on the black background (no shadow band — the bg is the
  mask). Native `position: sticky; top: 0` with the page background fill.
- **Hero, readouts, name: normal document flow.** They scroll away with the
  content. Measured: NO parallax, NO pinning, NO scroll-linked fade on the
  device render or glyph hero. Don't add one — the render's stillness is the
  look.
- **The tab strip (4-bar pill) belongs to the hero block** — it scrolls away
  with the hero, never sticks.
- **The pill bottom nav is pinned**: visible at the same position in every
  frame; cards scroll underneath it. The scroll container carries bottom
  padding ≈ nav height + 16dp so the last card clears the pill.
- Overscroll: plain black edge — no stretch/glow effects measured.

## Motion summary for main pages

| Element | Animation | Curve / duration |
|---|---|---|
| Glyph hero | discrete pattern morph, 2–3s hold | 140ms per dot flip, steps |
| Device hero | static; crossfade on state change | 280ms, opacity |
| Page body switch (pill nav) | crossfade in place, chrome persists | 200ms |
| Pill nav knob | slide + mid-travel stretch (~1.4×) | 280ms standard |
| Segment thumb | slide to new slot (never repaint) | 280ms standard |
| Radio ring | pop scale 0.8→1 | 140ms entrance curve |
| Cards entering | fade + 6px rise (standard entrance) | 280ms entrance curve |
| Toggles/mode buttons | knob slide / inversion | 200ms |

All motion respects the global rules: transform + opacity only, no springs,
`prefers-reduced-motion` → durations ≈ 0, loops off.

## Home = hub, not a settings dump

The main/home page is a **directory, not a control panel**. It shows one
entry card per domain — "Sound", "Glyph", "Battery", "About" — and NOTHING
else for that domain:

- Tapping an entry card **navigates to a dedicated page** for that domain,
  and that page (and only that page) carries the domain's full settings.
- No domain's controls appear inline on the home page — no "all sound
  settings on the home screen". The home page answers "what can I configure?",
  a sub-page answers "how?".
- Exception — **live state belongs on the home page**: the hero zone
  (device render, glyph matrix) and its readout row (battery trio) stay,
  because they show *state*, not settings. A transport control (play/pause
  for the connected device) is also state, and may live on the home page.
- Entry cards use the same card anatomy as the grid above: domain name,
  one-line dim status (current value summary, e.g. "ANC off · Bass level 3"),
  control zone replaced by a chevron (right-aligned, dim). The status line is
  the only settings preview the home page gets.
- Navigation is push-style: sub-page slides in (280ms entrance), back returns
  without state loss; the pill navigation is not rendered on sub-pages —
  or the pill hides on scroll — measured: the pill is pinned (see Scroll
  behavior); a sub-page keeps back as the only exit (Nothing X behavior).

Sub-pages reuse this whole document: hero (treatment for the domain), grid,
cards — just scoped to one domain.

## Live demo

[`index.html`](index.html) → **Main pages** tab: both hero treatments, the
control grid, and the pill navigation are rendered live and re-skin with the
CLASSIC / OS 5 and DARK / LIGHT switches.
