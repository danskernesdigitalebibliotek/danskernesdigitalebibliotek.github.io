# AGENTS.md

Context for navigating and writing documentation in this repo.

## What this repo is

The source of <https://danskernesdigitalebibliotek.github.io/>, the
entry point to the DPL documentation. GitHub Pages serves `docs/` on
`main` as is, rendered with [docsify](https://docsify.js.org/) from
[`docs/index.html`](docs/index.html). There is no build step.

Only general and cross-repository documentation lives here. Each
project repository publishes its own `docs/` to
`https://danskernesdigitalebibliotek.github.io/<repository>/`, and this
site links to it. Documentation about a single project belongs in that
project's repository, not here. See
[`docs/documentation-site.md`](docs/documentation-site.md) for the
whole setup.

## Writing docs

- Docs are flat Markdown files in `docs/`.
- Navigation is not generated: add every new doc to
  [`docs/_sidebar.md`](docs/_sidebar.md), and to the list on the front
  page ([`docs/README.md`](docs/README.md)) if it's a main entry.
  `.github/scripts/docs-check-sidebars.sh` checks the sidebar, and runs
  in CI.
- Sidebar links are absolute from `docs/` (`/release-process.md`);
  links inside docs stay relative (`release-process.md`).
- Links to other repositories' documentation are absolute URLs to
  their sites, using docsify's routes:
  `https://danskernesdigitalebibliotek.github.io/dpl-platform/#/runbooks/weekly-release?id=<heading-id>`.
- Support files (scripts, workflows, this file) stay outside `docs/`,
  which is published as it is.

## Document the present, not the journey

Docs describe how things work **now**, in the present tense. Leave out
the finished migration, the fixed bug, the workaround that is gone —
that history lives in git log.

Keep only history that still constrains the reader: a lingering
workaround, a non-obvious constraint, a trap someone would re-introduce.
Phrase it as the rule it implies, and delete it once it stops being true.
