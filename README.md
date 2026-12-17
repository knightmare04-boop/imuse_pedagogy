# iMuze Pedagogy

Public repository hosting standalone interactive pedagogy tools, decks, and learning modules for **iMuze Academy**, structured so each module has its own clean, shareable individual URL (e.g., via GitHub Pages).

## Live Links

- **Pedagogy Hub:** `https://knightmare04-boop.github.io/imuse_pedagogy/`

| Category | Module | Direct Path |
| --- | --- | --- |
| Tamil | தமிழ் அமுதம் — 42-Card Tarot Deck & 216-Syllable Builder | [`tamil/216-syllable-builder/`](./tamil/216-syllable-builder/) |

## Repository Structure

```text
imuse_pedagogy/
├── .nojekyll                      # Serve all static paths cleanly on GitHub Pages
├── index.html                     # Hub portal listing all individual links
├── catalog.json                   # Metadata registry read by index.html
├── README.md
└── tamil/                         # Category / language folder
    └── 216-syllable-builder/      # Self-contained module folder (clean URL)
        └── index.html
```

Each learning tool lives in its own `<category>/<module-slug>/` folder with an `index.html` entrypoint (and any local assets alongside it if needed in the future). That keeps every module isolated and gives each one a short, stable individual link:

`https://knightmare04-boop.github.io/imuse_pedagogy/<category>/<module-slug>/`

## Adding a New Individual Link

1. Create a folder under the appropriate category (e.g. `tamil/new-activity/`, `carnatic/swara-trainer/`, `sanskrit/meter-explorer/`) and place its `index.html` (plus any assets) inside.
2. Add an entry to [`catalog.json`](./catalog.json) (and optionally the table in this `README.md`):

```json
{
  "id": "category-module-slug",
  "title": "Module Title",
  "category": "Category",
  "path": "category/module-slug/",
  "description": "Short description of what this interactive teaches.",
  "tags": ["Tag1", "Tag2"]
}
```

3. Commit and push to `main` — the new link will automatically appear on the hub page and be accessible at its direct URL.
