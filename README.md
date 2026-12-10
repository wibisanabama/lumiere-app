# lumiere-app

Single-page React application for browsing trending and popular movies and TV series, searching titles, and viewing media details using the TMDB API.

## Tech Stack

- React 19
- React Router 7
- Vite 8
- Axios
- TMDB API v3

## Prerequisites

- Node.js (LTS) and npm
- A TMDB API v3 key

## Setup

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/wibisanabama/lumiere-app.git
   cd lumiere-app
   npm install
   ```

2. Create the environment file from the template:

   ```bash
   cp .env.example .env
   ```

3. Set `VITE_TMDB_API_KEY` in `.env`:

   ```env
   VITE_TMDB_API_KEY=your_api_key_here
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Build the production bundle into `dist/`. |
| `npm run preview` | Serve the production build locally. |
| `npm run lint` | Run ESLint across the project. |

## Routes

| Path | Description |
| --- | --- |
| `/` | Trending and popular movies and TV series. |
| `/search?q=<query>` | Multi-search results for movies and TV series. |
| `/:type/:id` | Media detail view (`type` must be `movie` or `tv`). |

## Project Structure

```text
src/
  api/          TMDB Axios client and endpoint helpers
  assets/       Static image assets
  components/   Shared UI components (Navbar, MediaCard)
  pages/        Route-level views (Home, Search, Details)
  App.jsx       Layout shell and route definitions
  main.jsx      Application entry point
```

## Security Note

`VITE_TMDB_API_KEY` is embedded in the client-side bundle at build time. Configure domain/referrer restrictions on the key in TMDB before public deployment.

## Attribution

This product uses the TMDB API but is not endorsed or certified by TMDB.
