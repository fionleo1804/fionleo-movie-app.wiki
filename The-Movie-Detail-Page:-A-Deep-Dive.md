The detail page acts as an information hub, while the homepage is optimized for quick browsing. The goal was to provide rich, accurate data without sacrificing speed or usability.

**Key Design Decisions**
* Performance first: Users expect instant loading, so I avoided spinner-heavy experiences that could increase bounce rates.
* Localization: Age ratings and language names are localized (especially for Malaysia) to reduce cognitive load.
* Cultural accuracy: Original titles are shown alongside localized titles to respect international films.

**Key Technical Highlights**
* Efficient data fetching: Used TMDb’s append_to_response to retrieve all required release and rating data in a single API call, improving performance and reducing timeouts.
* Localized content handling:
> * Display both original and local titles when they differ.
> * Convert language codes (e.g. EN, FR) into full names using browser APIs.
* Reliable age ratings: Implemented a fallback logic—Malaysia → US → other regions—so users always see a valid certification.

**Challenges & Solutions**
* Inconsistent data: Cleaned and validated API data to remove empty or “Not Rated” values before displaying it.
* Large API responses: Trimmed the server response to only what the UI needs, reducing payload size.
* SSR reliability: Added timeouts and fallbacks so the page still loads gracefully if an API is slow.

**Result**
The page delivers fast, fully localized, and reliable information at first load, creating a smooth transition from casual browsing to detailed exploration.