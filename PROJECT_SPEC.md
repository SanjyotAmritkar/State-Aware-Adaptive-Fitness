# Project: State-Aware Adaptive Fitness

## Goal
Build a mobile-first web app that connects burnout awareness with workout planning.

## Core idea
The app has two connected modules:

1. Burnout Tracker
- Weekly 2-minute check-in
- Inputs: sleep, stress, energy, social connection, enjoyment
- Store historical data for multiple weeks
- Analyze burnout trend over time
- Output burnout risk score and short micro-interventions

2. Adaptive Workout Planner
- Inputs: muscle group, duration, difficulty, equipment
- Generate a structured workout plan
- Show exercise GIFs using ExerciseDB API
- If burnout is elevated, automatically reduce difficulty and volume

## Core bridge
Burnout score from module 1 directly affects workout generation in module 2.

## MVP features
- Onboarding page
- Weekly burnout check-in form
- Burnout result card
- Workout planner form
- Generated workout screen
- Burnout-aware workout adjustment banner
- Local history storage
- Mobile-first clean UI

## LLM use
Use Claude API for:
- burnout analysis
- workout generation
- later: personal pattern extraction

## Backend
FastAPI preferred

## Frontend
React + Tailwind CSS

## Storage
Start with browser localStorage for frontend persistence
Can later add backend persistence if needed

## Constraints
- Not a medical diagnostic tool
- Must include disclaimer
- Outputs should be structured JSON
- Keep code modular and production-like