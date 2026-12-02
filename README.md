# ⚡ AIOps Copilot v2.0
### AI-Powered Intelligent Incident Resolution Platform

---

## Project Structure

```
aiops-copilot/
├── backend/
│   ├── main.py              # FastAPI app, all REST endpoints
│   ├── model.py             # ML category + severity prediction
│   ├── vector_search.py     # FAISS semantic similarity engine
│   ├── database.py          # In-memory incident store
│   ├── requirements.txt     # Python dependencies
│   ├── Dockerfile           # Docker image
│   └── dataset/
│       └── incidents.csv.xlsx   # Training + knowledge base data
│
├── frontend/
│   ├── index.html           # Main HTML (6-tab SPA)
│   ├── style.css            # Full dark-theme CSS
│   └── script.js            # All JS — API calls, charts, routing
│
├── docker-compose.yml       # Full stack deployment
├── nginx.conf               # Frontend serving + API proxy
└── README.md
```

---

## Quick Start (Local)

### 1. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies (~5 min first time, downloads ML models)
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY
# Get key from: https://console.anthropic.com
```

### 2. Add Your Dataset

Place your `incidents.csv.xlsx` in `backend/dataset/`.

Required columns:
| Column        | Description                        | Example                           |
|---------------|------------------------------------|-----------------------------------|
| `description` | Incident text                      | "DB connection pool exhausted"    |
| `category`    | Category label                     | Database, Network, Application    |
| `solution`    | Resolution steps                   | "1. Restart... 2. Check..."       |
| `priority`    | Severity                           | p1, p2, p3                        |

Minimum 50 rows recommended for good ML accuracy.

### 3. Run Backend

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

API is available at:
- `http://localhost:8000` — Health check
- `http://localhost:8000/docs` — Swagger UI (interactive)
- `http://localhost:8000/redoc` — ReDoc documentation

### 4. Run Frontend

```bash
cd frontend
python -m http.server 3000
# Open http://localhost:3000
```

Or simply open `frontend/index.html` directly in a browser.

---

## API Endpoints

| Method | Endpoint          | Description                                      |
|--------|-------------------|--------------------------------------------------|
| GET    | `/`               | Health check                                     |
| POST   | `/analyze`        | **Main AI analysis endpoint**                    |
| GET    | `/incidents`      | List incidents (with filters + pagination)       |
| GET    | `/incidents/{id}` | Get single incident                              |
| POST   | `/incidents`      | Create new incident ticket                       |
| GET    | `/stats`          | Dashboard KPI statistics                         |
| GET    | `/search?q=`      | Semantic similarity search                       |
| GET    | `/categories`     | List available categories                        |

### Example: Analyze an Incident

```bash
curl -X POST http://localhost:8000/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Production PostgreSQL connection pool exhausted, app returning 503 errors"
  }'
```

Response:
```json
{
  "incident_text": "Production PostgreSQL...",
  "predicted_category": "Database",
  "predicted_severity": "P1-Critical",
  "category_probabilities": {"Database": 0.87, "Application": 0.08, ...},
  "similar_incident": "PostgreSQL max_connections reached...",
  "historical_solution": "1. Implement PgBouncer...",
  "similarity_score": 0.94,
  "root_cause": "Connection pool exhausted due to connection leak in v2.4.1...",
  "immediate_steps": ["Check active connections", "Kill idle connections", ...],
  "prevention_measures": ["Implement PgBouncer", "Add connection limit alerts", ...],
  "escalation_path": "Database Team → Engineering Lead",
  "estimated_eta": "20-30 minutes",
  "model_used": "claude-sonnet-4-20250514"
}
```

---

## Docker Deployment

```bash
# Copy and configure environment
cp backend/.env.example backend/.env
# Add ANTHROPIC_API_KEY to backend/.env

# Build and start everything
docker-compose up -d --build

# Frontend: http://localhost:3000
# Backend:  http://localhost:8000
# API docs: http://localhost:8000/docs

# View logs
docker-compose logs -f backend

# Stop
docker-compose down
```

---

## Tech Stack

| Layer      | Technology                                               |
|------------|----------------------------------------------------------|
| Frontend   | Vanilla HTML/CSS/JS, custom dark UI, SVG charts          |
| Backend    | FastAPI, Python 3.11, Uvicorn                            |
| AI         | Claude claude-sonnet-4-20250514 (Anthropic)                        |
| ML         | scikit-learn, TF-IDF + Logistic Regression               |
| NLP        | sentence-transformers (`all-MiniLM-L6-v2`)               |
| Vector DB  | FAISS (IndexFlatIP — cosine similarity)                  |
| Data       | pandas, openpyxl                                         |
| Deployment | Docker, docker-compose, nginx                            |

---

## How the AI Analysis Works

```
User submits incident text
         │
         ▼
┌─────────────────────────┐
│  1. ML Category Model   │  TF-IDF + LogisticRegression
│     predict_category()  │  → "Database", "Network", etc.
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  2. Severity Scoring    │  Keyword-weighted rules
│     predict_severity()  │  → P1-Critical / P2-Major / P3-Minor
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  3. Vector Search       │  sentence-transformers + FAISS
│   search_similar()      │  → Top-1 historical incident + solution
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  4. Claude AI Analysis  │  claude-sonnet-4-20250514
│   Structured JSON out   │  → root_cause, steps, prevention,
│                         │    escalation, ETA
└─────────────────────────┘
         │
         ▼
    JSON Response to Frontend
```

---

## Customization

### Add new incident categories
Edit `SEVERITY_RULES` in `model.py` and retrain by deleting `models/category_model.pkl`.

### Change AI model
In `main.py`, update:
```python
model="claude-sonnet-4-20250514"  # Change to claude-opus-4-20250514 for higher quality
```

### Switch to PostgreSQL
In `database.py`, replace the in-memory store with SQLAlchemy:
```python
from sqlalchemy.ext.asyncio import create_async_engine
DATABASE_URL = os.getenv("DATABASE_URL")
```

---

## License

MIT — free to use and modify for enterprise projects.
