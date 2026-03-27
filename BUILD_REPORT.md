# BUILD REPORT — 2026-03-27

## App: Cognigraph — Interactive Personal Knowledge Graph

### Links
- **Live App**: https://cognigraph.vercel.app
- **GitHub**: https://github.com/middesurya/daily-webapp-2026-03-27-cognigraph

### Inspiration
"Personal Encyclopedias" was the #1 trending story on Hacker News with 838 points on March 26, 2026. Combined with the growing trend of knowledge management tools and AI-powered knowledge systems, this inspired a personal wiki with visual graph connections.

### Idea Scoring
| Criteria | Weight | Score | Total |
|----------|--------|-------|-------|
| Novelty | 3x | 7 | 21 |
| Feasibility | 3x | 9 | 27 |
| Wow Factor | 2x | 9 | 18 |
| Learning Value | 2x | 7 | 14 |
| Utility | 1x | 8 | 8 |
| **Total** | | | **88** |

### Tech Stack
- Single HTML file (~40KB)
- D3.js v7 for force-directed graph
- Vanilla JavaScript
- localStorage for persistence
- Vercel static deployment

### Features Implemented
1. Interactive force-directed knowledge graph (D3.js)
2. Wiki-style `[[double bracket]]` linking
3. Bidirectional backlinks
4. Entry editor with Markdown-like formatting
5. Reader view with rendered content
6. Fuzzy search (Ctrl+K)
7. Dark/light mode toggle
8. JSON import/export
9. 11 pre-loaded starter entries
10. Keyboard shortcuts (Ctrl+N, Ctrl+S, Ctrl+K)
11. Responsive layout
12. Zoom controls on graph
13. Node tooltips on hover
14. Draggable graph nodes

### Build Lessons
- Single-file static HTML apps are the fastest path to deployment
- D3.js force simulation works great for knowledge graph visualization
- Pre-loading starter content makes the app immediately impressive
- `vercel.json` with just `{"cleanUrls": true}` is all you need for static apps
- Vercel requires `--scope` flag for team accounts in non-interactive mode

### Time Breakdown
- Discovery & research: ~5 min
- Idea scoring & spec: ~2 min
- Core build: ~10 min
- Validation: ~2 min
- Deployment: ~3 min
- Total: ~22 min
