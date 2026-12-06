# FAQ

**The live site shows the README instead of the app.**
Set Settings, Pages, Source to **GitHub Actions**. The workflow uploads `build/`; "Deploy from a branch" would serve the repository files.

**I edited a project description here and it was overwritten.**
Project text belongs to `data/projects.json` in the dawidolko.pl repository. `npm run projects:sync` replaces `src/data/projects.json` and `src/data/project-cards.json`. Change the source there, then sync.

**`npm run projects:sync` fails with "fetch is not defined".**
Without a sibling `../dawidolko.pl` folder the script downloads the data with the global `fetch`, which needs Node 18 or newer.

**`npm run routes:static` says "No build/index.html".**
It works on an existing build. Run `npm run build`, which already calls it.

**A style works in `npm start` but is missing on the live site.**
The prerender step trims the stylesheet to class names it finds in the scripts. A class built at run time must also appear as a literal string in the code (see [AGENTS.md](https://github.com/dawidolko/portfolio/blob/main/AGENTS.md)).

**I see a hydration warning after a change.**
Every route is prerendered and then hydrated, so the first render must match in the build and in the browser. Read `window` or the viewport in an effect, not during render, and add portals or `Suspense` after mount.

**Does `npm test` pass?**
The only test, `src/App.test.js`, is the Create React App default that looks for the text "learn react", which the site does not render. Expect it to fail until it is replaced.

**The README lists Axios and React PDF. Where are they?**
They are not in `package.json`. The resume page uses an iframe of cv.dawidolko.pl, not a PDF renderer.

**Why are project detail pages not in the sitemap?**
They are `noindex, follow` with no canonical, because the same projects are indexed on dawidolko.pl.
