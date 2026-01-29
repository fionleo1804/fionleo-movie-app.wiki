**Current Limitations:**

* **No Search:** Only sort movies by popularity or rating, but can’t type in a specific name to search yet.
* **Manual Alerts:** Notifications do not trigger automatically.
* **Apple/iOS Issues:** Push notifications don’t work on iPhones/iPads (this is a limit set by Apple, not the app).
* **Need Permission:** Currently did not prompt for enable notification unless you click "Allow" when the browser asks.
* **TMDB Dependent:** If the movie database (TMDB) goes down, the app won't have any new movies to show.

***

**Potential Improvements:**

* **Search & Filters:** Adding a search bar so can find exactly what users looking for.
* **Better Offline Mode:** Making sure every page clicked able to stay offline.
* **Automatic Alerts:** Introduce a Node.js backend "sender" so the app can automatically trigger the notification when new list added.
* **User Accounts:** Introduce user account to save "Favorites" and build a "Watch-list."
* **Smart Suggestions:** Once accounts implemented, the app can start suggesting movies based on what users usually like.