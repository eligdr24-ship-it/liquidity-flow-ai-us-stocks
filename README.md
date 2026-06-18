# Liquidity Flow AI — US Stocks Edition 2.0

Apple-style Smart Money / ICT-inspired dashboard for US stocks and ETFs.

## Included
- Render host fix: `vite.config.js` includes `allowedHosts: true`
- US stock + ETF watchlist scanner
- Smart Money Score
- Liquidity sweep logic
- Previous high / previous low levels
- Entry, stop, TP1, TP2, and R:R display
- Trade journal learning module
- Win/loss analytics
- Mobile responsive UI

## Watchlist
AAPL, MSFT, NVDA, TSLA, AMZN, META, GOOGL, AMD, NFLX, AVGO, PLTR, SMCI, COIN, MSTR, JPM, BAC, WMT, COST, LLY, UNH, XOM, CVX, BA, DIS, NKE, CRM, ORCL, INTC, QQQ, SPY.

## Run locally
```bash
npm install
npm run dev
```

## Deploy on Render
Use these settings:

- Build Command: `npm install && npm run build`
- Start Command: `npm run start`

Or use the included `render.yaml`.

## Important
This is an educational / paper-trading dashboard only. It does not connect to a broker, does not place trades, and does not provide financial advice.
