# Market Sentiment Analysis

### Correlation Between Google Search Trends and Asset Prices

## Overview

This project investigates whether public search behaviour can act as a leading indicator for financial market activity and macroeconomic conditions.

The analysis compares Google search trends with asset pricing data and unemployment metrics to evaluate correlations between public interest, economic anxiety, and market valuation.

The study focuses on three datasets:

* Tesla search interest vs Tesla stock performance
* Bitcoin news search trends vs Bitcoin market price
* Search interest for unemployment benefits vs actual US unemployment rate

The objective is to explore whether aggregated search activity can provide early signals for shifts in financial markets and economic conditions.

---

## Data Sources

The datasets used in this analysis come from publicly available sources:

* **Federal Reserve Economic Data (FRED)** – US unemployment rate
* **Google Trends** – search interest data
* **Yahoo Finance** – historical price data for Tesla and Bitcoin

---

## Project Structure

```
market-sentiment-analysis
│
├── data
│   ├── bitcoin-search-trend.csv
│   ├── daily-bitcoin-price.csv
│   ├── tesla-search-trend-vs-price.csv
│   └── ue-benefits-search-vs-ue-rate-2004-2026.csv
│
├── notebooks
│   └── market_sentiment_analysis.ipynb
│
├── requirements.txt
└── README.md
```

---

## Analysis Workflow

The project follows a standard data analysis pipeline:

1. **Data Acquisition**

   * Import datasets containing search trends and market data.

2. **Data Cleaning**

   * Handle missing values.
   * Convert date columns to datetime format.

3. **Temporal Alignment**

   * Resample daily data to monthly frequency where necessary.

4. **Exploratory Analysis**

   * Evaluate dataset structure and statistical summaries.

5. **Visual Analytics**

   * Compare private datasets and live API market data against public search interest and broader market trends.
   
6. **Rolling Average Modelling**

   * Apply smoothing techniques to reveal long-term patterns.

---

## Example Insights

The visual comparisons highlight several behavioural patterns:

* Retail search activity often increases during periods of extreme price volatility.
* Bitcoin price surges tend to coincide with spikes in online news interest.
* Searches for unemployment benefits often increase before unemployment rates peak.

These observations support the hypothesis that **collective search behaviour reflects public sentiment and economic expectations**.

---

## Installation

Clone the repository:

```
git clone https://github.com/parkook/market-sentiment-analysis.git
cd market-sentiment-analysis
```

Install dependencies:

```
pip install -r requirements.txt
```

---

## Running the Notebook

Open the analysis notebook:

```
notebooks/market_sentiment_analysis.ipynb
```

Run the notebook cells sequentially to reproduce the analysis and visualisations.

---

## Technologies Used

* Python
* Pandas
* Matplotlib
* Jupyter Notebook

---

## Future Improvements

Potential extensions for this project include:

* Integrating automated Google Trends data collection
* Building predictive models based on sentiment signals
* Expanding analysis to additional assets and macroeconomic indicators
* Deploying an automated data dashboard

---

## License

This project is provided for research and educational purposes.
