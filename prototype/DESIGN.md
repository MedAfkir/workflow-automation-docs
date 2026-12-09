---
name: workflow-manual
description: "The project manual for the workflow engine: a chapter that reads like a person explaining, in light and dark from one token set. Hue-195 tinted neutrals and one teal accent close to the app's palette, Source Serif 4 for every word, JetBrains Mono for code only, flat hairline surfaces with soft 8 to 12px corners, and an annotated YAML plate whose teal leaders join each line to its note."
colors:
  bg: "light-dark(oklch(0.975 0.006 195), oklch(0.165 0.006 195))"
  surface: "light-dark(oklch(0.995 0.002 195), oklch(0.205 0.007 195))"
  raised: "light-dark(oklch(0.945 0.010 195), oklch(0.245 0.008 195))"
  hover: "light-dark(oklch(0.930 0.012 195), oklch(0.275 0.010 195))"
  selected: "light-dark(oklch(0.935 0.034 195), oklch(0.305 0.045 195))"
  line: "light-dark(oklch(0.880 0.010 195), oklch(0.305 0.010 195))"
  line-strong: "light-dark(oklch(0.780 0.014 195), oklch(0.400 0.012 195))"
  fg: "light-dark(oklch(0.250 0.020 195), oklch(0.955 0.006 195))"
  fg-dim: "light-dark(oklch(0.400 0.020 195), oklch(0.790 0.011 195))"
  fg-mute: "light-dark(oklch(0.520 0.015 195), oklch(0.635 0.013 195))"
  accent: "light-dark(oklch(0.500 0.100 195), oklch(0.780 0.125 195))"
  accent-dim: "light-dark(oklch(0.640 0.090 195), oklch(0.560 0.100 195))"
  on-accent: "light-dark(oklch(0.990 0.003 195), oklch(0.165 0.006 195))"
typography:
  display:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "48px"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: "-0.025em"
  display-compact:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "38px"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "26px"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.015em"
  subhead:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "20px"
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: "-0.01em"
  lede:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "20px"
    fontWeight: 400
    lineHeight: 1.55
  title:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "19px"
    fontWeight: 700
    lineHeight: 1.3
  body:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.7
  panel-title:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "16px"
    fontWeight: 700
    lineHeight: 1.4
  cell:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  note:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.5
  ui:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "14.5px"
    fontWeight: 400
    lineHeight: 1.4
  group-title:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "15px"
    fontWeight: 700
    lineHeight: 1.5
  small:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "13.5px"
    fontWeight: 400
    lineHeight: 1.4
  code:
    fontFamily: "JetBrains Mono, ui-monospace, SF Mono, Menlo, monospace"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: "22px"
  code-small:
    fontFamily: "JetBrains Mono, ui-monospace, SF Mono, Menlo, monospace"
    fontSize: "12.5px"
    fontWeight: 400
    lineHeight: 1.5
  key:
    fontFamily: "JetBrains Mono, ui-monospace, SF Mono, Menlo, monospace"
    fontSize: "11px"
    fontWeight: 400
    lineHeight: 1
rounded:
  focus: "4px"
  inline: "5px"
  sm: "8px"
  md: "10px"
  lg: "12px"
  xl: "14px"
  full: "50%"
spacing:
  xxs: "4px"
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "20px"
  xl: "24px"
  section: "56px"
  gutter: "64px"
components:
  button:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.fg-dim}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "0 13px"
    height: "36px"
  button-hover:
    backgroundColor: "{colors.hover}"
    textColor: "{colors.fg}"
  icon-button:
    backgroundColor: "transparent"
    textColor: "{colors.fg-dim}"
    rounded: "{rounded.sm}"
    size: "34px"
  icon-button-hover:
    backgroundColor: "{colors.hover}"
    textColor: "{colors.fg}"
  feedback-choice:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.fg-dim}"
    typography: "{typography.ui}"
    rounded: "{rounded.md}"
    padding: "0 14px 0 11px"
    height: "36px"
  feedback-choice-pressed:
    backgroundColor: "{colors.selected}"
    textColor: "{colors.accent}"
  search-trigger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.fg-mute}"
    rounded: "{rounded.md}"
    padding: "0 8px 0 12px"
    height: "38px"
    width: "440px"
  chapter-link:
    backgroundColor: "transparent"
    textColor: "{colors.fg-dim}"
    typography: "{typography.ui}"
    padding: "6px 10px 6px 13px"
  chapter-link-current:
    backgroundColor: "transparent"
    textColor: "{colors.fg}"
    padding: "6px 10px 6px 12px"
  example-plate:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.fg}"
    typography: "{typography.code}"
    rounded: "{rounded.lg}"
    width: "820px"
  note-number:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.full}"
    size: "24px"
  inline-code:
    backgroundColor: "{colors.raised}"
    textColor: "{colors.fg}"
    rounded: "{rounded.inline}"
    padding: "2px 5px"
  kbd:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.fg-dim}"
    typography: "{typography.key}"
    rounded: "{rounded.inline}"
    padding: "3px 6px"
  menu:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.fg}"
    rounded: "{rounded.lg}"
    padding: "6px"
    width: "324px"
  toast:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    padding: "10px 16px"
  aside:
    backgroundColor: "transparent"
    textColor: "{colors.fg-dim}"
    rounded: "{rounded.md}"
    padding: "14px 18px 16px"
  aside-careful:
    backgroundColor: "{colors.raised}"
    textColor: "{colors.fg}"
    rounded: "{rounded.md}"
    padding: "14px 18px 16px"
  section-link:
    backgroundColor: "transparent"
    textColor: "{colors.fg-mute}"
    rounded: "{rounded.sm}"
    size: "28px"
