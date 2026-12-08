# Markdown in, **slides** out.

##.agenda Agenda

# Pages

Headings cut a markdown file into slides

## A deck is a file

### Headings _cut_ the slides

A deck is one markdown file beside `index.html`. Serve the folder with any static server: `index.html` opens `index.md`, `index.html?name` opens `name.md`. A deck with images has its own folder: `name/name.md` and `name/img/`.

- `# Title` is a page: the cover, a chapter or the closing
- `## Title` opens a slide; the blocks under it are its content
- `### Title` names a block; two or more make columns
- `##.agenda` lists the chapters, each one a link

_Plain markdown; a block opening on a tag is HTML, kept as is._

## Five pages

A `#` heading is a page of its own. Its place in the file says which.

| Page | Written | Shows |
| --- | --- | --- |
| Cover | The first `#` | The logo, the title and its subtitle |
| Chapter | A `#` in between | One tab per chapter, each a link, and its rank, as in 02 / 05 |
| Statement | A chapter without a subtitle | The title alone, in big letters |
| Image | `# ![](file)` or `# <svg>` | The image or the HTML, filling the slide; not a chapter |
| Closing | The last `#` | The title in the middle |

_A paragraph under a `#` title is its subtitle. A theme with several accents gives each chapter one, in turn._

# <svg>
<pattern id="stripes-page" width="48" height="48" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="24" height="48" fill="currentColor" stroke="none" opacity=".12"/></pattern>
<rect width="100%" height="100%" fill="url(#stripes-page)" stroke="none"/>
</svg>

# Slides

The blocks of a slide pick its layout: nothing to position

## One column

### Text alone _stacks_

A `###` opening the body stands beside the text, on a panel. Without it the text takes the width.

- One idea per slide
- Text is 20px; a column that holds too much shrinks its own, down to 13px
- A body that still overflows shrinks whole

_An italic paragraph closing a slide is its footnote._

## Two columns

### Don't

- :x: Position blocks with HTML
- :x: Put two ideas on one slide
- :x: Draw the layout by hand

### Do

- :check: Let the content pick the layout
- :check: One idea per slide
- :check: A class only for an exception

_Two `###`: halves, the first on a panel unless `##.notint`. A paragraph beside a list takes a third, two thirds with `##.c66`._

## Three columns

### Text

Titles, paragraphs, lists and quotes. Text alone makes columns, one per `###`.

### Visuals

Code, images, tables, cards and diagrams. A visual puts the text beside it.

### Footnote

An italic paragraph closing the slide. It sits in the footer, whatever the layout.

_Three `###` or more: one column each, sharing the width._

## Text and visual

### Visuals go _right_

Text beside a visual takes a third of the width, the visual the rest. `##.c66` gives the text two thirds.

A visual written before the text goes left. Two visuals stack on a rule. A table wants the width: it stacks.

```md this slide
## Text and visual

### Visuals go _right_

Text beside a visual takes a third of the width.

![A visual](img/photo.png)
```

# Blocks

Text, lists, icons and visuals: what a slide holds

## Text

### Marks and _links_

Marks work in titles, paragraphs, lists, cards and tables.

