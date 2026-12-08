---
version: alpha
name: Blank
description: No brand on 1600×900 slides, in black, white and greys. Tokens live in blank.css, a light and a dark value in one.
colors:
  surface: "#FFFFFF"
  surface-dark: "#000000"
  text: "#212121"
  text-dark: "#FFFFFF"
  muted: "#6C6C6C"
  muted-dark: "#BEBEBE"
  rule: "#DCDCDC"
  rule-dark: "#2A2A2A"
typography:
  display: { fontFamily: system-ui, fontWeight: 600 }
  body: { fontFamily: system-ui, fontSize: 20px, lineHeight: 1.5 }
  code: { fontFamily: ui-monospace, fontSize: 20px, lineHeight: 1.5 }
rounded: { xs: 6px, s: 10px, m: 16px }
spacing: { margin: 100px, gutter: 30px, header: 132px, footer: 81px }
---

# Blank design

## Overview

Plain, exact, nobody's. Five ideas carry it.

- **Rails** · Two hairlines run down the slide, two cross it. Content sits in the cells they make, like a ledger.
- **No hue** · Black, white and greys. Contrast does the work a colour would.
- **Two-tone titles** · One short sentence, its key words in the text colour, the rest in grey.
- **Nothing to load** · The system's typeface, a logo drawn in CSS, no art, no file but the stylesheet and the icon.
- **Two schemes** · Every slide has a light and a dark face. `##.inverse` gives one slide the other.

## Colors

- **Accent** · The text colour, for marked words, numerals, marks and the progress line.
- **Neutrals** · Text for titles and bold, muted for running text, one rule colour for every line.
- **Red** · `#C8372D` on light, `#FF7A6B` on dark: the cross of a list, nothing else.
- **Voices** · One. `.primary`, `.secondary` and `.tertiary` change nothing.

## Typography

- **Face** · `system-ui` at 600 for titles and numerals, at 400 for text. No tracking on titles.
- **Body** · 20px. A column that holds too much shrinks alone, down to 13px.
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
- **Marks** · A dot for a bullet and for a date, an open angle for an arrow, drawn like the icons.

## Do's and Don'ts

- **Do** · Mark one group of words per title.
- **Do** · Let the content pick the layout.
- **Don't** · Set body text in the accent.
- **Don't** · Add a colour, a shadow, a second typeface or a border around an image.
