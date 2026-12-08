---
version: alpha
name: NeoXam
description: The look of neoxam.com on 1600×900 slides. Tokens live in neoxam.css, a light and a dark value in one.
colors:
  surface: "#FFFFFF"
  surface-dark: "#000000"
  ink: "#22211F"
  muted: "#6D6C6C"
  muted-dark: "#BFBEBB"
  rule: "#DCDCDC"
  rule-dark: "#2A2A2A"
  teal: "#0ED8B8"
  teal-on-light: "#079A86"
  gold: "#FFD910"
  gold-on-light: "#A46904"
  purple: "#C28FE0"
  purple-on-light: "#8945AB"
typography:
  display: { fontFamily: Mona Sans, fontWeight: 600, letterSpacing: -0.02em }
  body: { fontFamily: Inter, fontSize: 20px, lineHeight: 1.5 }
  code: { fontFamily: ui-monospace, fontSize: 20px, lineHeight: 1.5 }
rounded: { xs: 6px, s: 10px, m: 16px }
spacing: { margin: 100px, gutter: 30px, header: 132px, footer: 81px }
---

# NeoXam design

## Overview

Exact, calm, lit from inside. Five ideas carry it.

- **Rails** · Two hairlines run down the slide, two cross it. Content sits in the cells they make, like a ledger.
- **Chevron** · The logo's chevron is the only shape: art, bullets and arrows are cut from it. It points right or down.
- **Two-tone titles** · One short sentence, its key words in the accent.
- **Light, not paint** · Colour comes as one word, one line or pale art. No large flat area of colour.
- **Two schemes** · Every slide has a light and a dark face. `##.inverse` gives one slide the other.

## Colors

- **One accent per slide** · Teal, gold or purple, for words, numerals, marks and art alike. A chapter gives its slides one, in turn.
- **On light** · The accent takes its deep shade, which reads on white.
- **Neutrals** · Ink or white for text, muted for body beside a title, one rule colour for every line.
- **Red** · `#C8372D` on light, `#FF7A6B` on dark: the cross of a list, nothing else.

## Typography

- **Display** · Mona Sans 600, optical size 20, for titles and numerals.
- **Body** · Inter 400 at 20px. A column that holds too much shrinks alone, down to 13px.
- **Scale** · 16, 20, 25, 31, 39, 49, 76, 95, 119px: each step 1.25 times the last.
- **Case** · Sentence case; only table heads are uppercase.

## Layout

- **Frame** · Rails 100px in, a rule under a 132px header, a rule over an 81px footer. The same on every slide.
- **Cells** · Columns and cards end on the frame and share their rules: one line, never two.
- **Top left** · Content starts at the top of its cell. Titles, numbers and logo never move between slides.
- **Density** · One idea per slide.

## Shapes

- **Lines** · 1px, square corners on cells. Radii only on chips and small frames.
- **Icons** · Lucide, outlined, in the accent or in a 1px ring.
- **Art** · One grey chevron drawing, used as a mask over the accent: full on dark, lighter on light, ending on the rails.

## Do's and Don'ts

- **Do** · Colour one group of words per title.
- **Do** · Let the content pick the layout.
- **Don't** · Mix accents on one slide, except across three columns.
- **Don't** · Set body text in the accent.
- **Don't** · Add shadows, a second typeface or a border around an image.
