# TradeLedger — Trading Journal MVP

A TradeZella-like trading journal for logging trades and analyzing performance.

## Features

- **Dashboard** — Total P&L, win rate, profit factor, equity curve
- **Trade Journal** — Add, edit, delete trades manually
- **Analytics** — Win rate, avg win/loss, profit factor

## Quick Start

### 1. Install dependencies

```bash
# Backend
cd trading-journal/backend
npm install

# Frontend
cd trading-journal/frontend
npm install
```

### 2. Run the app

**Terminal 1 — Backend:**
```bash
cd trading-journal/backend
npm run dev
```

**Terminal 2 — Frontend:**
```bash
cd trading-journal/frontend
npm run dev
```

### 3. Open in browser

- Frontend: http://localhost:5173
- API: http://localhost:3001

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, Recharts
- **Backend:** Node.js, Express
- **Database:** JSON file (stored in `backend/data.json`)

## Next Steps (from PROJECT_PLAN.md)

- [ ] User authentication
- [ ] Multiple accounts
- [ ] CSV/Excel import
- [ ] More reports (by symbol, by day, by strategy)
- [ ] Playbooks & backtesting
