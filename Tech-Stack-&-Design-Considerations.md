The choice of technology was driven by the need for scalability, performance, and developer efficiency.

1. Next.js

> Provides built-in Server-Side Rendering (SSR) for better SEO and faster initial page loads compared to standard React. It also offers Image Optimization and file-based routing.

2. TypeScript

> Ensures Type Safety, catching 15% of common bugs at compile-time. It makes the codebase maintainable by defining strict interfaces for Movie data.

3. Tailwind CSS

> Enables Rapid Prototyping through utility classes, eliminating the need to write custom CSS from scratch. It ensures a consistent design system while keeping the final CSS bundle small.

**Key Assumptions & Design Decisions**

* Client vs. Server: Interactive elements like the movie list use "use client" for state management (sorting, infinite scroll). Static-heavy detail pages use Server Components for performance.
* Resilience: The SafeImage component was designed to prevent "broken image" icons, which is critical when relying on third-party APIs like TMDB.
* Performance: AbortControllers are used in server-side fetches to prevent long-hanging requests from blocking the main thread.