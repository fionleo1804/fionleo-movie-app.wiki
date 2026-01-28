**Purpose**

Describe the architecture, components, and data flow.

**Architecture**

User (Browser) <--> Frontend (Next.js/Tailwind/TypeScript + PWA - @ducanh2912/next-pwa) <--> Movie API

**Components & Responsibilities**

* Frontend
    * To render the movie list and each movie displayed using MovieCard component (reuse).
    * Implemented infinite scroll and sorting by popularity / rating.
    * Provides offline caching, push notifications (desktop & mobile) and app installation.

* Movie API
    * Provides movie metadata: title, poster, rating, release date.
    * More info: [TMDB API](https://developer.themoviedb.org/docs/getting-started)

* MovieCard Component
    * Displays individual movie details: poster/backdrop image, title, release date, and rating (average).

* SafeImage Component
    * Handles images safely; provide fallback image if the poster URL is missing or fails to load, ensures UI doesn't break.

* PWA Layer
    * Service Worker for offline caching, push notifications and app installation.