---

# Design System: workflow-manual

## Overview

**Creative North Star: "The Annotated Chapter"**

The manual is a person explaining one thing at a time, with the code open beside them. Every word of chrome and prose, the sidebar and buttons included, is set in one serif, in sentence case, at reading size; machine text (code, file names, keys) is the only thing that turns mono. The signature is the annotated plate: the YAML on the left, numbered notes on the right, and a thin teal leader running from each line that matters to the note that explains it, so the reader sees the rule and the code together.

The palette is close to the web app's (cool neutrals tinted toward hue 195, one teal accent) but the look is the manual's own: it is not the app's instrument face, and it is not a stock docs theme. Both themes come from one token set, each token a `light-dark()` pair: a near-white ground with ink text and a deeper teal, and a near-black ground with light text and a brighter teal. Surfaces are flat, separated by hairlines and small tonal steps, with soft 8 to 12px corners and no shadows.

The page is a three-column reading layout (chapter sidebar, 720px article, "On this page" rail) whose rail is a compact list on one hairline: sections above the current one and still to come in quieter ink, the section being read in ink with its stretch of the hairline turned into a teal segment.

**Key Characteristics:**
- Light and dark from one token set, chosen by the stored preference or the system, with a masthead toggle.
- Source Serif 4 for every word of chrome and prose, in sentence case; JetBrains Mono for code, file names and keys only. There is no sans on the page.
- Hue-195 tinted neutrals and one teal accent, spent on a short list of places.
- The annotated YAML plate: code left, numbered notes right, joined by measured teal leaders.
- The "On this page" rail as a compact list on a hairline, the section being read marked by a teal segment.
- Flat: hairlines and tonal steps, 8 to 12px corners, no drop shadows.
- One inline SVG icon family at a 1.75 stroke, including face icons on the feedback choices.

## Colors

Cool, quiet neutrals tinted toward hue 195, and one teal that marks where you are and what belongs together. Every token is a `light-dark(light, dark)` pair in OKLCH; the frontmatter is normative for both values.

