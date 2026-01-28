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

**Data Flow**

1. User loads the app > frontend fetches initial movie list from TMDB API.
2. Movies are displayed as MovieCards in infinite scroll.
3. User select sorting options > frontend reorders movies dynamically.
4. Service Worker caches the fetched movie data for offline access.
5. Push notifications notify users of updates on desktop and mobile devices.

**Justification (Why this architecture?)**

* **Separation of concerns**: Frontend handles UI & caching, API handles data.
* **Performance**: Next.js SSR / SSG + PWA ensures fast load and offline browsing.
* **Extensibility**: Sorting, push notifications and future features can be added without redesign.
* **PWA advantages**: Installable on desktop & mobile, offline persistence, real-time notifications (with platform limitations).

**Notes:**
* SafeImage enures robust poster display in all cases.
* MovieCard uses SafeImage internally.



