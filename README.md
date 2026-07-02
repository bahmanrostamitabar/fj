# Forecasting with Julia — book source

Quarto book scaffold (the same toolchain as <https://r4ds.hadley.nz>). Every
chapter is currently an **outline stub** — scope note and topic list only, no
written prose.

## Before you start

1. **Title is a placeholder.** Edit `title:` and `subtitle:` in `_quarto.yml`.
   (Current placeholder: *Forecasting: Theory and Computation — with Julia*.)
2. **Set your repository URL.** Replace `repo-url` in `_quarto.yml` with the
   repo you actually publish from.
3. **Author** is inferred from your GitHub handle — confirm it in `_quarto.yml`.

## Prerequisites

- [Quarto](https://quarto.org) >= 1.5 (needed for the native `engine: julia`).
- [Julia](https://julialang.org) — only required once you turn on code
  execution. Example chunks are currently `#| eval: false`, so the site renders
  without Julia. To execute Julia chunks, add the runner once:
  `julia -e 'using Pkg; Pkg.add("QuartoNotebookRunner")'` and set
  `#| eval: true`.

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
