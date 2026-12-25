# portfolio

![portfolio: a picture of the project above a band with its logo, its name and olkodawid.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/portfolio/images/banner.jpg)

The personal portfolio site of Dawid Olko (2025-2026 version), a React single-page app with a dark theme. It has a home page with an animated intro, an about page with skills, tools and a GitHub activity calendar, a project grid with a detail page per project, a photo blog and a resume page.

The project text is not kept here: it is copied from `data/projects.json` in the [dawidolko.pl](https://github.com/dawidolko/dawidolko.pl) repository. The resume page shows the live CV from [cv.dawidolko.pl](https://cv.dawidolko.pl/) in an iframe. After the build, every route is prerendered to its own HTML file, which React then hydrates.

Live site: [olkodawid.dawidolko.pl](https://olkodawid.dawidolko.pl/)

## Features

- Routes: `/`, `/about`, `/project`, `/project/:slug`, `/resume`, `/blog`, plus a real 404 page
- Project cards with hover overlays, an info tooltip and a detail page per project
- Photo blog with a fullscreen lightbox
- Resume page that embeds cv.dawidolko.pl and sizes the frame from the height that page reports
- GitHub contribution calendar (`react-github-calendar`)
- Particle background (`react-tsparticles`), tilt cards, typewriter intro
- Prerendered HTML per route with its own title, description and canonical; project pages are `noindex, follow` because they are indexed on dawidolko.pl
- Installable as a PWA, an accessibility panel, self-hosted fonts

![Portfolio home page with typewriter intro and particle background](https://raw.githubusercontent.com/dawidolko/portfolio/main/docs/screenshots/home.webp)

![About page showing skillset badges, toolstack and GitHub contribution calendar](https://raw.githubusercontent.com/dawidolko/portfolio/main/docs/screenshots/about.webp)

## Tech stack

From [`package.json`](https://github.com/dawidolko/portfolio/blob/main/package.json):

- React 17, React DOM 17, Create React App (`react-scripts` 5.0.0)
- React Router 6, Bootstrap 5 with React Bootstrap 2
- `react-tsparticles`, `react-parallax-tilt`, `typewriter-effect`, `react-github-calendar`, `react-icons`
- Build-time: `jsdom` and `postcss` for prerendering
- Fonts: Plus Jakarta Sans and JetBrains Mono (SIL OFL 1.1, see [CREDITS.md](https://github.com/dawidolko/portfolio/blob/main/CREDITS.md))
- GitHub Pages via GitHub Actions

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

Licence: [MIT](https://github.com/dawidolko/portfolio/blob/main/LICENSE) for the code; fonts keep their own licences.
