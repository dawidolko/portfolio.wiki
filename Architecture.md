# Architecture

## Folder structure

```text
portfolio/
├── public/                 # index.html, CNAME, manifest, sw.js, pwa.js, fonts, a11y panel, robots.txt, sitemap.xml
├── scripts/
│   ├── static-routes.js    # prerenders every route after the build
│   └── sync-projects.js    # copies project data from dawidolko.pl
├── src/
│   ├── App.js              # router and layout (skip link, header, main, footer)
│   ├── index.js            # hydrate in the browser, renderToString during prerender
│   ├── components/
│   │   ├── Home/           # landing page, typewriter intro
│   │   ├── About/          # about card, tech stack, tool stack, GitHub calendar
│   │   ├── Projects/       # card grid, tooltip, detail page
│   │   ├── Blog/           # photo cards and lightbox
│   │   ├── Resume/         # iframe of cv.dawidolko.pl
│   │   └── Navbar, Footer, PageMeta, Particle, ScrollToTop, NotFound, ...
│   ├── data/
│   │   ├── routes.json         # title, description, heading per route
│   │   ├── projects.json       # full project data (synced)
│   │   └── project-cards.json  # trimmed data for the cards (synced)
│   └── style.css, index.css
└── docs/                   # README images and screenshots
```

## How it fits together

- **Routing**: `src/App.js` lazy-loads one component per route, including `/project/:slug`.
- **Prerendering**: `scripts/static-routes.js` loads the production bundle in jsdom. `src/index.js` sees `window.prerender`, renders the app with `renderToString` and hands the HTML back. The script writes one HTML file per route from `routes.json` and per project, trims the stylesheet to the classes in use and inlines it, and writes `build/404.html`. In the browser, `ReactDOM.hydrate` picks up that HTML.
- **Project data**: `scripts/sync-projects.js` pulls `projects.json` from the dawidolko.pl repository (sibling folder or live URL) and writes the full and trimmed files. Screenshots load from dawidolko.pl.
- **Resume**: `src/components/Resume/ResumeNew.js` frames `https://cv.dawidolko.pl` and listens for `{type: "cv:height"}` messages to size the frame.

## Data flow

```mermaid
flowchart LR
  A[dawidolko.pl data/projects.json] -->|npm run projects:sync| B[src/data/*.json, committed]
  B --> C[react-scripts build]
  C --> D[scripts/static-routes.js: jsdom prerender]
  D --> E[build/: one HTML per route + 404.html]
  E -->|GitHub Actions| F[GitHub Pages: olkodawid.dawidolko.pl]
  G[cv.dawidolko.pl] -->|iframe + cv:height message| F
```

![Resume page showing the live CV from cv.dawidolko.pl with a download button](https://raw.githubusercontent.com/dawidolko/portfolio/main/docs/screenshots/resume.webp)
