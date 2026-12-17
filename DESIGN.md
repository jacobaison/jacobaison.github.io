---
version: alpha
name: Jacob-Aison-portfolio
description: A restrained, editorial portfolio for a U.S. attorney working in legal technology. Warm paper backgrounds, deep navy bands ({colors.band}) for the hero, numbers and contact sections, a Newsreader serif for headings and a Public Sans body. Thin rules, square-cornered buttons, and cards marked by a single 3px navy edge. Light and dark schemes follow the system setting. Values are taken from styles.css, which stays the source of truth.

colors:
  bg: "#fbfaf7"
  bg-alt: "#f3f0e9"
  surface: "#ffffff"
  text: "#1a1d22"
  muted: "#535862"
  rule: "#dcd6ca"
  accent: "#1d4470"
  accent-soft: "#e6ecf3"
  band: "#14304f"
  band-text: "#f4f2ec"
  band-muted: "#bccbe0"
  band-rule: "rgba(244, 242, 236, 0.18)"
  dark-bg: "#0f1318"
  dark-bg-alt: "#141920"
  dark-surface: "#171d25"
  dark-text: "#e9e6df"
  dark-muted: "#a8adb6"
  dark-rule: "#2c333d"
  dark-accent: "#9fc2ea"
  dark-accent-soft: "#1b2635"
  dark-band: "#15233a"
  dark-band-text: "#ece9e2"
  dark-band-muted: "#a9bad1"
  dark-band-rule: "rgba(236, 233, 226, 0.14)"

typography:
  hero-display:
    fontFamily: Newsreader
    fontSize: clamp(2.75rem, 9vw, 5.5rem)
    fontWeight: 500
    lineHeight: 1.02
    letterSpacing: -0.015em
  lede:
    fontFamily: Newsreader
    fontSize: clamp(1.5rem, 4vw, 2.25rem)
    fontWeight: 500
  section-heading:
    fontFamily: Newsreader
    fontSize: clamp(2rem, 5vw, 3rem)
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.01em
  case-heading:
    fontFamily: Newsreader
    fontSize: clamp(1.75rem, 4.5vw, 2.625rem)
    fontWeight: 500
    letterSpacing: -0.01em
  card-heading:
    fontFamily: Newsreader
    fontSize: 1.5rem
    fontWeight: 500
  stat-figure:
    fontFamily: Newsreader
    fontSize: clamp(2.25rem, 7vw, 4rem)
    letterSpacing: -0.02em
  intro:
    fontFamily: Public Sans
    fontSize: clamp(1.25rem, 2.6vw, 1.5rem)
  body:
    fontFamily: Public Sans
    fontSize: 1.0625rem
    fontWeight: 400
    lineHeight: 1.65
  body-small:
    fontFamily: Public Sans
    fontSize: 0.9375rem
  eyebrow:
    fontFamily: Public Sans
    fontSize: 0.8125rem
    fontWeight: 600
    letterSpacing: 0.14em
    textTransform: uppercase
  label:
    fontFamily: Public Sans
    fontSize: 0.75rem
    fontWeight: 600
    letterSpacing: 0.12em
    textTransform: uppercase
  button:
    fontFamily: Public Sans
    fontSize: 0.9375rem
    fontWeight: 600

rounded:
  button: 2px
  card: 6px
  step: 50%

spacing:
  gutter: 1.25rem (2rem from 48rem up)
  section: clamp(4rem, 10vw, 8rem)
  container: 72rem
  measure: 60ch to 64ch for body copy

components:
  button-outline-on-band:
    backgroundColor: "transparent"
    textColor: "{colors.band-text}"
    border: "1px solid {colors.band-muted}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    padding: "0.8rem 1.25rem"
  button-solid-on-band:
    backgroundColor: "{colors.band-text}"
    textColor: "{colors.band}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    padding: "0.8rem 1.25rem"
  pillar-card:
    backgroundColor: "{colors.surface}"
    border: "1px solid {colors.rule}, top 3px solid {colors.accent}"
    rounded: "0 0 {rounded.card} {rounded.card}"
    padding: "2rem 1.75rem 2.25rem"
  matter-card:
    backgroundColor: "{colors.surface}"
    border: "1px solid {colors.rule}, left 3px solid {colors.accent}"
    rounded: "0 {rounded.card} {rounded.card} 0"
    padding: "1.75rem 1.75rem 2rem"
  project-card:
    backgroundColor: "{colors.surface}"
    border: "1px solid {colors.rule}"
    rounded: "{rounded.card}"
    padding: "1.5rem 1.5rem 1.75rem"
  case-meta:
    backgroundColor: "{colors.accent-soft}"
    rounded: "{rounded.card}"
    padding: "1.5rem"
  principle-quote:
    backgroundColor: "{colors.band}"
    textColor: "{colors.band-text}"
    rounded: "{rounded.card}"
