
# Trackfolio — Full Frontend (React + Vite + Tailwind)

## Setup

1. Copy `.env.example` to `.env` and edit if needed:
   ```bash
   cp .env.example .env
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run dev server:
   ```bash
   npm run dev
   ```
4. Backend expected at `REACT_APP_BACKEND_URL` (default http://localhost:8080). Market API configured via `REACT_APP_MARKET_API` in .env.

## Notes
- Watchlist auto-refreshes every 5 seconds using the market API.
- Orders are placed optimistically; UI updates instantly and will revert on backend failure.
- Update backend endpoints as needed in `.env`.
