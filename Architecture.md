## Architecture

This **Movie Recommender App's** architecture is designed to provide modular functionality for user authentication, movie recommendation, watchlist management, and movie filtering. It uses Flask as the web framework, SQLite for database management, and APIs to fetch real-time movie data.

### Key Components

- **User Authentication**: Users can register, log in, and manage their profiles. Passwords are securely hashed using `werkzeug.security`.
- **Recommendation Engine**: Collaborative filtering algorithms are used to recommend movies based on the user’s preferences or past ratings.
- **Watchlist Management**: Users can add movies to their watchlist and view or remove them as needed, and share them as well.
- **Movie Filtering**: Users can filter movies based on genres and IMDb ratings to find their desired content.
- **API Integration**: The app integrates with the OMDB and TMDB APIs to fetch movie ratings, genres, reviews, and available streaming platforms.

### Folder Structure

```bash

│
├── recommenderapp/
│   ├── app.py                  # Main Flask application
│   └── templates/              # HTML templates for the front-end
│       ├── landing_page.html   # Main template structure
│       ├── login.html          # Login page
│       ├── register.html       # Registration page
│       ├── profile.html        # User profile page
│       ├── watchlist.html      # Watchlist management page
│       ├── history.html        # Recommendation history page
│       └── success.html        # Success page
│   ├── tmdb_utils.py           # Utility functions to fetch movie data from TMDB
│   ├── search.py               # Search functionality for movie titles
│   └── filter.py               # Logic for filtering movies by rating or genre
├── prediction_scripts/         # Movie recommendation logic and collaborative filtering
│   └── item_based.py           # Item-based collaborative filtering for recommendations


```

