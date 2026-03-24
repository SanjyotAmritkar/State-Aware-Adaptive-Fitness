# State-Aware Adaptive Fitness

Mobile-first web app that connects burnout awareness with workout planning.

## Stack
- Frontend: React + Vite + Tailwind CSS
- Backend: FastAPI

## Local setup

### Frontend
1. Install dependencies:
   - `cd frontend`
   - `npm install`
2. Start dev server:
   - `npm run dev`

### Backend
1. Create and activate a virtual environment (recommended).
2. Install dependencies:
   - `pip install -r backend/requirements.txt`
3. Start API server:
   - `uvicorn app.main:app --reload --port 8000`

## Environment variables
Copy the example file and fill in values:
- `cp backend/.env.example backend/.env`

## Notes
- This is a scaffold only; business logic is intentionally minimal.
- Includes placeholder pages and API routes.