---

## Overview

The site should read like a well-set legal brief with a modern edge: calm, precise and credible. Warm off-white paper carries most sections. Deep navy bands mark the moments that matter (hero, the numbers, contact), so the page alternates between reading and emphasis. A serif carries authority in headings; a plain, highly legible sans carries everything else. Decoration is limited to thin rules, one soft light in the hero, and a single 3px navy edge on cards.

## Colors

### Light (default)
- Paper `{colors.bg}` for the page, `{colors.bg-alt}` for alternating sections, white `{colors.surface}` for cards.
- Ink `{colors.text}`, secondary text `{colors.muted}`, hairlines `{colors.rule}`.
- One accent, navy `{colors.accent}`, used for links, section numbers, card edges, list markers and focus rings. `{colors.accent-soft}` tints side panels.

### Navy bands
- Background `{colors.band}`, text `{colors.band-text}`, secondary text and outlines `{colors.band-muted}`, rules `{colors.band-rule}`.
- The site header is always a navy band.

### Dark scheme
Follows `prefers-color-scheme: dark` with the `dark-*` values above. The accent lightens to `{colors.dark-accent}` so it stays readable.

## Typography

### Font family
- Newsreader (500 regular, 400 italic), self-hosted from `fonts/`, for headings, the lede, stat figures, section numbers and pull quotes. Fallbacks: Iowan Old Style, Palatino, Georgia, serif.
- Public Sans (400, 600), self-hosted, for body, navigation, buttons and labels. Fallbacks: system-ui stack.

### Principles
- Headings are weight 500 with slight negative tracking and balanced wrapping. Never bold a serif heading.
- Small uppercase labels (eyebrow, label) use 600 weight and wide tracking (0.12em to 0.14em). Keep them short.
- Body copy stays at 1.0625rem with 1.65 line height and a 60ch to 64ch measure.
- Fluid sizes use `clamp()`; keep that approach for new display text.

## Layout

- Centered container, 72rem max, with a 1.25rem gutter (2rem from 48rem).
- Sections are separated by generous vertical space (`clamp(4rem, 10vw, 8rem)`) and alternate between `{colors.bg}`, `{colors.bg-alt}` and navy bands.
- Each section opens with a head: a serif section number in the accent color, the heading, and a 1px rule beneath.
- The hero is a two-column grid from 60rem (copy plus a 19rem "at a glance" panel), one column below.

## Elevation & Depth

- Flat by default. Cards gain the single soft shadow (`0 1px 2px` plus `0 8px 24px`, low opacity) and lift 2px to 3px only on hover.
- The header gains a shadow once the page scrolls.
- The hero uses two faint radial gradients for light from the upper right; no other gradients.

## Shapes

- Buttons: 2px corners, nearly square. Cards and panels: 6px.
- Accent-edged cards drop the radius on the edged side (pillars: top; matters: left).
- Process steps use circular outlined numbers joined by a thin vertical rule.

## Components

- Buttons on navy: outlined by default, one solid (paper on navy) for the primary action. Hover brightens the border and lifts 1px.
- Navigation links: muted on navy, with an underline that scales in for the current section; the Contact link is an outlined button.
- Pillar cards (what I do), matter cards (practice), project cards (experience) and the case-meta panel are defined in the front matter.
- Case studies pair prose blocks with a tinted meta panel, a numbered flow, a navy pull quote and bordered screenshots with small captions.

## Do's and Don'ts

### Do
- Use the existing CSS custom properties; add a new token before adding a raw color.
- Keep one accent color and one serif/sans pairing.
- Keep focus outlines visible (3px accent, paper-colored on navy).
- Respect `prefers-reduced-motion`: motion classes only apply when it is not set.
- Take all copy from CONTENT.md.

### Don't
- Don't use em dashes anywhere on the site.
- Don't add photos, testimonials, client names, logos or claims that are not in CONTENT.md.
- Don't introduce bright brand colors, gradients beyond the hero light, pill buttons or heavy shadows.
- Don't load fonts from a CDN; fonts stay self-hosted.

## Responsive Behavior

- Breakpoints in use: 23rem (smallest phones), 36rem, 48rem (gutter), 56rem (most multi-column layouts), 60rem (hero grid).
- Below 56rem, grids collapse to one column and the wide nav links hide, leaving Contact.
- Images are WebP, bordered, and scale to their column.

## Known Gaps

- This file describes the current site; styles.css wins if they ever differ. Update both together.
