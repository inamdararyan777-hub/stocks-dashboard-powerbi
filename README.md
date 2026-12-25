# Indian Stocks Dashboard (Power BI)

A Power BI dashboard that tracks 30 Indian companies: market cap, daily gainers and losers, and sector breakdown. Data comes from a Google Sheet.

![Dashboard]("C:\Users\ARYAN\Downloads\stocks-dashboard-powerbi\Screenshot 2026-12-25 123750.png")

## Problem
Checking 30 stocks one by one is slow. This dashboard puts price movement, market cap and sector weights on one page.

## What the dashboard shows
- KPI cards: Total Market Cap (Cr), Gainers Count, Losers Count, Average Change %
- Company table with price, change, change % and day high
- Treemap of market cap by sector
- Bar chart of change % by company
- Sector filter that updates every visual

## Data
- 30 Indian companies, grouped into sectors
- Source: a Google Sheet. A snapshot is saved in `data/`
- Refresh: manual, using Home > Refresh in Power BI Desktop
- Prices can be delayed, so this is not a real-time trading tool

## Tools
Power BI Desktop, DAX, Google Sheets

## Key findings (snapshot on [DATE])
- [Finding 1, for example which sector has the biggest market cap]
- [Finding 2, for example how many stocks gained and lost that day]
- [Finding 3, your own observation]

## How to open
1. Download the `.pbix` file from this repository
2. Open it in Power BI Desktop (free)
3. The data is a snapshot. To use your own data, change the data source

## What I learned
- [One line about building KPI cards and measures]
- [One line about connecting a Google Sheet to Power BI]
- [One line about cleaning sector names]

## Disclaimer
This is a learning project, not investment advice.
