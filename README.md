# State-Aware Adaptive Fitness 

A state-aware fitness web app that adapts workouts based on how your body and mind feel — not just static goals.

🔗 Live Demo: https://state-aware-adaptive-fitness.onrender.com  
*(Note: Demo may be rate-limited due to API usage limits)*

---

## Motivation

Most fitness apps assume consistency.

But real life isn’t consistent.

Energy fluctuates. Stress builds. Burnout happens.

This project explores a simple idea:
> What if your workout plan adapted to your **current state**, not just your long-term goals?

---

## Key Features

### 1. Smart Onboarding
- Captures user profile:
  - Fitness level
  - Weekly goals
  - Available equipment
- Sets the foundation for personalized planning

---

### 2. Burnout Tracker
- Weekly check-in across:
  - Sleep quality
  - Stress level
  - Energy
  - Social connection
  - Enjoyment
- Generates a **burnout score**

---

### 3. AI-Powered Insights
- Converts raw inputs into:
  - Burnout classification (Low / Moderate / High)
  - Trend detection
  - Actionable recovery suggestions

---

### 4. Adaptive Workout Planner
- Dynamically adjusts workouts based on:
  - Burnout level
  - Energy state
  - User preferences
- Example adaptations:
  - High burnout → lighter training / mobility
  - Low burnout → higher intensity workouts

---

### 5. Personalized Workout Plans
- Generates structured routines:
  - Duration-based
  - Equipment-aware
  - Difficulty-adjusted
- Includes guided progression tracking

---

## Tech Stack

### Frontend
- React (Vite)
- Tailwind CSS
- Component-driven UI

### Backend
- FastAPI (Python)
- REST APIs for state tracking and planning

### AI / Logic
- LLM-powered insights for:
  - Burnout interpretation
  - Context-aware recommendations

---

## Local Setup

### 1. Clone the repo
```bash
git clone <your-repo-url>
cd state-aware-adaptive-fitness
```

---

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

---

### 3. Backend Setup
```bash
pip install -r backend/requirements.txt
uvicorn app.main:app --reload --port 8000
```

---

### 4. Environment Variables
```bash
cp backend/.env.example backend/.env
```
Add your API keys if required.

---

## Future Improvements

- Historical trend visualization
- Smarter long-term adaptation (weekly progression)
- Better burnout modeling (ML-based vs rule-based)
- Mobile optimization
- Auth + user profiles

---

## Notes

- The live demo may be **rate-limited** due to API usage constraints
- Intended as a **prototype exploring adaptive fitness + AI integration**

---

## Takeaway

This project is not just about workouts.

It’s about building systems that adapt to **human variability** — not ignore it.
