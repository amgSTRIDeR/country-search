# Country Search

A TypeScript country-search app with a retro trading-terminal interface. Search for a country to see matching results, then open a country dossier with geographic, demographic, and other details.

## Features

- Debounced search against the [countries.dev](https://countries.dev/) API.
- Cancels outdated requests, limits request time, and reuses in-flight requests for identical queries.
- Country details include flags, capital, region, population, area, currencies, languages, time zones, borders, and coordinates.
- Search history and the latest results are saved in the browser.
- Optional looping audio with playback and volume controls.
- Responsive interface and explicit loading, empty, and error states.

## Tech stack

- TypeScript, HTML, and SCSS
- Webpack
- Vitest

## Run locally

Requirements: Node.js and npm.

```bash
npm install
npm start
```

To create a production build or run the tests:

```bash
npm run build
npm test
```

The app uses the public `countries.dev` API; an internet connection is required to search.
