# listen-class.github.io

Public product documentation site for **林森课堂 / Listen Class**.

- Live: https://listen-class.github.io/
- Docs hub: https://listen-class.github.io/guide/
- Source of truth (private): https://github.com/listen-class/docs

## Update content

1. Edit or replace markdown under `guide/` (keep `_sidebar.md` in sync).
2. Homepage copy/layout: `index.html` + `assets/styles.css`.
3. Commit and push to `main` — GitHub Pages deploys from the root of `main`.

```bash
# sync selected files from local private docs clone
cp /path/to/listen-class/docs/PRODUCT_OVERVIEW.md guide/
git add guide && git commit -m "docs: sync product overview" && git push
```

Org plan is free: this repo is **public** so Pages works without GitHub Pro. Keep sensitive internals in private `listen-class/docs` / `platform`.