- **Bold**, _italic_ and `code` work inline
- Italic or bold words in a title take the accent
- [A link](#2) to `#2` goes to slide 2
- [A link](#Keys) to `#Keys` goes to the slide of that title, wherever it moves

> A paragraph opening on `>` is a quote.

## Lists

### Bullets

- A dash makes a bullet
- :check: `:name:` opens an item on an icon

### Ranks

1. A number makes a rank
2. Ranks count in two digits

### Checks

- [x] `- [x]` is done
- [ ] `- [ ]` is not

## Icons

### :check: Marks

- :check: `check`
- :x: `x`
- :circle-user: `circle-user`
- :messages-square: `messages-square`
- :star: `star`
- :clock: `clock`
- :globe: `globe`
- :shield: `shield`

### :package: Systems

- :package: `package`
- :server: `server`
- :database: `database`
- :archive: `archive`
- :sliders-vertical: `sliders-vertical`
- :refresh-cw: `refresh-cw`
- :maximize: `maximize`
- :shapes: `shapes`

### :git-branch: Tools

- :git-branch: `git-branch`
- :terminal: `terminal`
- :ticket: `ticket`
- :layout-grid: `layout-grid`
- :code: `code`
- :rocket: `rocket`
- :chevron-left: `chevron-left`
- :chevron-right: `chevron-right`

_`:name:` opens a list item, a card title or a `###` title on an icon. Any icon of [Lucide](https://lucide.dev/icons) works, by its name there, fetched from the network._

## Code

:code:

### Highlighted and _numbered_

Code is highlighted for its language and numbered. The words after the language are the caption. Without network, code stays plain text.

The icon over this title is `:code:` alone on a line.

```md steps.md
1. :package: **Build**
   The sources become one package.
2. :server: **Provision**   # any Lucide icon
   A server that runs on its own.
```

```sh
python3 -m http.server   # any static server
```

## Image

<svg viewBox="0 0 160 90">
<pattern id="stripes" width="8" height="8" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="4" height="8" fill="currentColor" stroke="none" opacity=".12"/></pattern>
<rect width="160" height="90" fill="url(#stripes)" stroke="none"/>
</svg>

### Images fit their cell

`![](file)` is an image: it keeps its ratio and fills its cell, edge to edge. Its path starts from the deck's folder.

A file named `-light` or `-dark` gives way to its twin on a slide of the other scheme.

An `<svg>` written in the file, without a blank line inside, is drawn in place, as this one is.

The drawing comes first in the file, so it stands left.

## Table

Rows of cells between pipes, under a head and a line of dashes. This one lists the blocks.

| Block | Opens on | Is |
| --- | --- | --- |
| Title | `###` | Text |
| List | `-`, `1.` or `- [x]` | Text |
| Quote | `>` | Text |
| Icon | `:name:` alone | Text |
| Code | A fence and a language | A visual |
| Image | `![](file)` or `<svg>` | A visual |
| Table | A pipe | A visual |
| Cards | A list of lone bold titles | A visual |
| HTML | A tag, up to its closing tag | A visual |

_The first column of a table is bold._

## Cards

1. :package: **Steps**
   An ordered list of cards. A card is a list item opening on a lone bold title.
   _An italic line is a label._
2. :sliders-vertical: **Icons**
   `:name:` before the title, any of Lucide's.
3. :refresh-cw: **Chevrons**
   One joins each step to the next.

- :server: **Boxes**
  An unordered list of cards: up to four per row, then they wrap.
- :database: **Stacked**
  Two card lists on one slide share its height.

## Text and steps

### Steps beside text

Steps beside text run top to bottom, a chevron from each to the next.

With an icon, a step shows it on the right.

1. **Write**
   Plain markdown, one file per deck.
2. **Serve**
   Any static server; the page fetches the file.
3. **Present**
   Arrows, space, Home and End.

## Paths

1. :code: **Text**
   Headings, paragraphs and lists.
2. :shapes: **Visuals**
   Code, images, tables and cards.
3. :layout-grid: **Layout**
   Picked from the blocks of the slide.
4. :maximize: **Fit**
   20px, less when the slide holds too much.
5. :chevron-right: **Screen**
   One slide, every slide, or the source.
6. :archive: **File**
   Saved as .md, .html or .pdf.

1 → 3 → 4 → 5
2 → 3 → 4 → 6

_One path per line between the items' numbers: columns, rows and spans follow. A dash item takes a name, as in `- git **Git**`._

# Classes

A class only for an exception

## Every class

A class follows the hashes, as in `##.inverse Title`. Classes chain, as in `##.timeline.inverse`.

| Class | On | Does |
| --- | --- | --- |
| `agenda` | `##` | Lists the chapters |
| `timeline` | `##` | Turns steps into a timeline |
| `inverse` | `#` `##` | The other scheme: dark in a light deck, light in a dark one |
| `primary` `secondary` `tertiary` | `#` `##` `###` | The first, second or third accent of a theme that has several; all inside follows |
| `c33` `c66` | `##` | A third or two thirds for the first of two columns |
| `notint` | `##` | No panel under the first column |

##.timeline Timeline

1. **Write**
   A markdown file, one heading for each slide.
2. **Edit**
   The source opens beside the slide and redraws it.
3. **Present**
   Full screen, the arrows move on.
4. **Save**
   The markdown, one page or a PDF.

_`##.timeline` turns steps into a timeline._

## Voices

### Primary

A theme's first accent leads. A deck without chapters speaks in it from cover to closing.

### Secondary

The second accent. `##.secondary` tunes a slide to it, `###.secondary` one column.

### Tertiary

The third accent. All that takes the accent follows: title words, numerals and marks.

_A theme with several accents gives each chapter a voice, in turn; a slide that names its own keeps it. The blank theme has one: its voices look alike._

##.inverse Schemes

### The other _scheme_

Every slide has a light and a dark face. A deck opens in the system's scheme.

- `##.inverse` gives one slide the other scheme, as here
- `d` flips every slide, as `.inverse` in the URL does
- `.dark` and `.light` in the URL force one scheme on all

## Free form

<div class="sizes">
  <style>
    .sizes { flex: 1; display: flex; align-items: flex-end; justify-content: space-between; margin-bottom: 205px; font-size: var(--t-s); }
    .sizes b { display: block; margin-bottom: 18px; font: 600 1em/1 var(--display); color: var(--text); }
    .sizes div:last-child b { color: var(--accent); }
  </style>
  <div><b style="font-size: var(--t-xs)">Aa</b>16</div>
  <div><b style="font-size: var(--t-s)">Aa</b>20</div>
  <div><b style="font-size: var(--t-m)">Aa</b>25</div>
  <div><b style="font-size: var(--t-l)">Aa</b>31</div>
  <div><b style="font-size: var(--t-xl)">Aa</b>39</div>
  <div><b style="font-size: var(--t-2xl)">Aa</b>49</div>
  <div><b style="font-size: var(--t-4xl)">Aa</b>76</div>
  <div><b style="font-size: var(--t-5xl)">Aa</b>95</div>
  <div><b style="font-size: var(--t-6xl)">Aa</b>119</div>
</div>

_A block opening on a tag is HTML, with the theme's fonts, colours and sizes: here its nine text sizes. A `#` of HTML fills the slide, as in `# <iframe src="…"></iframe>`._

# Present

Keys, links, a source to edit and three ways to save

## Keys

Every view is a link: the URL keeps the slide, the view and the scheme.

| Key | Does | In the URL |
| --- | --- | --- |
| `←` `→` | Previous slide, next slide; space, Page Up, Page Down, Home and End too | `#12` |
| `o` | Every slide at once: arrows and space move in the grid, Enter or a click opens | `#12.overview` |
| `s` | The source beside the slide | `#12.source` |
| `d` | The other scheme on every slide | `#12.inverse` |
| `Esc` | Back to the slide alone | |
| `f` | Full screen; `Ctrl` `Enter` too | |
| `?` | The keys, shown once on a first visit | |
| `Ctrl` `S` | Saves the deck; `Ctrl` `C` copies its markdown | |

_`Ctrl` is `Cmd` on a Mac. Four buttons show when the pointer nears the bottom left corner. The line on the footer rule shows how far into the deck a slide is._

## Edit and save

### The source is _live_

`s` opens the deck's markdown beside the slide. Typing redraws the slides and the slide follows the caret.

The draft stays in this browser until the file changes. A dot by a slide's number marks each slide it changed; `Ctrl` `S`, or a click on the dot, saves the draft or drops it.

1. **.md**
   The markdown as edited, to put back beside `index.html`.
2. **.html**
   One page holding the deck, the theme, its fonts and its images. Icons and highlighting still come from the network.
3. **.pdf**
   A picture of each slide, drawn in the browser.

## Together

### One deck, one _channel_

Every page open on a deck shares it, all the time. Nothing to start and nobody to invite: the channel is the deck's address.

- The slide and the scheme follow whoever moved last
- Typing in the source redraws everyone's slides; the last text written wins
- A pointer over the slide shows on the others', and goes when it rests
- A `.md` file dropped on the page becomes the deck for all
- In the overview and beside the source you move alone; your slide becomes everyone's when you leave

_A relay passes the messages and keeps nothing: the first page to open a deck reads the file. A link to a slide opens there when nobody else is on the deck._

## On a phone

### Held _sideways_

A phone held upright turns the slide a quarter, so it fills the screen once the phone is on its side.

- A tap on the half the deck reads towards goes on
- A tap on the other half goes back
- A tap on a link follows it
- A swipe turns the page: left to go on, right to go back
- No overview and no source: the slide alone

# Thank you

Questions and next steps

_name@example.com_
