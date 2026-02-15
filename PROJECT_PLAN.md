# Trading Journal App — Project Plan

A TradeZella-like platform for logging trades, analyzing performance, and gaining insights.

---

## Tech Stack Recommendation

| Layer | Technology | Why |
|-------|------------|-----|
| **Frontend** | React + Vite | Fast, modern, great DX |
| **UI** | Tailwind CSS + shadcn/ui | Clean, customizable components |
| **Charts** | Recharts | React-native, easy to use |
| **Backend** | Node.js + Express (or Python FastAPI) | Simple REST API |
| **Database** | SQLite → PostgreSQL | Start simple, scale later |
| **Auth** | JWT or NextAuth | User accounts & security |

---

## Feature Roadmap

### Phase 1 — MVP (4–6 weeks)
- [ ] **User auth** — Sign up, login
- [ ] **Trade entry** — Manual add trades (symbol, date, entry/exit, P&L, notes)
- [ ] **Dashboard** — Overview stats (total P&L, win rate, total trades)
- [ ] **Trade list** — View, edit, delete trades
- [ ] **Basic reports** — Win rate, avg win/loss, profit factor

### Phase 2 — Analytics (3–4 weeks)
- [ ] **Charts** — Equity curve, P&L distribution, monthly returns
- [ ] **More reports** — By symbol, by day of week, by strategy
- [ ] **Filters** — Date range, symbol, account
- [ ] **Export** — CSV export

### Phase 3 — Advanced
- [ ] **Multiple accounts** — Support multiple trading accounts
- [ ] **File import** — CSV/Excel upload from brokers
- [ ] **Playbooks** — Define & track strategy rules
- [ ] **Backtesting** — Test strategies on historical data
- [ ] **Trade replay** — Replay trades tick-by-tick (complex)

---

## Core Data Models

```
User
├── id, email, password_hash, name, created_at

Account (trading account)
├── id, user_id, name, broker, currency, created_at

Trade
├── id, account_id, symbol, side (long/short)
├── entry_date, exit_date, entry_price, exit_price
├── quantity, pnl, pnl_percent, fees
├── notes, strategy, tags, screenshot_url
```

---

## Project Structure (MVP)

```
trading-journal/
├── frontend/          # React app
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── lib/
│   └── package.json
├── backend/           # API server
│   ├── routes/
│   ├── models/
│   └── package.json
├── database/          # DB schema & migrations
└── PROJECT_PLAN.md
```

---

## Next Steps

1. **Scaffold the project** — Create frontend + backend structure
2. **Set up database** — SQLite with trades schema
3. **Build trade CRUD** — Add, list, edit, delete trades
4. **Add dashboard** — Basic stats and charts
5. **Iterate** — Add auth, more reports, file import
