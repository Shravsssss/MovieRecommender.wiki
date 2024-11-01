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

├── Code
│   ├── __init__.py
│   ├── prediction_scripts
│   │   └── item_based.py
│   ├── recommenderapp
│   │   ├── app.py
│   │   ├── experiment_results
│   │   ├── filter.py
│   │   ├── search.py
│   │   ├── templates
│   │   │   ├── history.html
│   │   │   ├── landing_page.html
│   │   │   ├── login.html
│   │   │   ├── profile.html
│   │   │   ├── register.html
│   │   │   ├── success.html
│   │   │   └── watchlist.html
│   │   └── tmdb_utils.py
│   └── text based approach
├── asset
├── data
│   ├── movies.csv
│   └── ratings.csv
├── requirements.txt
├── setup.py
└── test
    ├── README.md
    ├── test_authentication.py
    ├── test_filter.py
    ├── test_history.py
    ├── test_movies.py
    ├── test_search.py
    ├── test_watchlist.py
    └── tests.py
```

