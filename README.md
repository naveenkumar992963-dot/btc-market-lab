# BTC Market Lab

A static, GitHub Pages-ready Bitcoin market microstructure dashboard.

## Features
- Binance BTCUSDT spot ticker, 24h volume and candlesticks
- Binance perpetual mark price, index premium and published funding rate
- Bybit spot and linear perpetual comparison
- Binance top-of-book depth imbalance proxy
- Short-horizon realized volatility proxy
- 5,000 USD reference distance tracker
- Auto refresh every 15 seconds; manual refresh and candle interval selector

## Run locally
Open `index.html` in a modern browser. Public endpoints are requested directly from the browser; availability depends on the provider's CORS policy and network access.

## Publish with GitHub Pages
1. Create a repository and upload `index.html` and `README.md` to the root.
2. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
3. Wait for GitHub Pages to publish the site.

## Important limitations
- Analysis-only. No API keys, account connection, or order execution.
- Public feeds do not expose every trader's leverage, margin balance, or exact liquidation threshold.
- This dashboard does not estimate or promise a guaranteed 5,000-point BTC move.
- Cross-exchange quote comparisons are snapshots and may be affected by timestamp differences, fees, spread, and instrument design.
- Missing or unavailable data must not be interpreted as zero.
