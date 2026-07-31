# CineVerse AI

An intelligent movie discovery platform powered by a Machine Learning recommendation engine.

![CineVerse AI](https://img.shields.io/badge/CineVerse-AI-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104-green)
![React](https://img.shields.io/badge/React-18-blue)
![Python](https://img.shields.io/badge/Python-3.12-yellow)

## Features

- **AI-Powered Recommendations**: Content-based recommendation system using TF-IDF and cosine similarity
- **Intelligent Search**: Fuzzy search with smart matching for movie titles
- **Conversational AI**: Natural language processing for personalized recommendations
- **Movie Analytics**: Comprehensive analytics dashboard with visualizations
- **Movie Comparison**: Compare movies across multiple metrics
- **Recommendation History**: Track your recommendation journey
- **Watchlist & Favorites**: Save movies for later (local storage)

## Technology Stack

### Backend
- **FastAPI**: Modern, fast web framework for building APIs
- **Python 3.12**: Core programming language
- **Pandas & NumPy**: Data manipulation and analysis
- **Scikit-learn**: Machine learning library for TF-IDF and similarity
- **Joblib**: Model serialization and caching

### Frontend (Lovable Generated)
- **React**: UI framework
- **TypeScript**: Type-safe JavaScript
- **Vite**: Build tool and dev server
- **Tailwind CSS**: Utility-first CSS framework
- **Shadcn UI**: Beautiful component library
- **Framer Motion**: Animation library
- **Recharts**: Data visualization
- **Lucide Icons**: Icon library

### Machine Learning
- **Content-Based Filtering**: TF-IDF vectorization
- **Cosine Similarity**: Similarity measurement
- **Dataset**: TMDB 5000 Movie Dataset

## Project Structure

```
cineverse-ai/
├── backend/                    # FastAPI Backend
│   ├── app/
│   │   ├── main.py            # Application entry point
│   │   ├── config.py          # Configuration
│   │   ├── routes/            # API endpoints
│   │   ├── services/          # Business logic
│   │   ├── recommender/       # ML engine
│   │   ├── ai/                # NLP components
│   │   ├── schemas/           # Pydantic models
│   │   └── utils/             # Utilities
│   ├── models/                # Trained ML models
│   ├── dataset/               # Raw datasets
│   ├── storage/               # User data storage
│   ├── requirements.txt       # Python dependencies
│   └── prepare_dataset.py     # Model training script
├── frontend/                   # React Frontend (Lovable)
│   ├── src/
│   │   ├── services/
│   │   │   └── api.ts         # API service layer
│   │   └── ...
│   └── ...
└── README.md                  # This file
```

## Quick Start

### Prerequisites
- Python 3.12+
- Node.js 18+
- npm or yarn

### Backend Setup

1. **Navigate to backend directory**:
```bash
cd backend
```

2. **Create virtual environment**:
```bash
python -m venv venv
```

3. **Activate virtual environment**:
```bash
# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

4. **Install dependencies**:
```bash
pip install -r requirements.txt
```

5. **Prepare dataset and models**:
```bash
# Copy dataset files to backend/dataset/
# tmdb_5000_movies.csv
# tmdb_5000_credits.csv

# Run the preparation script
python prepare_dataset.py
```

6. **Start the backend server**:
```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The backend API will be available at `http://localhost:8000`

API Documentation: `http://localhost:8000/docs`

### Frontend Setup (Lovable Integration)

1. **Generate frontend with Lovable**:
   - Use the Lovable platform to generate the React frontend
   - Import the API service from `frontend/src/services/api.ts`

2. **Configure environment variables**:
   Create `.env` file in frontend directory:
```env
VITE_API_URL=http://localhost:8000
```

3. **Install dependencies**:
```bash
cd frontend
npm install
```

4. **Start the frontend dev server**:
```bash
npm run dev
```

The frontend will be available at `http://localhost:5173`

## API Endpoints

### Recommendations
- `POST /api/recommend` - Get movie recommendations
- `GET /api/history` - Get recommendation history
- `DELETE /api/history` - Clear history

### Movies
- `GET /api/movies/search` - Search movies
- `GET /api/movies/{movie_name}` - Get movie details

### Analytics
- `GET /api/analytics/genres` - Genre distribution
- `GET /api/analytics/revenue` - Revenue by genre
- `GET /api/analytics/popularity` - Popularity by genre
- `GET /api/analytics/ratings` - Rating distribution
- `GET /api/analytics/runtime` - Runtime distribution
- `GET /api/analytics/directors` - Top directors
- `GET /api/analytics/languages` - Language distribution

### Chat
- `POST /api/chat` - Conversational recommendations

### Compare
- `POST /api/compare` - Compare movies

### System
- `GET /api/summary` - System statistics
- `GET /health` - Health check

## ML Model Details

The recommendation system uses:

1. **Feature Extraction**:
   - Genres
   - Keywords
   - Cast (top 3)
   - Director

2. **TF-IDF Vectorization**:
   - Converts combined features to numerical vectors
   - Weights important terms higher

3. **Cosine Similarity**:
   - Measures similarity between movie vectors
   - Returns similarity scores (0-1)

4. **Recommendation Flow**:
   ```
   User Input → Fuzzy Search → Movie Index → 
   Similarity Vector → Sort → Top N → Explanation
   ```

## Frontend Integration

The frontend API service (`frontend/src/services/api.ts`) provides:

```typescript
// Get recommendations
const recommendations = await getRecommendations("Inception");

// Search movies
const results = await searchMovies("Avatar", 10);

// Get movie details
const details = await getMovieDetails("The Dark Knight");

// Get analytics
const genreData = await getGenreAnalytics();

// Chat with AI
const chatResponse = await sendChatMessage("Recommend funny movies");

// Compare movies
const comparison = await compareMovies(["Inception", "Interstellar"]);
```

## Deployment

### Backend Deployment (Render)

1. **Create a Render account** at [render.com](https://render.com)

2. **Create a new Web Service**:
   - Connect your GitHub repository
   - Select the backend directory
   - Configure build command:
     ```bash
     pip install -r requirements.txt
     ```
   - Configure start command:
     ```bash
     uvicorn app.main:app --host 0.0.0.0 --port $PORT
     ```
   - Add environment variables:
     - `PORT`: 8000

3. **Deploy** - Render will automatically deploy on push

### Frontend Deployment (Render Static Site)

1. **Create a new Static Site** on Render

2. **Configure build**:
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Add environment variable:
     - `VITE_API_URL`: Your backend URL

3. **Deploy**

### Environment Variables

**Backend (.env)**:
```env
PORT=8000
LOG_LEVEL=INFO
```

**Frontend (.env)**:
```env
VITE_API_URL=https://your-backend-url.onrender.com
```

## Development

### Backend Development

```bash
cd backend
source venv/bin/activate  # or venv\Scripts\activate on Windows
uvicorn app.main:app --reload
```

### Frontend Development

```bash
cd frontend
npm run dev
```

## Troubleshooting

**Backend won't start**:
- Check if port 8000 is already in use
- Verify Python dependencies are installed
- Check model files exist in `backend/models/`

**Models not loading**:
- Ensure `movie_list.pkl` and `similarity.pkl` are in `backend/models/`
- Run `python prepare_dataset.py` to regenerate models

**CORS errors**:
- Add your frontend URL to `CORS_ORIGINS` in `backend/app/config.py`

**Frontend can't connect to backend**:
- Verify backend is running
- Check `VITE_API_URL` in frontend `.env`
- Ensure CORS is configured correctly

## Dataset

The TMDB 5000 Movie Dataset contains:
- 5000 movies with metadata
- Genres, keywords, cast, crew
- Budget, revenue, ratings
- Release dates, popularity

Download from: [Kaggle TMDB Dataset](https://www.kaggle.com/tmdb/tmdb-movie-metadata)

## License

This project is for educational purposes. The TMDB dataset is provided by The Movie Database (TMDB).

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Acknowledgments

- TMDB for the movie dataset
- FastAPI for the excellent web framework
- The open-source community for the amazing tools and libraries

## Contact

For questions or support, please open an issue on GitHub.

---

**Built with ❤️ using FastAPI, React, and Machine Learning**
