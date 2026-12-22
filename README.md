# Movie Discovery App

A React application for discovering and searching movies, with a paginated TMDB catalog and trending search data stored in Appwrite.

**Stack:** React · Vite · Tailwind CSS · JavaScript · TMDB · Appwrite

## Features

- Browse popular movies and search by title.
- Debounced search, pagination, and loading/error states.
- Store search counts in Appwrite and display trending movies.

## Run locally

Requires Node.js compatible with Vite 7 and npm.

```bash
npm ci
npm run dev
```

Create a local `.env.local` with your own service configuration:

```dotenv
VITE_TMDB_API_KEY=
VITE_APPWRITE_PROJECT_ID=
VITE_APPWRITE_DATABASE_ID=
VITE_APPWRITE_COLLECTION_ID=
```

The Appwrite client currently points to the Frankfurt cloud endpoint. Set up a collection with the fields `searchTerm`, `count`, `poster_url`, and `movieId`, plus appropriate permissions for the intended demo. Vite-prefixed variables are exposed to the browser; never put private server credentials in them.

## Build and quality checks

```bash
npm run lint
npm run build
npm run preview
```

The repository does not define an automated `npm test` script. Use Vite for local development and preview; the separate legacy server entry is not required for this workflow.

## Source

- [src/App.jsx](src/App.jsx) — discovery, search and pagination.
- [src/appwrite.js](src/appwrite.js) — search counts and trending queries.
- [src/components/](src/components/) — reusable interface components.

[Engineering portfolio](https://rezayaghoubi.site/)
