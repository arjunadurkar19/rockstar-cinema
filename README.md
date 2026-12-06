# ROCKSTAR
React + Vite movie discovery prototype. Node 20+ recommended.
1. npm install
2. Copy .env.example to .env and paste your TMDB API Read Access Token (v4 bearer token) from https://www.themoviedb.org/settings/api
3. npm run dev
The token is exposed in the browser in this frontend prototype; use a server-side proxy before production. No token is bundled. Movie availability depends on TMDB. The app links to trailers and legal providers, not full films. Watchlist is local to the browser. 3D is CSS perspective, not a WebGL theatre. Authentication, database, and backend are not implemented. Load more uses TMDB pagination. Live API and browser behavior have not been tested in this environment.

Home update: seven vertical chapters, CSS 3D orbit, scroll reveal, genre filtering and paginated Load More. Copy src/main.jsx and src/style.css into existing project to retain your .env.
