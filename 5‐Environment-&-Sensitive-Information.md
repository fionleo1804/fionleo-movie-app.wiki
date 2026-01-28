* All the sensitive information like TMDB API Keys, PWA keys, etc. are stored in a .env / .env.local and is never hardcoded.

**Why:**
* Prevents exposing secrets in source code.
* Allows different keys for development, staging and production.
* Follow best practices for secure

* .env / .env.local files are included in .gitignore to prevent committing secrets.