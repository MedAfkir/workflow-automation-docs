# workflow-automation-docs
The workflow manual: documentation for workflow-automation

## The prototype

`prototype/` holds one chapter, Dependencies, built as a single HTML page before the docs tool is chosen. It is the design reference for the manual: the layout, the chapter sidebar, "On this page", the light and dark themes and the phone drawer. `prototype/DESIGN.md` records the design system behind it.

Serve the folder over HTTP to view it, because the "Copy page" button fetches `dependencies.md`, which a page opened from disk cannot do:

```sh
cd prototype
python -m http.server 8765
```

Then open http://localhost:8765/.

The fonts are Source Serif 4 and JetBrains Mono, both under the SIL Open Font License 1.1. Their licences sit beside them in `prototype/fonts/`.
