# Deployment

## Workflow

[`.github/workflows/deploy.yml`](https://github.com/dawidolko/portfolio/blob/main/.github/workflows/deploy.yml), "Deploy to GitHub Pages":

| Trigger | What it does |
| --- | --- |
| push to `main`, `workflow_dispatch` | Node 22, `npm ci`, `npm run build` (includes prerendering), copies `CNAME` and the Google verification file into `build/`, uploads `build/` as a Pages artifact and deploys it with `actions/deploy-pages` |

Concurrency group `pages` keeps two deploys from running at once.

## GitHub Pages settings

The README notes that Pages must use **GitHub Actions** as the source, not "Deploy from a branch"; otherwise GitHub serves `README.md` instead of the built `index.html`.

## Domain

`CNAME` (in the root and in `public/`) holds `olkodawid.dawidolko.pl`. `package.json` sets `"homepage": "https://olkodawid.dawidolko.pl"`, so assets are built for the domain root.

## Environment variables

None. The app and the scripts read no `process.env` values, and the workflow uses no secrets beyond the built-in Pages token.
