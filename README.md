# AI Level Detector v4.38 Web (Auto 15m + Paper Trading)

Mobile-responsive cryptocurrency & gold level detector and paper trading web app built with **FastAPI** and **Lightweight Charts**.

## Features
- Live Binance Futures / Spot market feed (`BTCUSDT`, `ETHUSDT`, `AVAXUSDT`, `XAUUSDT`)
- Multi-timeframe support/resistance zones, EMA 20/50, and BSL/SSL liquidity pools
- **Auto 15m** rule-based automated paper trading ($1,000 notional @ 20x leverage)
- Full demo futures account ($100,000 balance) with TP/SL, limit orders, and PnL tracking

## Run Locally
```bash
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

## Deploy (Railway / Render)
1. Upload these files to a GitHub repository.
2. Connect the repository to Railway or Render.
3. Start command: `uvicorn app:app --host 0.0.0.0 --port $PORT`
