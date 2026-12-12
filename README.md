# Yukun Zhou

Personal site: homepage plus a writing archive, built with plain Hugo (no theme).

## Structure

- `content/_index.md` — homepage intro (avatar + one short paragraph)
- `data/news.yaml`, `data/publications.yaml` — shared data, rendered on `/about/`
- `content/post/<slug>/index.md` — posts (page bundles)
- `content/page/writing/`, `content/page/about/`, `content/page/search/` — standalone pages
- `layouts/index.search.json` — generates `searchindex.json` for client-side search
- `layouts/` — all templates; `_default/baseof.html` is the shell
- `assets/css/main.css` — the only stylesheet (white background, single column)
- `static/css/chroma.css` — generated code highlighting, regenerate with `hugo gen chromastyles --style=github`
- `static/vendor/katex/` — vendored KaTeX, loaded only on pages with `math: true`

## Local preview

Install Hugo Extended if it is missing. On macOS with Homebrew, run `brew install hugo`.

```bash
hugo server --disableFastRender
```

The following command includes drafts in the preview at <http://localhost:1313/>.

```bash
hugo server --buildDrafts --disableFastRender
```

Production build: `hugo --gc --minify`.

## Post appendices

Place the appendix after the references. Use a stable heading ID to link a term from the body.

```markdown
See [term](#appendix-term).

## 附录 {#appendix}

### 术语 {#appendix-term}
```

Hugo includes these headings in the article outline. Following a link highlights the destination heading.

## Deploy

GitHub Actions builds and publishes `public/` to GitHub Pages on push to `main`.
