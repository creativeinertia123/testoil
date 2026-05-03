# Oil Dashboard

A full-stack oil market analytics dashboard built with **FastAPI** backend and **React + TypeScript** frontend. Features real-time data from the U.S. Energy Information Administration (EIA) API covering oil prices, production, consumption, inventories, and US crude import flows.

## Features

- **Prices & Spreads**: WTI/Brent crude prices, petroleum product prices, and crack spread analysis
- **Production & Inventories**: Global oil production, consumption, inventory levels with country-level filtering
- **Import & Export**: US crude oil import sources, grades, and time series trends
- **Vintage Windows Charting Style**: Classic matplotlib color palette with white background and black fonts

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 + TypeScript + Vite + Tailwind CSS + shadcn/ui + Recharts |
| Backend | FastAPI + Pandas + Uvicorn |
| Data Source | EIA API (Energy Information Administration) |

## Project Structure

```
.
├── backend/              # FastAPI backend
│   ├── api_main.py       # Main API server with endpoints
│   ├── fetch_prices.py   # EIA price data fetching
│   ├── fetch_activity.py # EIA production/consumption/stocks fetching
│   ├── import_export.py  # EIA trade data fetching
│   └── utils.py          # Helper functions
├── src/                  # React frontend
│   ├── services/api.ts   # API client
│   ├── modules/          # Dashboard modules (Prices, Activity, Trade)
│   ├── components/       # Shared components (Sidebar, KPI cards, Chart styles)
│   └── App.tsx           # Main app shell
└── dist/                 # Built frontend (served by FastAPI)
```

## Quick Start

### Prerequisites

- Python 3.9+
- Node.js 20+
- EIA API key (already included in backend scripts for demo)

### 1. Install Backend Dependencies

```bash
cd backend
pip install fastapi uvicorn pandas requests
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Start the Backend

```bash
cd backend
python api_main.py
```

The backend will start on `http://localhost:8000`.

### 4. Start the Frontend (Development)

In a new terminal:

```bash
npm run dev
```

The frontend will start on `http://localhost:3000` with API requests proxied to port 8000.

### 5. Production Mode (Backend Serves Frontend)

Build the frontend first:

```bash
npm run build
```

Then start the backend — it will automatically serve the built frontend from `dist/`:

```bash
cd backend
python api_main.py
```

Visit `http://localhost:8000` to see the complete application.

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/health` | Health check |
| `GET /api/prices` | Price data with KPIs |
| `GET /api/spreads` | Crack spread calculations |
| `GET /api/activity` | Production, consumption, stocks |
| `GET /api/inventory-change` | Inventory changes by country |
| `GET /api/supply-demand-balance` | Supply-demand balance |
| `GET /api/trade` | US crude import data |
| `GET /api/imports-timeseries` | Import time series |

## Design Style

- **Background**: White (`#ffffff`)
- **Text**: Black (`#000000`)
- **Chart Colors**: Classic matplotlib palette
  - Blue: `#1f77b4`
  - Orange: `#ff7f0e`
  - Dark Red: `#8b0000`
  - Dark Blue: `#00008b`
  - Dark Green: `#006400`

## Debugging Notes

Fixed issues in the original codebase:
1. Replaced corrupted favicon base64 with valid transparent PNG
2. Added guards for empty DataFrames in spread calculations (`.iloc[0]` crash)
3. Added NaT guards in activity KPI calculations (`idxmax()` crash)
4. Updated CORS comments and frontend serving logic
5. Added Vite dev proxy for seamless local development

## License

MIT License — Data courtesy of the U.S. Energy Information Administration.
