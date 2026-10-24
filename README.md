# Saved Bites

A personal cookbook of recipes saved from Instagram — hosted here as a static site,
kept in sync with a private Claude tool used to add and parse new recipes.

## How it's structured

- **`index.html`** — the public site (read-only). Fetches `data/recipes.json` and
  renders the same card grid / search / tag filter / detail view as the original
  Claude artifact. No sign-in required to browse it.
- **`data/recipes.json`** — a snapshot of every saved recipe. This is the single
  source of truth for the public site and is overwritten on each sync.
- **Add / edit a recipe** — done from a private Claude artifact
  (linked from the "Add recipe" button on the site), which keeps the
  "paste an Instagram caption → ✨ Parse caption → review → save" flow. That
  artifact is not public; only the owner can use it.
- **Sync** — a scheduled Claude task periodically reads the private artifact's
  database and pushes an updated `data/recipes.json` to this repo (`main`
  branch), which GitHub Pages then redeploys automatically. There's no
  webhook or CI job in this repo to maintain — the sync runs from Claude's
  side.
- **Finding new recipes on Instagram** — a separate scheduled Claude task
  checks the owner's saved Instagram collections for recipes not yet in the
  cookbook, and adds them to the same database the sync above reads from.
  That task needs a device connection to browse Instagram, so it isn't fully
  autonomous, but the GitHub sync and the public site have no such
  dependency.

## Local preview

Any static file server works, e.g.:

```sh
python3 -m http.server 8000
```

then open `http://localhost:8000/`.

## Publishing

This repo is set up to serve `index.html` via GitHub Pages from the `main`
branch root. Pushing an updated `data/recipes.json` to `main` is enough to
update the live site — no build step.
