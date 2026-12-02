# Indian ETF Research

A prototype web application for researching Indian equity ETFs (NSE/BSE). The current version is a **front-end prototype** with clearly labelled illustrative data. It does not fetch live prices, provide personalized investment advice, or place trades.

## Prototype features
- Dashboard with sample ETF market metrics
- Long-term and short-term ranking views
- Search and category filters
- ETF comparison shortlist
- Score explanations and data-quality labels
- Responsive layout for desktop and mobile

## Run locally (Windows)
Requires Node.js 20+ and npm.

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

## Build
```powershell
npm run build
npm run preview
```

## Deploy prototype to GitHub Pages
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions** as the source.
3. Open **Actions**, enable workflows if GitHub asks, and run **Deploy prototype to GitHub Pages**.
4. After the workflow succeeds, the app will be available at:
   https://dineshgupta-cloud.github.io/indian-etf-research/

The included workflow builds the Vite app and publishes the `dist` folder.

## Important data and investment limitations
- All ETF rows and values in this prototype are synthetic demonstration data.
- Do not use the displayed rankings to make investment decisions.
- A future data layer must ingest licensed/approved NSE market data, AMFI NAV history and AMC factsheets, store source timestamps, and flag stale or missing observations.
- Scores are research signals, not probabilities of profit or guarantees.
- No order execution is implemented.

## Planned implementation phases
1. Front-end prototype (current)
2. Spring Boot API and PostgreSQL persistence
3. Verified market/NAV data ingestion with provenance and freshness checks
4. Reproducible long-term and short-term scoring with tests
5. Watchlists, portfolios, historical backtesting and deployment hardening

## Tech
React, TypeScript, Vite and CSS.