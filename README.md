# Crypto Live Dashboard

A single-page dashboard that shows live cryptocurrency prices from the CoinGecko public API (no API key needed).

## Features
- Live data: top coins by market cap, refreshed automatically every 60 seconds (with a countdown and "last updated" time).
- Filters: search by name or symbol, top 10 / 25 / 50, gainers only or losers only.
- Sorting: market cap rank, price, or 24h change.
- Summary cards: coins shown, total market cap, average 24h change, top gainer, top loser.
- Chart: 24h % change for the coins currently shown (Chart.js).
- Error handling: shows a message when the API fails or the rate limit is reached, and keeps the last good data.

## Files
- `index.html`: page structure. Loads the other files.
- `style.css`: all styles.
- `app.js`: all JavaScript (data fetching, filters, table, chart).

## API
- Endpoint: `https://api.coingecko.com/api/v3/coins/markets`
- Docs: https://docs.coingecko.com/docs/keyless-public-api
- Keyless limit is about 5 calls per minute per IP, so the refresh interval is 60 seconds.
