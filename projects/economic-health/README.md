# Economic Health Dashboard

**Category:** Macroeconomic Indicators
**Data Source:** Federal Reserve Economic Data (FRED) API, St. Louis Fed
**Tools Used:** Power BI Desktop · DAX · Power Query (M) · REST API · Power BI Service

## Overview

This report brings the key indicators of U.S. economic health into a single, always-current view: inflation, GDP growth, unemployment, consumer sentiment, the Fed funds rate, Treasury yields, and mortgage rates.

These indicators are published by different agencies on different schedules — daily, weekly, monthly, and quarterly — which makes them hard to read side by side. The report pulls each series live from the FRED API, standardizes them into one model, and shows the latest reading for each with its change from the prior period. The primary audience is anyone who needs a fast, plain-language read on where the economy stands: strategy teams, finance and investment analysts, or executives.

## Data

Eight FRED series, refreshed on a schedule:

| Series | Indicator |
|---|---|
| CPIAUCSL | Consumer Price Index (all items) |
| CPILFESL | Core CPI (less food and energy) |
| GDPC1 | Real GDP |
| UNRATE | Unemployment rate |
| UMCSENT | Consumer sentiment |
| FEDFUNDS | Federal funds effective rate |
| DGS10 | 10-year Treasury yield |
| MORTGAGE30US | 30-year fixed mortgage rate |

In Power Query, the eight series are combined into a single unpivoted fact table, with year-over-year, month-over-month, and annualized quarter-over-quarter calculations built in DAX.

## Key Features

- **Mixed-frequency time intelligence** — "latest value" logic that handles daily, monthly, and quarterly series together, so each indicator shows its own most recent reading and prior-period comparison.
- **Dynamic labels and conditional formatting** — arrows, colors, and number formats adapt to each metric (rising inflation shows red; rising GDP shows green).
- **Narrated summary** — a dynamically generated text summary on the Overview page describing current inflation, GDP, unemployment, and Fed rate readings in plain language.
- **Date-range selector** — a disconnected slicer (last 5, 10, 20, or 30 years) driven by a DAX filter measure across every trend visual.
- **Analytical measures** — Purchasing Power of $100 (CPI rebased to the selected range), Food & Energy CPI impact (headline minus core), and Mortgage Spread (30-year mortgage minus 10-year Treasury).
- **Report structure** — Overview, Inflation, GDP, Rates, Relationships, and Info pages, with custom navigation buttons and a dedicated Info page for sources and definitions.

## Live Report

[Open the interactive report](https://app.powerbi.com/view?r=eyJrIjoiZjUxMDAzOWUtYzQzNC00Yjg5LThmNTEtMGUzYjJmOWI4Y2RlIiwidCI6ImY3ZmVmZWQ2LWYzNzktNDU3OS1iM2YwLWE0ZWZiZTFhN2RkZiJ9)

![Economic Health Dashboard](../../assets/images/project1.png)

## Running It Yourself

The full Power BI project source (`.pbip`) is in this folder. To open and refresh it:

1. Get a free FRED API key from the [FRED website](https://fred.stlouisfed.org/docs/api/api_key.html).
2. Open `Economic Health Dashboard.pbip` in Power BI Desktop.
3. Enter your key in the `API_Key` parameter (Transform data → Manage Parameters).
4. Refresh.

No API key is stored in this repository.