### Primary
- **Manual Teal** (`accent`): the current chapter's segment in the sidebar, the current section's segment in "On this page", the plate's leaders, dots and number chips, the focus ring, the pressed feedback choice, the Next direction mark, the caret and the masthead mark's end node. Deep teal on light (about #007475), bright teal on dark (about #2ed0d0).
- **Teal Edge** (`accent-dim`): the border of a pressed feedback choice and the inset ring of the selected search result. Never text.
- **On Teal** (`on-accent`): the numeral inside a teal number chip.

### Neutral
- **Ground** (`bg`): the page, the masthead, the sidebar, the sticky section strip, the phone drawer, and the inside of `kbd` and command fields.
- **Sheet** (`surface`): what sits on the ground: buttons, the search trigger, the example plate, menus, the MCP panel, the search dialog, the toast.
- **Tint** (`raised`): the inline code chip.
- **Hover** (`hover`): the background of every hovered button, icon button, feedback choice, menu item, search result and the GitHub link. Sidebar chapter links and "On this page" entries take no ground on hover; only their text turns `fg`.
- **Selected** (`selected`): a teal-tinted wash for the pressed feedback choice, the selected search result and text selection.
- **Hairline** (`line`): borders of buttons and fields, dividers, the masthead and sidebar edges, table row rules.
- **Strong Hairline** (`line-strong`): the border of floating panels (menu, MCP, search, toast), the table header rule, the plate's dashed divider, the hairline each sidebar part's chapters hang on, the "On this page" hairline, the scrollbar thumb.
- **Ink** (`fg`): headings, the lede, code, the current chapter and the current rail entry, hovered sidebar and rail links, menu labels.
- **Ink Dim** (`fg-dim`): body prose, table cells, notes, sidebar chapter links, pending rail entries, button labels.
- **Ink Mute** (`fg-mute`): placeholders, YAML keys, done rail entries, metadata, menu descriptions, the Previous mark.

The search dialog's backdrop is a fixed `oklch(0.2 0.01 195 / .55)` in both themes; the phone drawer's scrim is `bg` mixed 70% with transparent.

### Named Rules
**The Short List Rule.** Teal appears only on: the current chapter's segment in the sidebar, the current section's segment in "On this page", the plate's leaders and number chips, focus, the pressed feedback choice, the Next mark, and the brand mark's end node. A new use is added to this list before it ships.

**The One Hue Rule.** Every neutral is tinted toward hue 195 and the accent is hue 195; there is no #000, no #fff, no untinted grey and no second hue, syntax highlighting included.

**The Paired Token Rule.** A color is declared once, as a `light-dark()` pair on `:root`, and used through its variable. A component never branches on the theme; only the theme toggle's sun/moon swap reads `data-theme`.

**The Quiet Code Rule.** YAML is highlighted with the neutral steps only: keys in `fg-mute`, values in `fg`. The plate's color comes from its teal leaders, not from the code.

## Typography

**Reading Font:** Source Serif 4 (variable, 400 to 700, roman and italic, optical size 8 to 60 applied automatically, self-hosted woff2 split latin / latin-ext with the latin roman preloaded), falling back to Georgia, serif
**Code Font:** JetBrains Mono (variable, 100 to 800, self-hosted), falling back to ui-monospace, SF Mono, Menlo, monospace

**Character:** One serif carries everything a person reads, from the 48px title down to a 13.5px menu description, the masthead wordmark, sidebar, buttons, search and table included, so the manual reads in one person's voice. Its optical size does the scaling work: finer strokes at heading sizes, sturdier ones at 13.5px. Mono is reserved for what a machine reads; there is no sans role.

### Hierarchy
- **Display** (700, 48px, 1.05, -0.025em, balanced wrap): the chapter title, once per page, sharing its line with the page actions. 38px under 900px.
- **Headline** (700, 26px, 1.25, -0.015em, balanced wrap): section heads in the article; each is an entry in the rail. 56px above, 12px below.
- **Subhead** (700, 20px, 1.35, -0.01em, balanced wrap): sub-headings inside a section (`h3`), not in the rail. 40px above (20px right under a section head), 8px below.
- **Lede** (400, 20px, 1.55, `fg`): the opening paragraph, which states the rule. Capped at 30.6em (612px, the body's 36em at 17px), so the lede and the paragraph under it share a right edge. 19px under 900px.
- **Title** (700, 19px, 1.3): chapter names in the Previous / Next row.
- **Body** (400, 17px, 1.7, `fg-dim`): prose, capped at 36em, 20px between paragraphs. Lists and quotations keep the same measure and ink (see Components). Prose paragraphs, the plate's notes and the feedback reply wrap with `text-wrap: pretty`, so none ends on a lone word.
- **Panel title** (700, 16px, 1.4, `fg`): the MCP panel's heading and the feedback question.
- **Cell** (400, 16px, 1.5, `fg-dim`): table cells.
- **Note** (400, 15px, 1.5): the plate's notes (their heading 700 at 15px / 22px), the toast, search results, the feedback reply.
- **UI** (400, 14.5px, 1.4): sidebar chapter links, buttons, feedback choices, metadata, table column heads (700).
- **Group title** (700, 15px, 1.5, `fg`): sidebar part names, so they sit a step above their 14.5px chapters; the "On this page" heading takes the same weight and line at 13.5px. Sentence case, never uppercase.
- **Small** (400, 13.5px, 1.4): menu item descriptions, the result's chapter name, the search footer and the "On this page" entries (on a 1.45 line; 15px in the strip's open panel).
- **Code** (JetBrains Mono, 13px on a 22px line, ligatures off everywhere so `--`, `->` and `!=` show the characters a reader types): the plate's YAML; 12.5px under 900px. File names in the plate bar, the MCP command and code inside a note heading are 12.5px (500 in a note heading). Inline code is 0.84em on a `raised` chip, in prose and in table cells alike; long code (a URL, a full type name) breaks anywhere rather than push the page sideways, and each piece keeps its chip (`box-decoration-break: clone`).
- **Key** (JetBrains Mono, 11px): `kbd` keys (/, Esc, Up, Down, Enter).

The 24px number chips use the reading font at 13px / 700 with tabular figures (11px in the stacked plate's inline chips).

### Named Rules
**The Sentence Case Rule.** Every label, group title, button and heading is in sentence case in the reading font. There is no uppercase, no letter-spaced label and no mono label anywhere in the chrome.

**The Mono Is For Machines Rule.** Mono is used for code, property names, file names, commands and keys, and for nothing else: not navigation, not labels, not buttons.

**The Reading Measure Rule.** Paragraphs stop at 36em (612px at 17px) inside a 720px column; the lede stops at the same 612px (30.6em at 20px), and lists and asides at the same edge.

## Layout

A sticky 56px masthead over a three-column grid: a 264px chapter sidebar (sticky, scrolling on its own, hairline on the right), the article in a 720px column centered in the remaining space (padding 56px 64px 96px), and a 248px "On this page" rail (sticky, padding 56px 24px 40px 8px). Just above 1240px the rail gives up width before the article does: its column is `clamp(200px, 100% - 1032px, 248px)`, so the article keeps 640px and an example keeps its notes beside the code. The masthead's first column is also 264px so the wordmark sits over the sidebar; the search trigger (440px max) starts 56px into the middle column; the theme toggle and GitHub link sit on the right.

The article flows: title row (title and page actions, wrapping with 16px / 24px gaps, 28px below), lede, prose, the plate (32px above and below; a section head's 56px wins over it), a table, more sections, then the article end: feedback (72px above, hairline on top), metadata (edit link and updated date, 28px above, 40px below), and the Previous / Next pager (hairline on top, two equal columns; Next always takes the right one, so a first chapter, which has no Previous, still shows it on the right).

The plate breaks out of the column: it is up to 820px wide (`min(820px, 100cqi + 96px)`), centered on the 720px column through a negative margin, so it reaches about 50px past each side of the text.

Responsive behavior:
- **Under 1240px** the rail column drops. "On this page" becomes a sticky strip under the masthead on the ground color, full-bleed across the content column with a bottom hairline; its 46px row (the label "On this page" at 15px / 400 in `fg-mute`, a 2px by 18px `accent` segment, the current section name at 15px / 700, chevron) says what it is without opening it aligns to the 720px article, and opening it shows the same list under a hairline, at 15px with 7px vertical padding per entry. Scroll padding grows from masthead + 24px to masthead + 72px; the row and its entries take `scroll-margin-top: -72px` to cancel that, so focusing them never scrolls the page, and the open panel takes the 72px back as its own `scroll-padding-top`, so an entry it scrolls to shows whole. The open list closes when an entry is followed, on Escape (focus returns to the row), when focus moves outside it, and on a click outside it, as the page menu does.
- **Under 900px** the grid is one column. The sidebar becomes a drawer (`min(320px, 86vw)`, sliding from the left under the masthead over a scrim, its chapters ending above a bottom bar), opened by a menu button left of the mark, whose icon becomes a close icon while the drawer is open. On touch screens its chapter rows grow to 44px (12px vertical padding); with a mouse they stay 32px. While it is open the page behind does not scroll (`overflow:hidden` on the root, keeping the scrollbar gutter so nothing shifts) and scrolling inside the drawer never carries on to the page. Opening it focuses the current chapter and makes everything behind it inert except the menu button and the scrim, so Tab and Shift+Tab cycle through the menu button, the drawer's chapters and its bottom bar; Escape closes it from anywhere (unless the search dialog is open) and returns focus to the menu button, as does a tap on the scrim; opening search with `/` closes it first; widening the window past 900px closes it without moving focus. The masthead keeps only the menu button, the mark and search, which collapses to an icon button; both buttons keep their 34px look but take a 44px tap (a `::before` reaching 5px past them). The theme switch and the GitHub link move to the drawer's bottom bar: as tall as the masthead, `bg` with a top hairline, sliding with the drawer, holding two labelled 44px items ("Dark theme" or "Light theme" with the moon or sun, and "GitHub"), 14.5px `fg-dim`, their icons on the 24px line of the part titles. Hover grounds on icon buttons and bar items apply only on devices that can hover, so a tapped button never looks pressed. Content padding becomes 36px 20px 72px, the title 38px, the pager one column, menus anchor left at up to 400px, and the plate spans the full column.
- **When the notes would get less than 220px** (`NOTES_MIN`) beside an example's code, the example takes the `.stack` class and its notes go under the code behind a dashed top divider, the leaders disappear, and each annotated line gets an inline 18px teal number chip after it. The script measures each example on its own: the code's width is its longest line's character count times the mono character width plus the pre's side padding, so the decision is the same whichever layout the example is in, and a short example keeps its notes beside it on a narrower column than a long one. The stacked code scrolls sideways rather than wrapping, and the edge it runs past fades over 40px (a `mask-image`, set by `more-left` / `more-right` as it scrolls), like the sidebar's edges.
- **Under 420px** the feedback choices tighten their padding.
- **On touch screens** (`pointer: coarse`) the content's controls take a 44px tap without changing their look: a `::before` hit area on buttons and feedback choices (4px above and below), the example's and the MCP command's icon buttons (5px around), the MCP close button (7px around) and section links (8px around), and 10px of vertical padding, cancelled by a negative margin, on the metadata links.

Spacing runs on 4 / 8 / 12 / 16 / 20 / 24 inside components, with 56px before a section head and 64px article gutters.

## Elevation & Depth

Flat. Nothing on the page casts a shadow. Depth comes from two things: a sheet one tonal step off the ground (`surface` on `bg`), and a hairline, which turns from `line` to `line-strong` on anything that floats above the page (the page menu, the MCP panel, the search dialog, the toast). The search dialog alone dims the page behind it with a backdrop.

The one `box-shadow` in the build is not elevation: the selected search result carries a 1px inset ring in `accent-dim` (`inset 0 0 0 1px`) as a state outline.

### Named Rules
**The Flat Rule.** No drop shadow, blur or glow on any surface, in either theme. A floating panel is `surface` with a `line-strong` border and 12px corners, nothing more.

**The No Card Rule.** Groups of links (the pager, the rail, the sidebar, the plate's notes) are never boxed into cards. The bordered containers are the plate, the asides, menus and dialogs, each with a job.

## Shapes

Soft, consistent corners on a small scale: 4px for the focus ring, 5px for inline chips (`kbd`, inline code), 8px for anything that sits inside something else (search results, the GitHub link, icon buttons, menu items, the command field), 10px for standalone controls (buttons, the search trigger, feedback choices, the toast), 12px for containers (the plate, menus, the MCP panel), 14px for the search dialog. A split button joins two 10px buttons with square inner corners. Circles are reserved for meaning: the plate's number chips (24px), the leader dots (2.5px radius), and the three nodes of the mark.

Borders are 1px hairlines. The plate's divider between code and notes is dashed (`line-strong`), as is the stacked plate's divider between code and notes. Leaders are 1px teal lines, straight when the note sits level with its line and bent by a single 28px diagonal into the chip when the note was pushed down.

The masthead mark is drawn on a 24px grid with a 1.75 stroke: two hollow nodes on the left joined by S-curves to a filled teal node on the right (two tasks feeding a third), beside the wordmark "**workflow** manual" (700 / 400 in `fg-dim`). The favicon is the same drawing at a 1.9 stroke, switching ink and teal with the system color scheme.

## Components

### Buttons
Quiet, hairline, never teal.
- **Shape:** 10px corners, 36px tall, 16px icon and 8px gap before the label.
- **Default:** `surface` ground, `line` border, `fg-dim` label at 14.5px.
- **Hover / open:** `hover` ground, `fg` label, `line-strong` border, on hover-capable devices only, so a tap never leaves a button (or a feedback choice) looking half-selected; a menu toggle keeps the hover look while its menu is open.
- **Split:** Copy page and its chevron share one border, the chevron button padded 10px.
- **Icon button:** 34px square, 8px corners, no border, `fg-dim` icon, `hover` ground on hover (on hover-capable devices only). Used for the theme toggle, the drawer toggle, the plate's copy and the MCP copy.
- **Copy buttons** (`[data-copy-target]` copies the element it names; `[data-copy-code]`, in an example's bar, copies that example's own code): the toast names what was copied, taken from the button's label ("morning-issues.yaml copied", "Command copied"), and the button's copy icon turns into a check for 1.6s.

### Feedback choices
"Was this page helpful?" (16px / 700) followed by Yes, Partly and No, each with a face icon (smile, meh, frown) at 18px. Same shape as a button with 14px / 11px padding. Pressed: `selected` ground, `accent-dim` border, `accent` label and icon; at most one is pressed at a time (`aria-pressed`), and a second press on the pressed choice takes the answer back. The reply line under them (15px `fg-dim`, announced politely) has its line reserved (`min-height: 1.5em`), so answering moves nothing below it on wide screens. Partly and No ask a question in the reply ("What was missing?", "What were you looking for?") and add a "Tell me on GitHub" link: a new issue titled with the page title from the h1, whose body names the page and the verdict and asks the same question.

### Search
- **Trigger:** a 38px field-shaped button on `surface` with a hairline and 10px corners, a search icon, "Search the manual" in `fg-mute` and a `/` key. `line-strong` border on hover. Also opened with `/` or Ctrl/Cmd+K.
- **Dialog:** 600px max, 12vh from the top, `surface`, `line-strong` border, 14px corners. A 44px input at 17px, up to 8 results (title left, chapter in `fg-mute` right, 8px corners, `hover` on hover, `selected` plus the inset `accent-dim` ring when selected), and a footer naming the keys. Arrow keys move the selection, Enter opens it.

### Page menu and MCP panel
Anchored under the page actions, 6px below, right-aligned; left-aligned under 900px, and whenever a long title pushes the actions onto their own line (the script marks the title row `.wrapped`), so it opens toward the page instead of over the sidebar. The menu is 324px with 6px padding: rows of a 16px icon, a 15px / 700 label, an optional external-link mark and a 13.5px `fg-mute` description (pretty wrap, so no word is left alone on a line), separated into groups by hairlines; arrow keys move between items, Escape returns focus to the toggle. The MCP panel closes when focus moves elsewhere on the page (not when the window loses focus, so copying the command and switching to a terminal keeps it), on a click outside, and on Escape from anywhere, focus going back to the toggle when it was in the panel. The MCP panel is 400px with 18px padding, a 16px heading (28px clear of the close button on its right), `fg-dim` copy and a mono command field on `bg` with a copy icon button. The command wraps (`white-space: pre-wrap; overflow-wrap: anywhere`), so its end is visible before it is copied.

The page names its Markdown source once, in the head: `<link rel="alternate" type="text/markdown" href="…">`. Copy page fetches it, View as Markdown opens it, the prompts sent to ChatGPT and Claude point at it, and "Edit this page on GitHub" is built from it, so a new chapter changes one value and nothing else.

### Navigation
- **Chapter sidebar:** four parts, each a sentence-case group title (15px / 700, `fg`, 6px above its list) over a list of chapter links, in the same language as "On this page": each part's list is indented 10px and hangs on a 1px `line-strong` left hairline, so the hairline sits on the part title's left edge (24px, the brand mark's edge) and the chapter names start at 38px. Links are 14.5px / 1.4 in `fg-dim` with 6px 10px 6px 13px padding for 32px rows, no corners and no ground. Hover: `fg` text only. Current: `fg` at 700, its stretch of the hairline turned into a 2px `accent` segment (left padding 12px so the text does not move), `aria-current="page"`. Parts sit 26px apart, and the sidebar has 28px of padding at the top and 16px at the bottom. The sidebar scrolls on its own, never the page: when the current chapter would load outside it (or under a fade), it is scrolled a third of the way down, on load and when the phone drawer opens; its scroll position is kept for the tab in sessionStorage between pages. Where chapters are hidden above or below, that edge fades into `bg` (40px at the top, 48px at the bottom, sticky inside the scroller): transparent at its inner end and solid over its outer 30%, so a row at the edge reads as cut off, not greyed out like a read section. When an edge falls in the gap between two parts, its fade would lie over nothing, so it stretches (up to 104px, easing over 150ms) until the row before the gap sits at its half-drawn middle; nothing scrolls on its own to make the cue, and the fade never stretches over the current chapter. `scroll-padding` follows the fades, so a focused link stays clear of them.
- **"On this page" rail:** "On this page" (13.5px / 700, `fg`) over a compact list, 10px below. The first entry is "Overview", the lede and the first example, and links to the top of the page; the chapter title is not repeated. Each entry is a 13.5px / 1.45 link with 3px vertical and 13px left padding on a 1px `line-strong` left hairline, so the entries form one continuous line. Pending: `fg-dim`. Done: `fg-mute`; "done" means above the current entry, read or jumped past, not read. Current: `fg` at 700, its stretch of the hairline turned into a 2px `accent` segment (left padding 12px so the text does not move), `aria-current="location"`. Hover: `fg`. There is no "Back to top" link: "Overview" already leads there and stays in view. Both lists (the rail and the strip's) are built by the script from the article's `h2[id]` section heads, so they never drift from the page or from each other. A rail taller than the window scrolls on its own (never carrying on to the page), keeps the current entry a third of the way down when it changes, and fades its edges like the sidebar (40px at the top, 48px at the bottom). The current entry is the last section whose head has passed a line 30% down the window, never higher than 8px below the scroll padding, so a head a jump lands on always counts. Near the end of the page, where the last heads can no longer reach that line, the line slides down just far enough that the last head crosses it at the very bottom, so short closing sections each get a turn; a page that does not scroll keeps "Overview". A section the reader jumps to (an entry, a section link, a search result, the page's address) stays current until they scroll on with the wheel, touch or keys, or until its head leaves the window.
- **Pager:** two plain links under a hairline. A 14.5px direction mark with an arrow icon (Previous in `fg-mute`, Next in `accent`) over the chapter name as a Title; hovering underlines the name in `fg-mute`.
- **Masthead:** `bg` with a bottom hairline. GitHub link is an `fg-dim` icon plus repository name with an 8px-cornered hover. Under 900px the theme switch and GitHub link live in the drawer's bottom bar instead.

### Tables
Full width, collapsed, no outer border. Column heads 14.5px / 700 over a `line-strong` rule; rows separated by `line`; cells 16px / 1.5 in `fg-dim`. The first column is in `fg` (42% wide in a two-column table on desktop, its natural width otherwise) and in the reading font like the rest; code in any cell is the prose chip (`<code>`), and an empty-case cell (`td.none`) is italic in `fg-mute`. Code in a cell keeps its line while the table has room (`overflow-wrap: break-word`) and breaks anywhere only under 900px, so the table always fits the screen.

Under 640px, a table of three columns or more becomes one card per row: the head is visually hidden, each row is a block between `line` hairlines (`line-strong` above the first), its first cell is the card's title, and every other cell is a label / value line, the column's name in 14.5px upright `fg-mute` in a 7em column, 12px before the value. The script copies each column's name onto its cells (`data-label`) and states the table roles, since a table shown as blocks loses them in some browsers; the label's generated text is hidden from screen readers (`content: attr(data-label) / ""`), which get the column header instead.

### Lists and quotations
Lists written in the prose (those without a class; a component's own list, like the example's notes, keeps its rules) keep the paragraph's measure (36em) and `fg-dim` ink, 20px below like a paragraph. Markers hang in a 1.3em indent with .35em before the text, in `fg-mute`; numbers are 700 with tabular figures. Items are 8px apart, and a nested list starts 8px under its item. A quotation (`blockquote`: an error message, a line from a spec) is set in 20px behind a 1px `line-strong` hairline, capped at 34em, upright: italic is never used for emphasis blocks.

### Asides
Something a reader may skip (Note) or must not miss (Careful) sits in an aside: `<div class="aside" role="note" data-kind="note|careful">`, a label line, then one or more paragraphs. It is capped at 36em, with a 1px hairline frame, 10px corners and 14px 18px 16px padding, 4px above and 24px below. The label line is a 17px icon, 8px, then the word, in 15px / 700 `fg`; the paragraphs are 16px / 1.6, 8px apart.

- **Note:** an info icon in `fg-mute`, a `line` frame on the ground, text in `fg-dim`.
- **Careful:** for what can't be undone or reaches past the workflow (killing an execution, deleting a secret). A triangle icon in `fg`, a `line-strong` frame on the `raised` tint, text in `fg`. Inline code inside it sits on a `bg` chip, so the chip still shows on the tint. It is told apart by ink, tint and icon, never by a second hue.

### Section links
Each section head and sub-heading with an id (`.prose h2[id]`, `.prose h3[id]`) gets a link to itself beside it, not inside it, so the heading's accessible name stays its text: the script wraps the heading and its link in a `.section-head` that carries the heading's type and spacing, and sets the heading inline, with a word joiner before the link, so the link follows the last word and never wraps onto a line alone. The link is labelled "Copy a link to “<heading>”". It is the link icon at 18px in a 28px box with 8px corners (26px, 4px after the text, on a sub-heading), `fg-mute`, 6px after the heading. It is hidden until the heading is hovered or the link focused, and always shown on devices without hover; on hover-capable devices it takes the `hover` ground and `fg`. Following it moves to the section and also copies the section's address, with the toast "Link to this section copied".

### Toast
A one-line confirmation after a copy or a share that names what happened ("Page copied as Markdown", "Link to this section copied", "morning-issues.yaml copied"), bottom-center 24px from the edge: `surface`, `line-strong` border, 10px corners, 15px text. It sizes to its message (`width: max-content`, at most `100vw - 32px`), so a confirmation stays on one line on a phone. It fades in and rises 8px, and leaves after 2.2s.

### The annotated plate (signature)
A figure on `surface` with a hairline and 12px corners. Its bar (at least 42px, hairline below) names the file in 12.5px mono `fg-dim`; a long file name wraps and the bar grows with it and carries an icon button that copies the YAML. Below it, a two-column grid: the code (13px / 22px mono, 18px 20px 22px padding, keys `fg-mute`, values `fg`) and, behind a dashed `line-strong` divider, the notes. Each note is a 24px teal number chip and a 15px / 700 heading (code in it at 12.5px mono on a `raised` chip, which wraps with its chip cloned on each line, `box-decoration-break: clone`, instead of running out of the plate) over a 15px `fg-dim` sentence. Each heading starts with a visually hidden "Line N: ", so a screen reader, which gets no leaders, knows which line the note is about. A script places each note level with the line it explains and pushes it down past the note above with an 18px gap; a 1px teal leader starts at a 2.5px dot 10px after the line's end and runs to the chip, bending once with a 28px diagonal when the note was pushed down. It re-measures on resize and once the fonts load. When the notes would get less than 220px beside the code, the example stacks (see Layout); the stacked rules are `.stack …` selectors on the example.

A chapter holds as many examples as it needs: each is measured, stacked and given its leaders on its own, and its copy button copies its own code.

**The plain block** is an example without notes, for a command or a whole file: the same frame, bar and copy button, no notes column and no divider. Its code never wraps; it scrolls inside the frame, and the side that has more fades over 40px, at every width. Code inside a `pre` never wears the inline chip.

### Focus
Every focusable element shows a 2px `accent` outline at a 2px offset with 4px corners; inside the page menu (on a `hover` ground), the results list, the sidebar's chapter links, the "On this page" entries and the strip's row the outline is inset (-2px), so on the two hairline lists the ring's left side sits on the line instead of running beside it. A skip link ("Skip to the chapter") appears top-left on focus.

### Motion
State changes only. Colors, backgrounds and borders ease over 150ms; sidebar chapter links and "On this page" entries change text and hairline color over 200ms; the drawer and its bottom bar slide in and out over 300ms (they stay visible until the slide-out ends) while the scrim fades with them; the sidebar's edge fades appear and go over 200ms and stretch over 150ms; the strip's chevron turns over 200ms; the drawer, the chevron and the toast move on `cubic-bezier(.16, 1, .3, 1)`. Under `prefers-reduced-motion` every transition is cut to zero.

### Theme
The theme is set before first paint from the stored choice (`localStorage.theme`), else the system's `prefers-color-scheme`, and written to `data-theme`, which pins `color-scheme`. The masthead toggle shows a moon in light and a sun in dark, labels itself with the theme it will switch to, and stores the choice; with nothing stored the page follows system changes live. `theme-color` is set per scheme to the ground (#f2f8f8 light, #0b0f0f dark).

## Do's and Don'ts

### Do:
- **Do** ship every page in both themes from the paired tokens, with the masthead toggle and the stored-or-system default.
- **Do** keep the palette close to the web app's (hue-195 tinted neutrals, one teal) while keeping the manual's own look: reading type, soft corners, sentence case.
- **Do** set an annotated example side by side: YAML on the left, numbered notes on the right, joined by teal leaders, stacking with inline number chips only when the notes would get less than 220px beside that example's measured code.
- **Do** give the feedback choices their face icons (smile, meh, frown) beside Yes, Partly and No.
- **Do** set every word of chrome and prose in Source Serif 4, in sentence case, and keep prose at 17px / 1.7 within 36em.
- **Do** put code, property names, file names, commands and keys in JetBrains Mono, and highlight YAML with the neutral steps only.
- **Do** keep teal on its short list: the current chapter's segment in the sidebar, the current section's segment in "On this page", plate leaders and chips, focus, pressed feedback choice, Next, the mark's end node.
- **Do** separate with hairlines and one tonal step; float a panel as `surface` with a `line-strong` border.
- **Do** draw the "On this page" rail as a compact list on a hairline (done, current, pending), the current entry marked by a 2px teal segment, as a column above 1240px and a sticky strip below it.
- **Do** put a caution in a Careful aside and a skippable remark in a Note; tell them apart by ink, tint and icon.
- **Do** draw new icons inline in the one SVG family (24px grid, 1.75 stroke, round caps and joins).
- **Do** cut transitions to zero under `prefers-reduced-motion`.

### Don't:
- **Don't** copy the app's instrument look: no 11px uppercase mono labels, no letter-spaced region names, no dark-only page.
- **Don't** build the stock docs theme: white page, blue links, anonymous sidebar, card-boxed Previous / Next.
- **Don't** set the annotated example as one block with the notes below it while the notes would still get 220px beside the code; stack an example from its own measured code, never from a fixed viewport or container width.
- **Don't** add a drop shadow, blur or glow to any surface.
- **Don't** introduce a second hue, including in syntax highlighting.
- **Don't** set prose, navigation, labels or buttons in mono, code in the serif, or any chrome in a sans.
- **Don't** use #000, #fff or an untinted grey.
- **Don't** branch a component on the theme; change the token pair instead.
- **Don't** put a glyph, emoji or icon font where an SVG icon belongs.
