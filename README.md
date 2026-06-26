# GameRec AI

GameRec AI is a Steam game recommendation engine with content-based filtering, exploratory notebooks, optional LLM explanations, and a Streamlit dashboard.

## Project Structure

```text
data/
  raw/              original downloaded CSVs, never edited
  processed/        cleaned and feature-engineered CSVs
  sample/           small sample dataset for fast testing
notebooks/          EDA and modeling experiments
src/                reusable data, recommender, and LLM code
app/                Streamlit app
models/             saved TF-IDF vectorizer and matrix
tests/              pytest coverage
```

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Optional: copy `.env.example` to `.env` and add `GEMINI_API_KEY` for AI explanations. Without an API key, the app uses local fallback explanations.

## Data

Download the Steam Games Dataset from Kaggle and place it here:

```text
data/raw/steam_games.csv
```

The project also includes `data/sample/sample_games.csv`, so the app and tests work before the full Kaggle CSV is added.

## Prepare Data And Model

```bash
python -m src.data_processing
python -m src.recommender
```

This creates:

```text
data/processed/games_clean.csv
models/tfidf_matrix.pkl
```

## Run The App

```bash
streamlit run app/main.py
```

Open the local URL Streamlit prints in your terminal. Use the main page's "Prepare data and model" button if you have not run the preprocessing scripts yet.

## Test

```bash
pytest
```

## How It Works

The content recommender combines Steam tags, genres, and descriptions into a text feature, vectorizes it with TF-IDF, then ranks games by cosine similarity. The LLM utility can generate recommendation explanations when Gemini is configured.

## Deployment

Push the repo to GitHub, create a Streamlit Cloud app, set the main file path to `app/main.py`, and add `GEMINI_API_KEY` under Streamlit secrets if you want LLM explanations in production.
