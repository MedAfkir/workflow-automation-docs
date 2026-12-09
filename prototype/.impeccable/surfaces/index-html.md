---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

## Scope

One chapter page of the project manual (Dependencies), a standalone HTML template built before a docs tool is chosen. Visitor mode: Read.

## Audience and job

Workflow authors, operators, people installing the engine and contributors. They come with one question (here: in what order do my tasks start?) and leave with the answer, a runnable example, and the next chapter. Voice: a person talking, "I" for opinions, "you" for instructions.

## Constraints

The layout and components of the first build stay: masthead with search and GitHub link, chapter sidebar in four parts, 720px column, "On this page" rail (a sticky strip below 1240px), page actions (Copy page menu with Markdown, ChatGPT, Claude, MCP; Share), feedback, edit link, previous/next. The look is the manual's own, not the web app's; the palette stays close to the app's (hue-195 tinted neutrals, teal). Light and dark themes. The annotated YAML is set side by side. The feedback choices carry icons.

## Unresolved

Docs tool, docs repo name, MCP server URL, where feedback is stored.

## Direction contract

THESIS: A chapter that reads like a person explaining, in a manual with its own face. Its example explains itself: the YAML sits on the left, and a teal line runs from each line that matters to a numbered explanation on the right, so the reader sees the rule and the code together. It refuses both the stock docs theme and a copy of the app's instrument look.

OWN-WORLD: Cool hue-195 neutrals and one teal accent, in a light theme (near-white ground, ink text, deeper teal) and a dark theme (the app's dark scale). Atkinson Hyperlegible Next carries every word of chrome and prose in sentence case: no mono uppercase labels. JetBrains Mono only for code, file names and keys. A small authored mark (two nodes feeding a third, the morning-issues shape) beside a "workflow manual" wordmark. Flat surfaces, hairlines, softer 8 to 12px corners, no shadows, no cards. Teal is spent on the current chapter, the current section node, the YAML leaders and their numbers, focus, the pressed feedback choice, and Next.

STORY: The reader gets the rule in the first sentence, sees it on the annotated YAML, checks the three forms in a plain table, then moves on with Next, asks an AI with the page loaded, edits it on GitHub, or says with one click whether it helped. They read in whichever theme their system or their toggle sets.

FIRST VIEWPORT: At 1440x900: a 56px masthead with the mark and wordmark, the search field with its / key, the theme toggle and the GitHub link. The 264px chapter sidebar with sentence-case part names. A 720px column: H1 "Dependencies" at 48px with Copy page and Share on its line, the opener at 20px, and the annotated YAML starting above the fold. The 248px "On this page" rail on the right. Page actions are the first-viewport action.

FORM: seed: none (pinned) after the direction round (seed:2914e9e94beacb5e) closed without a card. Pinned by the user: "keep the layout" of the first build; "we don't to apply the same style of the main project. but the palette colors, i prefer something similar to the main project"; "light and dark themes"; "Was this page helpful ? : maybe adding icons is better"; and the field guide's annotated YAML, "the only thing i liked", kept "side by side" ("rememer this YAML on the left with its explanations").

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
