# Measuring time in Antiquity

Static website (HTML and CSS only, served by nginx) of a French high-school research project on how
time was measured in Antiquity: calendars, gnomons, sundials and water clocks. The content is in
French.

> [mesure-du-temps.julsql.fr](https://mesure-du-temps.julsql.fr)

<p align="center">
  <img src="docs/screenshots/home.jpg" alt="Home page" width="49%">
  <img src="docs/screenshots/clepsydres.jpg" alt="Water clocks article" width="49%">
</p>

## Features

- Articles on the measurement of the year and of the day, plus notions of physics
- Photo album with a CSS lightbox, navigable with the keyboard
- Quiz corrected in pure CSS
- SEO metadata checked by tests

Conventions for changes: [docs/editing.md](docs/editing.md).

## Getting started

### Prerequisites

Docker with Compose; Python 3 for the tests; Node.js for formatting.

### Installation

```sh
git clone https://github.com/julsql/mesure-du-temps.git
cd mesure-du-temps
```

### Run

```sh
docker compose -f docker-compose-local.yml up --build   # http://localhost:8012
```

The site must be served over HTTP (links are absolute), not opened with `file://`. The menu and footer
are duplicated in every HTML page: change them in all files.

## Tests

```sh
python3 -m unittest discover -s tests                # SEO checks
npx prettier --write "public/**/*.{html,css,js}"     # formatting
```

## Deployment

A push to `main` runs the tests, pushes the image to GHCR and **redeploys production** on k3s.
