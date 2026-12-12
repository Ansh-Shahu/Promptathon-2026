# HVAC Predictive Maintenance Platform

Failure-risk prediction for commercial HVAC chillers: a FastAPI service that scores sensor readings, a React dashboard that shows them, and a fallback risk engine for when the ML model is unavailable. Built by a team of five at Promptathon 2026.

## What it does
- Accepts a chiller sensor reading (vibration, temperatures, pressures, power, oil pressure, runtime hours, ambient temperature)
- Returns a failure risk score (0 to 1), an anomaly flag (risk of 0.70 or higher), and a maintenance alert
- Saves every reading and prediction to SQLite and shows them on a React dashboard

## Tech stack
- **Backend:** Python, FastAPI, Pydantic v2, SQLAlchemy, SQLite
- **ML:** scikit-learn Random Forest, pandas, NumPy, joblib
- **Fallback engine:** rule-based physics model (`backend/physics_engine.py`)
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Recharts
- **Tests:** pytest

## How a prediction works
1. Pydantic validates the reading (value ranges, and suction pressure must be below discharge pressure). Invalid input gets a 422 error.
2. If `backend/model.pkl` loads, the Random Forest returns the failure probability.
3. Otherwise the fallback engine scores five weighted indicators: vibration (35%), discharge temperature (22%), power draw (18%), oil pressure (13%), ambient temperature (12%).
4. The response is returned first; the reading and prediction are then saved in a background task.

## API
Interactive docs at `http://localhost:8000/docs` once the server runs.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/predict` | Score one sensor reading |
| GET | `/api/v1/history` | Recent readings with predictions (`skip`, `limit`) |
| GET | `/api/v1/stats` | Totals, anomaly rate, peak and average risk |
| GET | `/api/v1/health` | Uptime, model-loaded flag, prediction mode |
| GET | `/` | Liveness check |

## Quick start
Backend:
Developed on Python 3.14; use a recent Python 3 version
```
cd backend
python -m venv .venv
.venv\Scripts\activate        # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env        # Linux/macOS: cp .env.example .env
python main.py
```

Frontend (second terminal):
```
cd frontend
npm install
npm run dev
```

Tests:
```
cd backend
pip install -r requirements-dev.txt
python -m pytest -q
```

A full demo with fault injection is described in [DEMO_GUIDE.md](DEMO_GUIDE.md). The demo login (`admin` / `admin123`) is for local use only.

## Repository layout
- `backend/` API, fallback engine, tests
- `ml_pipeline/` synthetic data generator and model training
- `frontend/` React dashboard
- `docs/` design notes

## Team and my part
Built by a team of five at Promptathon 2026.
- **Ansh Shahu & Sandesh Khedekar:** synthetic dataset generator, fallback risk engine, FastAPI endpoints, and tests, developed with AI assistance (Claude, Gemini)
- **Sudhanshu Raj Prasad & Aryan Maske:** React dashboard, UI/UX Designs, and frontend implementation
- **Kiran Rewatkar:** ML Model and Random Forest, Deployment and Pipeline, and Documentation

## Known limitations
- **Synthetic data.** The dataset is generated, and the failure label is a rule built into the generator. The model learns that pattern, not real chiller failures.
- **A shortcut feature.** `runtime_hours` is simply the row number in the training data, and failure labels start at row 851. It is the Random Forest's largest feature (about 0.30 importance). In testing, raising runtime from 500 to 4,320 hours with healthy sensors raised the risk from 0 to 0.33.
- **Weak on extreme faults.** An extreme reading (30 mm/s vibration, 9,000 runtime hours) scored 0.688 with the Random Forest, below the 0.70 threshold, and its alert said all parameters were normal. The fallback engine flagged the same reading at 0.709.
- **Fallback engine calibration.** A healthy reading scores about 0.22 because the engine's calculated discharge temperature (about 200 °F) exceeds its healthy limit. The thresholds need recalibration.
- **No drift detection.** `/api/v1/stats` reports average and peak risk only.