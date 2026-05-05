# JSON Formatter

A modern, feature-rich JSON formatting and visualization tool — zero backend, pure static HTML.

## Features

- **Dual-pane layout** — editor on the left, tree view / formatted output on the right
- **Interactive tree view** — collapsible nodes with item counts, color-coded by type
- **Format / Beautify** — prettify JSON with configurable indentation (2 spaces, 4 spaces, tab)
- **Minify** — compress JSON to a single line
- **Sort keys** — alphabetically sort all object keys (recursive)
- **Fix JSON** — auto-fix common errors (trailing commas, single quotes, unquoted keys, comments)
- **Syntax highlighting** — full CodeMirror editor with bracket matching and code folding
- **Drag & drop** — drop `.json` files directly onto the editor
- **Import** — file picker for JSON files
- **Copy / Paste** — clipboard integration for both panes
- **Expand / Collapse all** — toggle all tree nodes at once
- **Live validation** — status bar shows valid/invalid state with error details
- **Stats** — file size, line count, and nesting depth in the status bar
- **Keyboard shortcuts** — `Ctrl+Shift+F` to format
- **Responsive** — adapts to mobile with stacked layout

## Usage

### GitHub Pages

Enable GitHub Pages (Settings → Pages → Source: `main` / root) and visit:

```
https://pelayogg.github.io/jsonformatter/
```

### Local

Open `index.html` in any browser — no build step, no dependencies to install.

## Tech Stack

- [CodeMirror 5](https://codemirror.net/5/) — editor with JSON mode, folding, bracket matching (CDN)
- Vanilla JavaScript — zero frameworks, ~1000 lines
