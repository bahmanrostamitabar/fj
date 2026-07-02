# Forecasting with Julia — book source


## Prerequisites

- [Quarto](https://quarto.org) >= 1.5 (needed for the native `engine: julia`).
- [Julia](https://julialang.org) — only required once you turn on code


## Build locally

```bash
quarto preview   # live preview while writing
quarto render    # build the static site into _book/
```

## Publish to GitHub Pages

Two options — pick one.

**A. Automatic (recommended), via the included Action.**
`.github/workflows/publish.yml` renders and deploys to a `gh-pages` branch on
every push to `main`.

1. Push this project to your repo (`main` branch).
2. In the repo: Settings → Pages → Build and deployment → Source =
   *Deploy from a branch*, Branch = `gh-pages` / `root`.
3. Push a commit; the Action publishes the site.

**B. Manual, from your machine.**

```bash
quarto publish gh-pages
```

This renders and pushes to `gh-pages` in one step (asks for confirmation the
first time).

> If you enable Julia execution in CI, either commit the `_freeze/` folder (so
> CI reuses cached results and needs no Julia) or uncomment the Julia setup
> steps in `publish.yml`.

## Structure

- `_quarto.yml` — book config: parts, chapter order, theme, engine.
- `index.qmd` — preface.
- `chapters/NN-slug.qmd` — one file per chapter (41 stubs, nine parts).
- `references.qmd`, `references.bib` — bibliography (empty; add verified entries only).
