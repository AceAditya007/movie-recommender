# Movie Recommender

A movie recommender with a Streamlit frontend and a FastAPI backend. It uses TMDB for movie information and posters, and local TF-IDF artifacts for content-based recommendations.

## Features
- Browse movie feeds and search for titles.
- View movie details, posters and recommendations.
- Explore genre-based and content-based recommendations.
## Local setup
1. Create and activate a Python virtual environment.
2. Install dependencies: `pip install -r requirements.txt`.
3. Create a `.env` file containing `TMDB_API_KEY=your_tmdb_api_key`. Keep the key private and do not commit `.env`.
4. Start the backend: `python -m uvicorn main:app --host 127.0.0.1 --port 8000`.
5. In another terminal, start the frontend: `python -m streamlit run app.py`.
6. Open the local URL shown by Streamlit.

The frontend defaults to the local backend. Set `API_BASE` to a reachable backend URL when deploying it separately.

Developed by Aditya Sharma.
