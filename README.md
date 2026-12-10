# Kryptos

A client-side cryptocurrency market dashboard built with vanilla web technologies and the CoinGecko API.

## Features

- Global market overview (total market cap, 24h volume, BTC dominance, active coins and exchanges)
- Paginated market table with column sorting and configurable page sizes (25, 50, 100)
- Real-time coin search (`Ctrl+K`)
- Multi-currency conversion (`USD`, `IDR`, `EUR`, `JPY`, `GBP`)
- Coin detail modal with historical price charts (`24H`, `7D`, `30D`, `90D`, `1Y`)
- Trending coins, top gainers, and top losers
- Automatic data refresh every 60 seconds

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- CoinGecko API v3

No build tools, frameworks, or backend services are required.

## Prerequisites

- A modern web browser with JavaScript enabled
- A CoinGecko Demo API key

## Setup

1. Clone the repository and navigate to the project directory:

   ```bash
   git clone https://github.com/wibisanabama/kryptos.git
   cd kryptos
   ```

2. Create `config.js` from the example template:

   ```bash
   cp config.example.js config.js
   ```

3. Add your CoinGecko Demo API key to `config.js`:

   ```javascript
   const CONFIG = {
     COINGECKO_API_KEY: "YOUR_API_KEY",
   };
   ```

4. Open `index.html` in a web browser, or serve the directory using any static HTTP server.

## Configuration

`config.js` stores your local `COINGECKO_API_KEY` and is excluded from version control via `.gitignore`. Requests are authenticated using the `x-cg-demo-api-key` header.

## Project Structure

```text
kryptos/
├── .gitignore
├── config.example.js
├── index.html
├── README.md
├── script.js
└── style.css
```

## Data Source

Market data is retrieved from the [CoinGecko API](https://www.coingecko.com/api/documentation).
