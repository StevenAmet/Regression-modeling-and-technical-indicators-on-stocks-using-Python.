# Regression Modeling and Technical Indicators on Stocks using Python

## Project Summary
This repository provides an end-to-end analysis of three selected stocks (META, TSLA, COKE) using Python. It demonstrates how to perform exploratory data analysis, retrieve historical market data, visualize results, and apply linear regression models to understand stock behavior and relationships.  
The project utilizes mainstream financial and data processing libraries such as yfinance, pandas, matplotlib, and seaborn, with all the main steps done in an interactive Jupyter notebook.

## Features / Usage
- Download historical stock price data for multiple tickers
- Data exploration: summary statistics, visualization of price trends
- Data normalization for comparison across stocks
- Visualization of normalized and raw price time series
- Linear regression modeling of stock data
- Clean, instructive, and well-commented Python notebook

## How to Install / Run the Code

1. **Clone this repository:**
    ```bash
    git clone https://github.com/StevenAmet/Regression-modeling-and-technical-indicators-on-stocks-using-Python.git
    cd Regression-modeling-and-technical-indicators-on-stocks-using-Python
    ```

2. **(Optional) Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    # On Windows:
    venv\Scripts\activate
    # On macOS/Linux:
    source venv/bin/activate
    ```

3. **Install required dependencies:**
    ```bash
    pip install yfinance yahoofinancials pandas numpy matplotlib seaborn
    ```

4. **Launch Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```
   Then open `Regression-modeling-and-technical-indicators.ipynb` in your browser.

## Example Usage

### Importing and Processing Data

```python
import yfinance as yf
import pandas as pd

# Define ticker symbols
tickers = ['META', 'TSLA', 'COKE']

# Download 1 year of daily stock data
stocks_df = yf.download(tickers, period='1y', progress=False)
```

### Normalizing and Visualizing

```python
# Normalize stock prices to 1 for comparison
def normalize_stocks(df):
    return df / df.iloc[0,:]

norm_stocks = normalize_stocks(stocks_df['Adj Close'])
norm_stocks.plot(title="Normalized Stock Prices")
```

### Linear Regression Example

```python
from sklearn.linear_model import LinearRegression

# Example: Regression of one stock vs another
X = norm_stocks[['META']].values
y = norm_stocks['TSLA'].values
model = LinearRegression().fit(X, y)
print(f"Slope: {model.coef_[0]:.2f}, Intercept: {model.intercept_:.2f}")
```

## Dependencies

- yfinance
- yahoofinancials
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn (if using regression)

**Install in one go:**
```bash
pip install yfinance yahoofinancials pandas numpy matplotlib seaborn scikit-learn
```

## Author / License
Steven Amet


---
