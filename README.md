# TradeTrack

TradeTrack is a lightweight trade journaling application for tracking executions, tags, and basic performance metrics.

## Stack
- Frontend: React + TypeScript (Vite)
- Backend: FastAPI + SQLAlchemy + Alembic
- Database: PostgreSQL
- Auth: JWT access tokens
- Tests: pytest (backend), Vitest (frontend)
- Orchestration: Docker Compose

## Quick start (Docker)
```bash
docker compose up --build
```

- Web UI: http://localhost:5174
- API: http://localhost:8001
- API Docs: http://localhost:8001/docs

## Local development

### Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
uvicorn app.main:app --reload --port 8001
```

### Frontend
```bash
cd frontend
npm install
npm run dev -- --port 5174
```

## Tests
```bash
cd backend
pytest -q
```

```bash
cd frontend
npm test
```
