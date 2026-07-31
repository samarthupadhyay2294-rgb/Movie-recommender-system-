# Movie Recommender System

A content-based movie recommendation system built with the TMDB 5000 Movie Dataset. Given a movie title, it suggests the 5 most similar movies based on genre, keywords, cast, and crew.

## How It Works

1. **Data Merging** — The TMDB movies and credits datasets are merged on `title`, keeping `movie_id`, `title`, `overview`, `genres`, `keywords`, `cast`, and `crew`.
2. **Feature Extraction** — Genres and keywords are parsed from JSON-like strings; only the top 3 cast members and the director are kept.
3. **Tag Creation** — `overview`, `genres`, `keywords`, `cast`, and `crew` are combined into a single `tags` column (spaces removed from multi-word names to keep them as single tokens, e.g. `SamWorthington`).
4. **Vectorization** — `tags` are vectorized using `CountVectorizer` (top 5000 features, English stop words removed).
5. **Similarity** — Cosine similarity is computed between all movie vectors, producing a similarity matrix.
6. **Recommendation** — For a given movie, the 5 most similar titles (by cosine similarity) are returned.

## Project Structure

```
├── movie.ipynb              # Full data processing + model-building notebook
├── movie_list.pkl           # Processed movie DataFrame (title, tags, etc.)
├── similarity.pkl           # Precomputed cosine similarity matrix (not tracked in git — see below)
├── tmdb_5000_movies.csv     # Raw TMDB movies dataset
└── tmdb_5000_credits.csv    # Raw TMDB credits dataset
```

## Getting Started

### Prerequisites
- Python 3.8+
- pandas, numpy, scikit-learn

```bash
pip install pandas numpy scikit-learn
```

### Run the notebook

Open `movie.ipynb` and run all cells. This will:
- Load and merge the raw CSV datasets
- Build the `tags` feature and similarity matrix
- Save `movie_list.pkl` and `similarity.pkl` for reuse

### Get recommendations

```python
import pickle

movies = pickle.load(open('movie_list.pkl', 'rb'))
similarity = pickle.load(open('similarity.pkl', 'rb'))

def recommend(movie):
    index = movies[movies['title'] == movie].index[0]
    distances = sorted(list(enumerate(similarity[index])), reverse=True, key=lambda x: x[1])
    for i in distances[1:6]:
        print(movies.iloc[i[0]].title)

recommend('Gandhi')
```

## Note on `similarity.pkl`

This file is a large (~176 MB) precomputed matrix and exceeds GitHub's 100 MB file size limit, so it isn't tracked in this repository. Regenerate it locally by running `movie.ipynb` end-to-end — it will be recreated from the raw CSVs in a few minutes.

## Dataset

This project uses the [TMDB 5000 Movie Dataset](https://www.kaggle.com/tmdb/tmdb-movie-metadata) from Kaggle, containing metadata for 5000 movies including genres, keywords, cast, crew, budget, and revenue.

## License

This project is for educational purposes. The TMDB dataset is provided by The Movie Database (TMDB).
