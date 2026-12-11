[README.md.txt](https://github.com/user-attachments/files/36243725/README.md.txt)
# Taz Trading

**Taz Trading** is an intelligent multi-asset trading, charting, and risk-advisory platform covering **Crypto (OKX)**, **Equities**, **Forex**, **Metals**, and **Real Estate (REITs)**. It supports fast intraday timeframes (`1m`, `5m`) up to higher timeframes (`15m`, `1h`, `4h`, `1D`), high-precision technical indicators, macro news awareness, a winning trade candidate scanner, user-approved automated execution, and continuous learning.

---

## Key Features

* **Multi-Asset Coverage:** Crypto (`BTC/USDT`, `ETH/USDT`), Metals (`XAU/USD`), Forex (`EUR/USD`), Equities (`AAPL`), and Real Estate (`VNQ` / REITs).
* **Intraday & Swing Timeframes:** Includes `1m` and `5m` alongside `15m`, `1h`, `4h`, and `1D`.
* **Technical Indicators & Chart Overlays:** `EMA 20/50`, `VWAP`, `Bollinger Bands`, `RSI (14)`, `MACD`, and `ATR (14)` with clear **Entry**, **Stop Loss (SL)**, and **Take Profit (TP1)** levels.
* **Winning Trade Candidate Scanner:** Filters high-probability setups across assets and timeframes for one-click chart loading.
* **Risk Management & User-Approved Auto-Execution:** Calculates position size from account capital and risk percentage, requiring explicit user confirmation before order execution.
* **Bilingual Interface (Arabic RTL / English LTR):** Instant language and layout switching across the UI.
* **Cross-Platform & Exchange Connectivity:** Designed for Web (`index.html`), Desktop (**Tauri**), Mobile (**Flutter**), Browser Extension, and exchange integration (**OKX API v5** via `ccxt`).

---

## Repository Structure

```text
taz-trading/
├── index.html               # Interactive web app (Arabic/English, chart, scanner, risk & execution UI)
├── README.md                # Project documentation
├── backend/                 # Optional Python FastAPI + CCXT (OKX) backend service
├── desktop-tauri/           # Desktop app configuration (Windows / macOS / Linux)
├── mobile-flutter/          # Mobile app source (Android / iOS)
└── browser-extension/       # Chrome / Edge sidebar extension for OKX & TradingView
