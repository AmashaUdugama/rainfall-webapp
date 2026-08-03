# Rainfall Prediction Web App
CIS 6005 — Computational Intelligence — Kaggle Playground S5E3

## Structure
```
project/
├── backend/
│   ├── main.py              <- FastAPI server 
│   └── models/               
│       ├── imputer.pkl
│       ├── scaler.pkl
│       ├── random_forest_model.pkl
│       └── neural_network_model.keras (or .pkl)
└── frontend/
    └── index.html            
```

## How to run

### 1. Backend (FastAPI)
```
cd backend
pip install fastapi uvicorn scikit-learn joblib pandas tensorflow
uvicorn main:app --reload --port 8000
```
Leave this running. Visit http://127.0.0.1:8000/docs to see the interactive API docs
(Swagger UI) — good for demonstrating the API working during your practical demo.

### 2. Frontend
Just open `frontend/index.html` directly in your browser (double-click it, or
right-click -> Open with -> your browser). It calls the backend automatically.

No build step, no npm install needed — it's plain HTML/CSS/JS.

## API reference
POST /predict
```json
{
  "day": 45, "pressure": 1012.0, "maxtemp": 18.5, "temparature": 16.2,
  "mintemp": 13.0, "dewpoint": 15.0, "humidity": 92.0, "cloud": 95.0,
  "sunshine": 0.2, "winddirection": 70.0, "windspeed": 30.0,
  "model": "neural_network"
}
```
Response:
```json
{ "model_used": "neural_network", "rainfall_probability": 0.9985, "prediction": "Rain" }
```

## Tested output (sanity check)
- Overcast & humid conditions -> Neural Network -> 99.85% rain probability -> "Rain"
- Clear & dry conditions -> Random Forest -> 8.44% rain probability -> "No Rain"
Both correct and consistent with the notebook's validation results.
