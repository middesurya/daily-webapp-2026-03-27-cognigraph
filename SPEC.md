# Cognigraph — Interactive Personal Knowledge Graph

## Overview
A visually stunning personal wiki/encyclopedia where knowledge entries auto-link via `[[wiki links]]` and are displayed as a beautiful force-directed D3.js knowledge graph. Inspired by the #1 trending Hacker News story "Personal Encyclopedias" (838 points, March 2026).

## Core Features
1. **Entry Editor** — Create/edit entries with Markdown-like formatting and `[[wiki links]]`
2. **Knowledge Graph** — Interactive force-directed D3.js visualization of all entries and their connections
3. **Auto-Linking** — `[[Entry Name]]` syntax automatically creates bidirectional connections
4. **Search** — Fuzzy search across all entries with instant results
5. **Entry Browser** — Card-based sidebar listing all entries
6. **Dark/Light Mode** — Toggle between themes
7. **Import/Export** — JSON backup/restore of entire wiki
8. **Starter Content** — Pre-loaded with sample entries to demonstrate features

## Tech Stack
- Single HTML file with embedded CSS and JS
- D3.js v7 for force-directed graph visualization
- Vanilla JS (no framework needed)
- localStorage for persistence
- Deployed to Vercel as static site

## Architecture
- Split-panel layout: Graph (left 60%) | Editor/Browser (right 40%)
- State managed in a single JS object
- Entries stored as `{ id, title, content, created, updated, tags }`
- Links extracted by parsing `[[...]]` patterns from content

## Inspiration
- HN "Personal Encyclopedias" (838 pts, #1 trending March 26, 2026)
- Obsidian graph view, TiddlyWiki, Roam Research
- Growing trend of knowledge management tools in 2026

## Date
2026-03-27
