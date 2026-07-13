# AIgnition — Quick Start

Two ways to run this project. Pick based on what you want to test.

---

## Option 1 — Full UI (Dashboard + Forecasting + Budget Optimizer)

Run `start.ps1` to launch the React frontend and FastAPI backend together.

### Prerequisites

| Requirement | Version |
|---|---|
| Python | 3.11+ |
| Node.js | 18+ |
| Cohere API Key | Free at [cohere.com](https://cohere.com) |

### First-time setup

If you see `running scripts is disabled on this system`, run this once in PowerShell:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Copy the env file and add your Cohere key:

```powershell
Copy-Item .env.example .env
notepad .env
```

Set your key:

```
COHERE_API_KEY=your_key_here
COHERE_MODEL=command-r-plus-08-2024
```

### Start with one command

```powershell
.\start.ps1
```

The script handles everything automatically:
1. Creates Python virtual environment (first run only)
2. Installs Python dependencies (first run only)
3. Starts FastAPI backend in a new window on port 8000
4. Installs Node.js dependencies (first run only)
5. Starts React frontend in a new window on port 3000

Once both windows are running:

| Service | URL |
|---|---|
| Frontend UI | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| API Docs | http://localhost:8000/docs |

To stop: close the two PowerShell windows that opened.

---

### Manual startup (if start.ps1 fails)

**Terminal 1 — Backend:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m uvicorn src.api.app:app --reload --host 0.0.0.0 --port 8000
```

**Terminal 2 — Frontend:**

```powershell
Set-Location frontend
npm install
npm run dev
```

---

### Verify it works

After both services start, open http://localhost:3000. You should see:
- The AIgnition dashboard with a 3D animated background
- An **Active Dataset** panel listing the three ad channels
- Navigation to **Forecast** and **Budget Optimizer**

To confirm the backend is healthy:

```powershell
Invoke-WebRequest -Uri http://localhost:8000/health | Select-Object -ExpandProperty Content
```

Expected: `{"status":"healthy"}`

---

## Option 2 — Prediction Pipeline Only (Hackathon submission / automated scoring)

Run `run.sh` to execute the forecasting model directly with no UI. This is exactly what the automated judging pipeline runs.

**Prerequisites:** Python 3.11+ with dependencies installed in the active environment.

```bash
pip install -r requirements.txt
./run.sh ./data ./pickle/model.pkl ./output/predictions.csv
```

What it does:
1. Loads CSV files from `data/` (auto-detects channel from filename)
2. Preprocesses and generates features
3. Loads the trained model from `pickle/model.pkl`
4. Re-fits on the loaded data and generates forecasts
5. Writes predictions to `output/predictions.csv`

Expected output — 12 rows:

```
horizon_days,channel,predicted_revenue,lower_bound,upper_bound,daily_avg,uncertainty
30,google,...
30,bing,...
30,meta,...
30,aggregate,...
60,google,...
...
```

---

## Troubleshooting

**Port already in use:**
```powershell
Get-NetTCPConnection -LocalPort 8000 | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

**Frontend shows blank page or API errors:**
- Confirm the backend window is still running with no errors
- Confirm `.env` has a valid `COHERE_API_KEY`
- Reload after the backend shows `Application startup complete`

**`run.sh` fails with `ModuleNotFoundError`:**
Run `pip install -r requirements.txt` first, then retry.

**Forecast is slow on first run:**
The first forecast re-trains 9 Prophet models on demand — expect ~30–60 seconds.
