How the architecture is structured and how the system works

* High-level Architecture Diagram: User <--> Frontend (Next.js) <--> Movie API
> The architecture separates the system into 3 main components:
> 1. User (Browser):
>> * Views movie cards rendered by the app.
>> * Interacts with the UI by scrolling through movie lists.
> 2. Frontend (Next.js): 
>> * Handles page rendering (Server-Side Rendering or Static Generation).
>> * Fetches movie data from the API and renders it dynamically.
>> * Displays movie cards with images and basic details.
>> * Allows sorting (e.g., by popularity or release date).
> 3. Movie API (TMDB):
>> * Provides movie metadata: title, poster image, release date, and other details.
