# Cryptocurrency Market Analysis with Tableau and D3.js

![Tableau](https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white) ![D3.js](https://img.shields.io/badge/D3.js-F9A03C?logo=d3dotjs&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)

A data visualization project that analyzes the cryptocurrency market, past and present, using **Tableau dashboards and stories** and a custom **D3.js** dashboard. The goal is to make market behavior easy to understand so that users can make better-informed decisions about crypto assets.

Built as an individual project for a data visualization course at San José State University.

## Questions explored

1. How do cryptocurrencies compare on key market parameters (price, market cap, volume, supply)?
2. Which coins dominate the market today, and which dominated in the past?
3. How have prices and market share of major coins trended over the years?
4. How does crypto adoption vary across countries?

## Approach

| Step | Details |
|---|---|
| Data collection | Historical price data (Kaggle), current market data (CoinMarketCap), global adoption data (Triple-A) |
| Data preparation | Cleaned and combined multiple CSV/Excel sources into analysis-ready tables (`combined_csv.csv`, `History_Crypto.csv`) |
| Tableau | Interactive dashboards and stories on market parameters, dominance, trends and global adoption |
| D3.js | Custom web dashboard (HTML, CSS, JavaScript) built on current portfolio and market data |

## Deliverables

| File | Description |
|---|---|
| [`Crypto_Final.twb`](Crypto_Final.twb) | Tableau workbook with dashboards and stories |
| [`crypto-D3/`](crypto-D3) | D3.js dashboard: `d3.html`, `script.js`, `style.css` and data |
| [`crypto-D3/D3_Crypto.pdf`](crypto-D3/D3_Crypto.pdf) | Screenshots of the D3 dashboard |
| [`Crypto_Report.pdf`](Crypto_Report.pdf) | Final report |
| [`Crypto_ppt.pdf`](Crypto_ppt.pdf) | Presentation |
| [`Data sets/`](<Data sets>) | Source and combined datasets |

## How to view

- **Tableau:** open `Crypto_Final.twb` in Tableau Desktop or Tableau Public (point it at the files in `Data sets/` if prompted).
- **D3 dashboard:** serve the `crypto-D3` folder locally (for example `python -m http.server`) and open `d3.html`.

## Skills demonstrated

Data visualization · dashboard design · Tableau (dashboards, stories) · D3.js · data cleaning and integration · trend analysis

## Data sources

- [Cryptocurrency price history (Kaggle)](https://www.kaggle.com/sudalairajkumar/cryptocurrencypricehistory)
- [CoinMarketCap](https://coinmarketcap.com/)
- [Triple-A: global crypto ownership](https://triple-a.io/crypto-ownership/)
