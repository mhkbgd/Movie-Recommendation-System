# Movie Recommendation System

A content-based movie recommender with a [Streamlit](https://streamlit.io/) web interface. Pick
a movie you like, choose how many suggestions you want (1 to 10), and the app shows the most
similar movies with their posters, TMDB user rating and a link to each movie's TMDB page.

Made by **Md Golam Rassel Lincoln** ([@rassel25](https://github.com/rassel25)).

## How it works

1. **Data collection** (`Data_Collection_colab.ipynb`, `Data_collection_jupiter.ipynb`):
   downloads the 10,000 top-rated movies from the [TMDB API](https://developer.themoviedb.org/)
   with their overview, genres, keywords, cast and crew, and saves them as Feather files.
2. **Model** (`movie_model_using_Tf_idf_technique.ipynb`): combines that text per movie,
   tokenizes and stems it with NLTK, turns it into vectors with scikit-learn's
   `TfidfVectorizer` (top 10,000 words, English stop words removed), and computes the
   cosine similarity between every pair of movies.
3. **App** (`app.py`): loads the movie list and the similarity matrix, sorts the other
   movies by similarity to the one you picked, and fetches posters and ratings from TMDB.

## Tech stack

- Python, pandas, NumPy
- NLTK (tokenizing, Snowball stemming) and scikit-learn (TF-IDF, cosine similarity)
- Streamlit for the web app
- TMDB API for movie data, posters and ratings

## Files

| File | What it is |
| --- | --- |
| `app.py` | The Streamlit app |
| `movie_list.pkl` | Movie IDs, titles and processed text (10,000 movies) |
| `similarity_angle.pkl` | 10,000 × 10,000 cosine similarity matrix (about 800 MB, stored with Git LFS) |
| `*.feather` | Raw and cleaned datasets from the data collection notebooks |
| `*.ipynb` | Data collection and model notebooks |

## Running locally

You need Python 3.9 or newer, [Git LFS](https://git-lfs.com/) and a free
[TMDB API key](https://www.themoviedb.org/settings/api).

1. **Clone with Git LFS.** `similarity_angle.pkl` is stored with Git LFS. Without it you get a
   small text pointer file instead and the app can't start.

   ```bash
   git lfs install
   git clone https://github.com/mhkbgd/Movie-Recommendation-System.git
   cd Movie-Recommendation-System
   git lfs pull
   ```

2. **Install the dependencies** (a virtual environment is recommended).

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Add your TMDB API key.** Copy the example secrets file and paste your key into it:

   ```bash
   cp .streamlit/secrets.toml.example .streamlit/secrets.toml
   ```

   Or set it as an environment variable instead: `export TMDB_API_KEY=your_key`.

4. **Start the app.**

   ```bash
   streamlit run app.py
   ```

   It opens at <http://localhost:8501>. The first load takes a few seconds while the
   similarity matrix is read into memory (it needs about 1 GB of RAM).

## Re-running the notebooks

The notebooks need extra packages: `pip install nltk scikit-learn pyarrow jupyter`. Put your TMDB
key where they say `YOUR_TMDB_API_KEY`. Collecting all 10,000 movies makes thousands of API calls,
so it takes a while.
