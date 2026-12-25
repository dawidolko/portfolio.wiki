# Getting Started

## Prerequisites

- Node.js and npm. The repository pins no version; the deploy workflow uses Node 22. `scripts/sync-projects.js` uses the global `fetch`, so it needs Node 18 or newer when it downloads the data.

## Clone and install

```bash
git clone https://github.com/dawidolko/portfolio.git
cd portfolio
npm install
```

## Scripts

From [`package.json`](https://github.com/dawidolko/portfolio/blob/main/package.json):

```bash
npm start               # react-scripts start (dev server)
npm run build           # react-scripts build, then node scripts/static-routes.js
npm run routes:static   # prerender again from an existing build/
npm run projects:sync   # copy project data from dawidolko.pl into src/data/
npm test                # react-scripts test
```

## Updating project data

`npm run projects:sync` reads `../dawidolko.pl/data/projects.json` when that repository is cloned next to this one, and otherwise downloads `https://dawidolko.pl/data/projects.json`. It writes `src/data/projects.json` and a lighter `src/data/project-cards.json`. Commit both; the CI build uses the committed files and needs no network.

![Projects page with card grid and hover overlays linking to GitHub and live demos](https://raw.githubusercontent.com/dawidolko/portfolio/main/docs/screenshots/projects.webp)

## Before you commit

The checklist in [AGENTS.md](https://github.com/dawidolko/portfolio/blob/main/AGENTS.md) asks that `npm run build` succeeds, keyboard focus stays visible and there is one `<h1>` per route.
