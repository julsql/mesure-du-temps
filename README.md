# Measuring time in Antiquity

Static website of a French high-school research project (TPE, _première S_) on how time was measured
in Antiquity: calendars, gnomons, sundials and water clocks (clepsydrae). The site content is in
French. Live at <https://mesure-du-temps.julsql.fr>.

## Preview

<p align="center">
  <img src="docs/screenshots/home.jpg" alt="Home page" width="49%">
  <img src="docs/screenshots/clepsydres.jpg" alt="Water clocks article" width="49%">
</p>

## Features

- Articles on the measurement of the year (lunar, lunisolar and solar calendars) and of the day
  (sundials, water clocks), plus notions of physics
- Photo album with a CSS-only lightbox (`:target`), navigable with the keyboard (← → Esc)
- Quiz corrected in pure CSS (`:has` + `:checked`)
- Video, bibliography, contact and custom 404 pages
- SEO metadata (titles, descriptions, Open Graph, JSON-LD, sitemap), checked by tests

## Stack

HTML and CSS only: no build step, no backend, no database. The theme reproduces the one of the
original site (e-monsite). The only JavaScript of the site itself is `assets/js/album.js` (15 lines)
for keyboard navigation in the album; page views are counted with Umami. The site is served by nginx
in a Docker container.

## Prerequisites

- Docker with Compose, to run the site
- Python 3, to run the tests
- Node.js, to format the sources

## Run locally

```sh
docker compose -f docker-compose-local.yml up --build   # http://localhost:8012
```

Links are absolute from the root (`/assets/...`): the site must be served over HTTP, it does not open
correctly with `file://`.

## Tests and formatting

```sh
python3 -m unittest discover -s tests                # SEO checks (titles, meta, OG, JSON-LD, sitemap)
npx prettier --write "public/**/*.{html,css,js}"     # formatting (100 columns)
```

## Project structure

```
public/                      root served by nginx
├── index.html               home page
├── notions-de-physique.html
├── mesure-de-l-annee/       part I: lunar, lunisolar and solar calendars
├── mesure-de-la-journee/    part II: sundials, water clocks
├── album.html               photo gallery (CSS lightbox, `:target`)
├── video.html
├── quiz.html                quiz corrected in CSS (`:has` + `:checked`)
├── bibliographie.html
├── contact.html
├── 404.html
└── assets/
    ├── css/
    │   ├── base.css         fonts, theme variables, reset, typography
    │   ├── layout.css       top bar, banner, content, side menu, footer
    │   └── components.css   breadcrumb, figures, columns, cards, gallery, quiz…
    ├── fonts/               Roboto, Droid Serif, Courgette (self-hosted)
    ├── js/album.js          keyboard navigation of the lightbox
    └── images/
```

The top bar, side menu and footer are duplicated in every page: a menu change has to be made in all
HTML files.

## Deployment

A push to `main` (or a manual run of `.github/workflows/docker.yml`) runs the tests, builds the nginx
image, pushes it to `ghcr.io/julsql/mesure-du-temps`, then notifies Keel, which redeploys the k3s
Deployment.
