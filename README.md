# Cognigraph — Interactive Personal Knowledge Graph

A visually stunning personal wiki where knowledge entries auto-link via `[[wiki links]]` and are displayed as a beautiful force-directed D3.js knowledge graph.

## Features

- **Interactive Knowledge Graph** — Force-directed D3.js visualization of all entries and connections
- **Wiki-Style Linking** — Use `[[Double Brackets]]` to create connections between entries
- **Bidirectional Backlinks** — Automatically discover which entries link to the current one
- **Search** — Fuzzy search across all entries with instant results (Ctrl+K)
- **Dark/Light Mode** — Toggle between themes
- **Import/Export** — JSON backup and restore
- **Keyboard Shortcuts** — Ctrl+N (new), Ctrl+S (save), Ctrl+K (search)
- **Pre-loaded Content** — 11 starter entries about knowledge management concepts

## Inspiration

Built on 2026-03-27, inspired by:
- "Personal Encyclopedias" — #1 trending on Hacker News (838 points, March 26, 2026)
- The growing trend of personal knowledge management tools (Obsidian, Roam Research, TiddlyWiki)

## Tech Stack

- Single HTML file (~40KB) — no build step needed
- D3.js v7 for force-directed graph visualization
- Vanilla JavaScript — no frameworks
- localStorage for persistence
- Deployed to Vercel as a static site

## License

MIT
