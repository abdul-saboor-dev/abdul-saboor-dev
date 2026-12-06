# Profile Design & Maintenance Guide

This guide documents the visual identity system, minimal SVG asset pipeline, GitHub rendering constraints, and maintenance workflows for the `abdul-saboor-dev` GitHub profile README.

---

## 1. Design Principles

The profile translates the design language of [abdulsaboor.is-a.dev](https://abdulsaboor.is-a.dev/) into one continuous GitHub editorial experience rather than a stack of boxed slides or pasted website screenshots:

- **Open-canvas continuity:** Opening masthead and closing colophon sit directly on GitHub's light (`#FFFFFF`) and dark (`#0D1117`) canvas using transparent SVG backgrounds and restrained `1px` rules.
- **Balanced engineering positioning:** Full-stack MERN engineering (`MongoDB`, `Express`, `React`, `Node.js`) and creative frontend development share clear, complementary weight.
- **Restrained project compositions:** Featured work uses three distinct borderless compositions (`Portfolio`, `DAE2UNI Pathway`, `Farewell Seat System`) grounded in sculptural geometric motifs rather than boxes-and-arrows flowcharts.
- **Singular monogram restraint:** The `AS` monogram opens the masthead and closes the colophon without repeating inside middle sections.
- **Native Markdown breathing room:** Capabilities, Interactive Portrait Showcase, Archive, Engineering Approach, and Education use clean Markdown typography so graphics and readable text alternate naturally across desktop and mobile.
- **Responsive legibility:** All SVGs use a `920px` coordinate width with strong display type (`78px to 196px`) and readable labels (`>= 16px`) so mobile views remain crisp without overflow.
- **Zero em dashes:** Avoid em dashes (Unicode U+2014) and decorative long dashes anywhere in headings, labels, SVG text, or copy.

---

## 2. Asset Structure

Ten total SVG files (5 light/dark pairs) with matched `viewBox` and `width`/`height` dimensions:

```text
abdul-saboor-dev/
├── README.md
├── assets/
│   ├── identity/
│   │   ├── masthead-light.svg / masthead-dark.svg     # 920x272 transparent masthead
│   │   └── closing-light.svg / closing-dark.svg       # 920x172 transparent colophon
│   └── projects/
│       ├── portfolio-light.svg / portfolio-dark.svg   # 920x204 11-glyph dial motif
│       ├── dae2uni-light.svg / dae2uni-dark.svg       # 920x204 ascending pathway motif
│       └── farewell-light.svg / farewell-dark.svg     # 920x204 dot-matrix seat motif
└── docs/
    └── PROFILE-DESIGN.md
```

---

## 3. Color Palette

Core tokens follow `Portfolio/src/styles/global.css`, calibrated for GitHub's native light (`#FFFFFF`) and dark (`#0D1117`) pages:

| Token | Light Mode | Dark Mode | Role |
| --- | --- | --- | --- |
| Page Canvas | `transparent` (`#FFFFFF`) | `transparent` (`#0D1117`) | Masthead and closing colophon |
| Editorial Sheet | `#F5F5F2` | `#161614` | Portfolio plate surface |
| Ink | `#101010` | `#F5F5F2` | League Gothic titles and AS monogram |
| Primary Text | `#1F2328` | `#F0F6FC` | Primary labels and headings |
| Secondary Text | `#636C76` | `#9198A1` | Eyebrows and supporting metadata |
| Rule / Hairline | `#D8DEE4` / `#E6E9ED` | `#30363D` / `#21262D` | 1px horizontal rules |

Selective project-specific tones appear on `DAE2UNI Pathway` (`#EEF3F9` / `#121A28` with `#0284C7` / `#38BDF8` cyan and `#D97706` / `#F59E0B` amber) and `Farewell Seat System` (`#EEF4F3` / `#111D1B` with `#0F766E` / `#2DD4BF` teal).

---

## 4. Typography & Monogram

- **Display Titles:** `League Gothic Regular` by The League of Moveable Type (SIL Open Font License 1.1).
- **Labels & Metadata:** `Archivo` weights 400, 500, and 600 by Omnibus-Type (SIL Open Font License 1.1).
- **Vector Outlines:** All SVG typography is pre-converted to `<path>` geometry so glyphs render identically across GitHub's Camo proxy without external font requests or redistributing font binaries. Under SIL OFL 1.1, derived document/vector artwork created using the fonts is exempt from font-software redistribution restrictions.
- **AS Monogram:** Geometry matches `Portfolio/src/identity/asMonogram.js`, using `#FFFFFF` (light) and `#0D1117` (dark) knock-out strokes around `S` so transparent masthead and closing plates blend seamlessly into GitHub.

---

## 5. Theme-Aware Rendering & GitHub Constraints

All SVG pairs render through GitHub's `<picture>` element:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/identity/masthead-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/identity/masthead-light.svg" />
  <img src="./assets/identity/masthead-light.svg" alt="Descriptive alt text" width="100%" />
</picture>
```

- `README.md` omits inline `<svg>`, `<script>`, `<style>`, `<iframe>`, `style="..."`, and CSS positioning.
- SVG files contain zero `<script>`, `<foreignObject>`, or remote resource URLs.
- Masthead CSS `@keyframes` respect `@media (prefers-reduced-motion: reduce)` and remain readable at frame zero (`opacity >= 0.90`).

---

## 6. Maintenance & Verification Checklist

1. Edit `README.md` directly for capabilities, project descriptions, education, or archive updates; keep descriptions concise and never expose private Sanity Studio or administrative URLs.
2. Keep `-light.svg` and `-dark.svg` pairs identical in `viewBox` and dimensions.
3. Validate SVG XML cleanly and ensure zero `NaN`, `<script>`, or `<foreignObject>` tags.
4. Preview light and dark views across desktop (`1280px`), tablet (`768px`), and mobile (`375px`) widths with zero horizontal overflow.
5. Verify every `https://` and `mailto:` link resolves and confirm zero em dashes (U+2014) appear in copy.
