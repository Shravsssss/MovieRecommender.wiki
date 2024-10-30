# Getting Started

## Prerequisites

Before you start using this **App**, ensure you have the following prerequisites installed on your system:

- **Python 3.x**: This project is built using Python, so ensure that Python 3.x is installed on your machine.
- **Flask**: Flask is the primary web framework used in the application.
- **SQLite**: The application uses SQLite as the database for storing user data, watchlists, and recommendations.
- **API Keys**: You will need API keys from OMDB and TMDB to fetch movie information and streaming details.

## Installation

To install and run this **App**, follow the steps below:

1. Clone the repository:

    ```bash
    git clone https://github.com/Shravsssss/MovieRecommender.git
    ```

2. Navigate to the **recommenderapp** directory:

    ```bash
    cd Code/recommenderapp
    ```

3. Install the required Python dependencies:

    ```bash
    pip install -r requirements.txt
    ```

4. Set up your environment by adding the required API keys in `app.py`:

    ```python
    OMDB_API_KEY = 'your_omdb_api_key'
    TMDB_API_KEY = 'your_tmdb_api_key'
    ```

5. Run the Flask application:

    ```bash
    python app.py
    ```

6. Access the application by visiting `http://localhost:5000/` in your web browser.
