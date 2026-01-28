**Purpose**

The goal to show how popular movie applications (like TGV or GSC) influence the way I design the products. Here are the main components we're looking at:

1. MovieCard Component

* To display the movie at a glance on listing page
* Design elements adopted:
    * Poster image
    * Movie title
    * Quick "Book Now" call-to-action (CTA)
* Implementation:
    * Above elements are displayed in a card layout
    * SafeImage component ensures fallback for missing / broken poster URLs
    * Designed for responsive layout using Tailwind CSS

2. Movie Detail Page

* To display additional information for selected movie
* Design elements adopted:
    * Extended metadata (runtime, release date, age guidance)
* Implementation:
    * Fetches movie details dynamically from TMDB API
    * Layout inspired by both GSC/TGV for clear hierarchy of information
    * Not cached by default; relies on live API requests

**Takeaway**

* Only MovieCard and Detail Page design choices were influenced by real-world applications.
* Other features were originally implementations based on project requirements, demonstrating design consideration and technical execution.


