The Homepage is designed for high-energy movie browsing:
* **Infinite Scroll**: Implemented "Load when scrolled to bottom" to satisfy the data fetching requirement. This keeps the experience fluid and modern.
* **Pull-to-Refresh**: Integrated a pull-down mechanism in the Client Component. I ensured that refreshing resets the page counter to `1` to prevent data duplication.
* **State Logic**: I used `useCallback` to memoize fetch functions, preventing unnecessary re-renders and ensuring the Infinite Scroll doesn't trigger accidental duplicate API calls.