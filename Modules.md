# Project Structure

The project is organized into logical folders to separate functionality and keep the codebase easy to navigate.


stock_crypto/<br>
│ <br>
├── core/<br>
│   ├── indicators.py         # calculates all the indicators (EMA,SMA etc) <br>
│   ├── market_screener.py    # screens the market, creates data for heatmaps and networking graphs(correlations)<br>
│   ├── network_graphing.py   # plots the correlations in plotly and creates clusters<br>
│   ├── portfolio.py          # generates portfolio for user-input-data<br>
│    ├── verdict.py            # Is the main structure of the verdict system and adds the indicator verdicts up<br>
│   └── prediction.py         # uses easy deterministic predicting method to predict a certain timeframe<br>
|<br>
├── data/<br>
│   └── fetch_data.py         # fetches data from yahoo finance<br>
│<br>
├── GUI/<br>
│   ├── colour_coding.py      # colour coding for the heatmaps based on data  <br>         
│   └── user_interface.py     # creates the user interface and gets user input <br>
│<br>
├── indicators_verdict/<br>
│   ├── bollinger_verdict.py  # creates a verdict according to the bollinger values <br>
│   ├── ma_verdict.py         # creates a verdict based on ema and sma indicators<br>
│    ├── macd_verdict.py      # creates a verdict based on the macd movements, crossovers etc <br>
│   └── rsi_verdict.py        # uses rsi indicators to create a verdict<br>
│<br>
└── main.py  # Streamlit UI logic and app entry point<br>


 notebooks/ 
  ├── indicators_guide.ipynb # explains indicators and their equations further <br>
  ├── network_guide.ipynb # explains the correlation networks further <br>
  ├── prediction_methods.ipynb # explains the prediction further <br>
  


## 🔷 /core
Contains the main business logic of the application.
### indicators.py
Calculates technical indicators such as SMA, EMA, ATR, RSI, MACD, etc.
Uses the Pandas DataFrame.rolling() function to compute moving window values.
Reference:
https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.rolling.html
### market_screener.py
Screens the entire S&P 500 market
Prepares data used for:
Heatmaps
Correlation matrices
Network graph analysis
network_graphing.py
Creates Plotly network graphs based on correlation data.
Reference:
https://plotly.com/python/network-graphs/
### portfolio.py
Provides a lightweight portfolio tracking feature:
Accepts user-provided positions
Calculates performance and value changes
### prediction.py
Implements a deterministic prediction method to estimate future prices over a defined time window.
### verdict.py
It contains the master class of verdicts, it uses the indicators_verdict folder to get verdicts, adds them up and creates a final verdict
## 🔷 /data

### fetch_data.py
Handles all data acquisition from external sources such as Yahoo Finance.
Commonly uses the yfinance library.
Reference:
https://pypi.org/project/yfinance/
## 🔷 /GUI

### colour_coding.py
Generates color schemes and mapping rules for heatmaps and other visual elements based on indicator results.
### user_interface.py
Defines the Streamlit user interface, including:
Layout
Input elements
Page navigation and structure
Streamlit documentation:
https://docs.streamlit.io/

## 🔷indicators_verdict -> applies to ALL of the files
Creates a numerical verdict for their respective indicator and returns it to verdict.py

## 🔷 main.py
Entry point of the entire application.
Initializes the Streamlit environment, loads modules, and ties user interactions to backend computations.

## 🔷 `/data_saved`

This folder contains static data files used for testing, historical analysis, or caching purposes.

- ` heatmap_parquet` – historical stock price data for S&P 500
- `correlations.json` – networking plotly graphs as json

## 🔷 /notebooks
This folder contains code snippets of complicated modules, trying to explain everything by viusalizing code through jupyter notebooks
### Notes
- These files are read-only and should not be modified directly by users.
- Any new datasets should be placed here for consistency.