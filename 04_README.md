# S&P 500 Stock Market Performance and Business Intelligence Dashboard

## Project overview
This Week 6 Data Analytics Track project analyses the supplied S&P 500 stock-price dataset for 2014–2017. It explores historical closing prices, daily percentage returns, volatility and trading volume, and presents selected results through Plotly visualisations.

## Dataset
Source file: `S&P 500 Stock Prices 2014-2017.csv`
- 497,472 records and 7 columns
- 505 unique stock symbols
- 1,007 distinct trading dates
- Date coverage: 2014-01-02 to 2017-12-29

Fields: `symbol`, `date`, `open`, `high`, `low`, `close`, `volume`.

## Tools
Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn and Plotly.

## Submission files
Include the completed Jupyter Notebook (`.ipynb`), original CSV dataset, interactive dashboard HTML, comparative stock summary CSV, Python preparation script, executive summary, data-quality assessment, KPI definition sheet, dashboard screenshots and validation evidence.

## Analysis scope
Five stocks were compared: AAPL, AMZN, GOOGL, JPM and MSFT. Each had 1,007 records over the selected date range. The comparison covered closing-price trends, daily percentage returns, average returns, return volatility, trading volume and moving averages.

## Reproducing the analysis
1. Place the source CSV in the same folder as the notebook.
2. Open the notebook in Jupyter.
3. Ensure pandas, numpy, matplotlib, seaborn and plotly are installed.
4. Run the notebook cells in order.
5. Run the export cells to create the comparative summary CSV and dashboard HTML.

## Key findings
- AMZN had the highest average daily return (about 0.1244%) and highest daily-return volatility (about 1.8646%) among the five selected stocks.
- JPM had the lowest average daily return (about 0.0688%) and lowest volatility (about 1.2948%).
- AAPL had the highest average daily trading volume (about 45.17 million shares).
- GOOGL had the highest average closing price (about 722.56), while MSFT had the lowest (about 54.08).

## Validation
The exported notebook records passing checks for record and symbol counts, average closing price, AAPL daily returns, 5-day and 20-day moving averages, selected-stock filtering and date filtering. The checks validate dataframe calculations and filters.

## Limitations
The data is historical and ends on 2017-12-29. Some opening, high and low prices are missing; four zero-volume observations were identified; and some symbols have incomplete histories. No adjusted closing price or explicit currency field is supplied. Trading volume represents shares traded, not transaction value or company revenue. Historical performance does not guarantee future returns. This analysis is not investment advice.
