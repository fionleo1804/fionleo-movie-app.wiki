The Movie Detail page (page_movie_detail.tsx) is a server-rendered component that provides deep insights into a specific title.

* Server-Side Fetching: Fetches data on the server with a 3600-second revalidation period to ensure speed and SEO efficiency.
* Certification Intelligence: Automatically parses and styles age ratings (e.g., coloring "18+" ratings in red).
* Dynamic Routing: Uses Next.js dynamic routes to handle individual movie IDs.
* Enhanced Metadata: Leverages `append_to_response=release_dates` from TMDB to show region-specific ratings.