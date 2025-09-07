# Token Extractor

A single-file dashboard that finds **Top 101 crypto wallets** purchasing **new tokens** on selected EVM chains, ranked by USD purchase value.

## Features
- ✅ **Top 101 wallets** ranked by USD purchase volume.
- ✅ **Multi-chain** support (Ethereum, BSC, Polygon, Base, Avalanche).
- ✅ **Custom filters** (minimum USD purchase size, time window in minutes).
- ✅ **CSV export** of results.
- ✅ **Runs in browser only** — no backend required.

## Setup
1. Clone or download this repository.
2. The tool is fully self-contained — just open `index.html` in your browser.
3. Optional: enable GitHub Pages for instant online hosting.

## API Key
This repo already includes a Covalent API key (for testing): `cqt_rQQ4Pb8pDr4bQYmgMBpxTPWTdK3M`

⚠️ For production use, generate your own free key at [CovalentHQ](https://www.covalenthq.com/).

## Usage
1. Open `index.html` in your browser.
2. Select networks, set minimum USD purchase, and time window.
3. Click **Fetch Top Buyers**.
4. View results in the table or download as CSV.

## Example
- Fetch top 101 wallets buying tokens on **Base chain** with purchases ≥ $5,000 in the last 2 hours.

## Roadmap / Upgrade Ideas
- 🔄 **Real-time updates** using WebSockets instead of polling.
- 🛡 **API proxy backend** to avoid exposing API keys in frontend code.
- 📊 **Charts & visualizations** (wallet growth, token distribution).
- 🔔 **Alerts/notifications** when large buys happen.
- 🌐 **Extended network support** (Arbitrum, Optimism, Solana).
- 📱 **Mobile-first redesign** with better responsiveness.
- 🧩 **Wallet explorer** — click a wallet to see all its trades.
- 🪙 **Token age detection** to filter for truly new tokens.

## Attribution
Maintainer: [LiquidFx](https://github.com/LiquidFx)  
Email: darrinzilla@gmail.com
