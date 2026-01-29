**Purpose**

Describe the architecture, components, data flow and more.

***

**Architecture**

The application uses a modern web architecture optimized for speed and reliability.

User (Browser) <--> Frontend (Next.js/Tailwind/TypeScript + PWA - @ducanh2912/next-pwa) <--> Movie API

***

**Push Notifications (Current Manual Logic)**

Because we don't have a separate notification server yet, we use a "Manual Trigger" setup:

* Permission: The app asks the user if they want to see alerts.
* The Listener: The Service Worker waits for a "Push" signal.
* The Trigger: A developer sends a message through Chrome DevTools / Postman (required signature).
* The Result: The Service Worker catches the message and shows a pop-up on the user's screen.

***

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

***

**Caching & Offline Strategy**

The offline support in this project is selective and not globally.

* Static assets (from the public folder), and selected routes are cached using the Service Worker.
* Previously visited movie listing pages may be accessible offline with limited functionality.
* Dynamic movie detail pages rely on live API requests and are not cached by default.

As a result:

* Application shell refers to the basic UI structure (layout, navigation, and styling) that loads even when offline.
* Movie detail page may display an offline state when accessed without a network connection or no server is serving the application.

***

**Assumptions & Design Considerations**

* Assumptions:
    * TMDB API responses are consistent and available
    * Users prioritize sorting over search/filter
    * Users may occasionally access the application offline
    * Push notifications are mainly for desktop and Android users

* Design Considerations:
    * Selective caching to balance the offline support and storage usage
    * SafeImage to ensures robust UI even when poster images fail to load
    * Infinite scroll chosen for smooth UX over pagination
    * Next.js & PWA to provides SSR/SSG benefits, offline capability and installable app features
    * Trade-offs considered:
        * Offline support vs storage size
        * Push notifications vs iOS limitations
        * Dynamic routes vs pre-rendering

***

**Data Flow**

1. User loads the app > frontend fetches initial movie list from TMDB API.
2. Movies are displayed as MovieCards in infinite scroll.
3. User select sorting options > frontend reorders movies dynamically.
4. Service Worker caches the fetched movie data for offline access.
5. Push notifications notify users of updates on desktop and mobile devices.

***

**Justification (Why this architecture?)**

* **Separation of concerns**: Frontend handles UI & caching, API handles data.
* **Performance**: Next.js SSR / SSG + PWA ensures fast load and offline browsing.
* **Extensibility**: Sorting, push notifications and future features can be added without redesign.
* **PWA advantages**: Installable on desktop & mobile, offline persistence, real-time notifications (with platform limitations).
* **Caching approach**:
    * Selective caching avoids overusing client storage.
    * To keep the app lightweight, we only cache basic files and pages you have already visited.
    * To ensure the information is always accurate and up to date, movie details are not saved permanently.

***

**State Management Decision**

Global state management library such as Redux was intentionally not introduced in this project.

Reasons:

* To keep it simple because the current application only managing basic page-level logic like sorting and loading.
* Current application does not have any complex shared state or cross-page synchronization required.
* If develop using Redux would be overkill (too much "extra" code) and unnecessary complexity for current needs.

***

**Notes:**
* SafeImage ensures robust poster display in all cases.
* MovieCard uses SafeImage internally.
* Push notifications not applicable for iOS devices.