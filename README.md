# Google Maps AI — Full-Stack Intelligent Travel Planning System

**Project:** An Intelligent Agent-Based Travel Planning and Road Trip Recommendation System  
**Default Region & Currency:** India • INR (`₹`)  
**Current Mode:** **DEMO MODE** (works immediately with **no API keys** — switches cleanly to **LIVE Google ADK + Google Maps MCP** when keys are added!)  
**Demo Login Account:** `demo@googlemapsai.in` / `DemoPass@123`

---

## What Is Included

```text
Google maps AI/
├── google-maps-ai.html          # Standalone HTML app (double-click to open immediately!)
├── docker-compose.yml           # Full-stack Docker: PostgreSQL 16 + FastAPI + Next.js
├── render.yaml                  # 1-click Render deployment blueprint (FastAPI + Postgres)
├── README.md                    # Complete setup & deployment guide
├── backend/                     # Python + FastAPI + Pydantic v2 + SQLAlchemy + JWT Auth
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── .env.example
│   ├── app/
│   │   ├── main.py              # REST API + serves built-in web UI at /app
│   │   ├── schemas.py           # Pydantic v2 validation schemas
│   │   ├── core/
│   │   │   ├── config.py        # Settings loader
│   │   │   └── security.py      # PBKDF2-SHA256 hashing + HS256 JWT + ownership auth
│   │   ├── db/
│   │   │   ├── models.py        # User, Trip, FavoritePlace ORM models
│   │   │   └── database.py      # PostgreSQL first, automatic SQLite local fallback
│   │   ├── services/
│   │   │   └── travel_agent.py  # NL parser, itinerary generator, refiner, ADK/MCP hook
│   │   └── static/
│   │       └── index.html       # Full web UI (Login + Google Map/Leaflet + AI Chat)
│   └── tests/
│       ├── test_health.py       # Health, Demo Mode & /app HTML smoke tests
│       └── test_api_full.py     # Auth, ownership isolation, planner, CRUD integration tests
└── frontend/                    # Next.js 15 + React 19 + TypeScript + Tailwind
    ├── Dockerfile
    ├── vercel.json
    └── src/
        ├── app/page.tsx         # Travel Planner Dashboard
        ├── app/login/page.tsx   # Login & Sign-Up Page
        ├── components/RouteMap.tsx  # Dual-engine Google Maps JS API / SVG Route Map
        ├── lib/api.ts           # Typed API client
        └── types/travel.ts      # TypeScript interfaces
```

---

## Option 1: Open the Standalone HTML App Right Now (Zero Setup)

Double-click **`google-maps-ai.html`** in the project folder to open it in any browser!
It includes:
- Login & Sign-Up page with **1-Click Demo Login** (`demo@googlemapsai.in` / `DemoPass@123`)
- Interactive **route map** with numbered markers and polyline (Leaflet/OSM in Demo Mode, offline SVG fallback, AND optional live **Google Maps JS API** via the **Map Key** button!)
- **Open in Google Maps ↗** directions deep-link
- Natural-language road-trip planner + conversational AI refinement chat
- Saved Trips, Favorite Places, Preferences, and Architecture / 5 Objectives tab

---

## Option 2: Run the Full FastAPI Backend + Built-in Web UI (Recommended)

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open in your browser:
- **Full Interactive Web App:** http://localhost:8000/app
- **Swagger API Docs:** http://localhost:8000/docs
- **Health Check:** http://localhost:8000/api/health

> **Note:** If Docker PostgreSQL is not running yet, the backend automatically falls back to a local SQLite database (`backend/google_maps_ai.db`) and clearly reports `"database_engine": "sqlite"` in `/api/health`.

Run the automated test suite:
```powershell
cd backend
.\.venv\Scripts\pytest.exe -v
```

---

## Option 3: Run Full Stack with Docker Compose (PostgreSQL 16 + FastAPI + Next.js)

```powershell
docker compose up --build -d
```

- Next.js Frontend: http://localhost:3000
- FastAPI Built-in HTML App: http://localhost:8000/app
- FastAPI Swagger Docs: http://localhost:8000/docs
- PostgreSQL 16: `localhost:5432`

---

## Option 4: Run Next.js Frontend Separately (Requires Node.js 20+)

```powershell
cd frontend
npm install
npm run dev
```

Open http://localhost:3000 (and http://localhost:3000/login).

---

## Switching from Demo Mode to Live Google ADK + Google Maps MCP

1. **Gemini API Key:** Get one from https://aistudio.google.com/ and set `GOOGLE_API_KEY` in `backend/.env`.
2. **Google Maps Keys:** In Google Cloud Console (enable Billing + set a ₹100 budget alert):
   - Backend key restricted to `mapstools.googleapis.com` → `GOOGLE_MAPS_SERVER_API_KEY` in `backend/.env`.
   - Frontend browser-restricted key for **Maps JavaScript API** + **Directions API** → `GOOGLE_MAPS_BROWSER_API_KEY` in `backend/.env` and `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` in `frontend/.env.local`.
3. Uncomment `google-adk>=1.0.0` in `backend/requirements.txt` and reinstall.
4. Set `DEMO_MODE=false` in `backend/.env` and restart the server.

---

## Cloud Deployment

### Backend + Database + Built-in Web App → Render
1. Push this folder to GitHub.
2. On https://render.com/, click **New → Blueprint** and select this repository (`render.yaml` is already configured!).
3. Once deployed, your live app is immediately accessible at `https://<your-service>.onrender.com/app` and API docs at `/docs`.

### Next.js Frontend → Vercel
1. On https://vercel.com/, import this repository and set **Root Directory** to `frontend`.
2. Add environment variables:
   - `NEXT_PUBLIC_API_URL` = `https://<your-render-backend>.onrender.com`
   - `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` = *(optional browser-restricted Maps JS key)*
3. Update `FRONTEND_URL` on Render to your deployed Vercel URL.
