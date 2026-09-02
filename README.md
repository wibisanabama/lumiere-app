# Lumiere

Lumiere is a React single-page application for browsing movies and TV series. It uses the TMDB API to display trending and popular titles, search results, and media details.

## Requirements

- Node.js 20 or later
- npm
- A TMDB API key

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env`.

3. Set the TMDB API key in `.env`:

   ```env
   VITE_TMDB_API_KEY=your_api_key_here
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

## Available Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Create a production build in `dist/`. |
| `npm run preview` | Serve the production build locally. |
| `npm run lint` | Run ESLint. |

## Application Routes

| Route | Description |
| --- | --- |
| `/` | Display trending and popular movies and TV series. |
| `/search?q=<query>` | Display movie and TV search results. |
| `/:type/:id` | Display details for a movie or TV series. |

Valid values for `type` are `movie` and `tv`.

## Project Structure

```text
src/
  api/          TMDB API client and request functions
  components/   Shared interface components
  pages/        Route-level page components
  App.jsx       Application layout and route definitions
  main.jsx      Application entry point
```

## Technology

- React
- React Router
- Vite
- Axios
- TMDB API

## Configuration

`VITE_TMDB_API_KEY` is included in the client-side build. Do not treat it as a private server credential. Apply appropriate restrictions to the key before deploying the application publicly.

## Data Source

This product uses the TMDB API but is not endorsed or certified by TMDB.
