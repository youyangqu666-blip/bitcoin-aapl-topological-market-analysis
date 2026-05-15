# Topological Analysis of Bitcoin and AAPL Financial Time Series

This project applies Topological Data Analysis (TDA) and traditional financial time-series techniques to compare Bitcoin (BTC) and Apple (AAPL) market behaviour.

The project investigates whether topological signals can identify structural instability and market complexity beyond conventional volatility models such as GARCH(1,1).

## Project Objectives

- Analyse BTC and AAPL financial time series
- Compare cryptocurrency and equity market dynamics
- Apply Persistent Homology to financial data
- Explore whether TDA can detect market instability
- Link topological signals with GARCH volatility modelling

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- GUDHI
- giotto-tda
- arch (GARCH)

---

## Methodology

### 1. Data Collection

- AAPL historical data collected from Yahoo Finance using `yfinance`
- BTC/USDT historical data collected from Binance API

### 2. Data Processing

- Calculated log returns
- Standardised financial return series
- Merged BTC and AAPL datasets
- Constructed 4D delay embedding space

### 3. Topological Data Analysis

Applied:

- Vietoris–Rips complexes
- Persistent Homology
- Persistence Diagrams
- Persistence Landscapes
- L1 Persistence Norms

Sliding window analysis was used to track evolving market topology over time.

### 4. Statistical Validation

- Permutation testing
- Comparison against shuffled datasets
- Empirical p-value estimation

### 5. Conventional Financial Modelling

Implemented GARCH(1,1) conditional volatility models to compare traditional volatility signals with TDA-based complexity measures.

---

## Key Findings

- Bitcoin exhibited significantly higher volatility and kurtosis than AAPL
- BTC and AAPL showed relatively weak linear correlation
- Persistence norm spikes aligned with periods of elevated market instability
- TDA captured nonlinear structural behaviour beyond conventional volatility modelling

---

## Example Features

- Financial time-series preprocessing
- Statistical analysis
- Delay embedding
- Topological feature extraction
- Quantitative modelling
- GARCH volatility analysis
- Data visualisation
- Automated analysis workflows

---

## Future Improvements

Potential future extensions include:

- Higher-frequency market data
- Perpetual futures analysis
- Order book analysis
- DeFi market structure analysis
- Multi-asset portfolio topology

---

## Author

Youyang Qu  
MSc Data Science (Business and Management)  
The University of Manchester
