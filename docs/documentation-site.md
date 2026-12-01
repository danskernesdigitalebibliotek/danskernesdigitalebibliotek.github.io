# Documentation site

DPL documentation is spread over several sites, one per repository,
all published with GitHub Pages under
<https://danskernesdigitalebibliotek.github.io/>:

- This site, at the root, holds general and cross-repository
  documentation and links to the others. Its source is the `docs/`
  folder of
  [danskernesdigitalebibliotek.github.io](https://github.com/danskernesdigitalebibliotek/danskernesdigitalebibliotek.github.io).
- Each repository publishes its own `docs/` folder at
  `https://danskernesdigitalebibliotek.github.io/<repository>/`, for
  instance [DPL Web](https://danskernesdigitalebibliotek.github.io/dpl-web/).

All sites are rendered with [docsify](https://docsify.js.org/), which
renders the Markdown in the browser, so there is no build step.

## Adding general documentation

Documentation that isn't specific to one repository goes in `docs/` in
this repository:

1. Add a Markdown file to `docs/`.
2. Add it to [`docs/_sidebar.md`](https://github.com/danskernesdigitalebibliotek/danskernesdigitalebibliotek.github.io/blob/main/docs/_sidebar.md),
   and to the list on the [front page](README.md) if it's a main
   entry. Navigation is not generated, and a pull request check fails
   if a document isn't linked from the sidebar.

Links between documents on this site are relative
(`release-process.md`), so they work on GitHub too. Sidebar links are
absolute from `docs/` (`/release-process.md`).

## Linking between sites

Each site is a separate docsify site, so links to another site must be
absolute URLs. docsify uses the part after `#` for the page, and `?id=`
for a heading on it:

```
https://danskernesdigitalebibliotek.github.io/dpl-platform/#/runbooks/weekly-release?id=procedure-release-the-approved-release
```

## Publishing documentation for a repository

To add a repository to the documentation:

1. Put its documentation in a `docs/` folder with a docsify
   `index.html`, a `_sidebar.md` and an empty `.nojekyll` file (without
   it, GitHub Pages ignores files starting with `_`). Copy them from
   [dpl-web](https://github.com/danskernesdigitalebibliotek/dpl-web/tree/develop/docs)
   to get started.
2. Add a workflow that publishes `docs/` to the `gh-pages` branch, like
   dpl-web's
   [docs-gh-pages.yml](https://github.com/danskernesdigitalebibliotek/dpl-web/blob/develop/.github/workflows/docs-gh-pages.yml),
   and set the repository's GitHub Pages to serve the `gh-pages`
   branch.
3. Link to the new site from the sidebar and front page of this site.

## Site development

GitHub Pages serves this site straight from `docs/` on the `main`
branch, so changes are live shortly after they're merged.

To preview locally, serve `docs/` with any static web server and open
<http://localhost:8000/>, for instance:

```shell
docker run --rm -p 3000:80 -v "$PWD/docs:/usr/share/caddy:ro" caddy:2
```
