# Topological Analysis of Bitcoin and AAPL Financial Time Series

This project applies Topological Data Analysis (TDA) and conventional financial time-series modelling techniques to analyse structural differences between Bitcoin (BTC) and Apple (AAPL).

The study explores whether topological signals can identify market instability and nonlinear structural behaviour beyond traditional volatility models such as GARCH(1,1).

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- GUDHI
- giotto-tda
- Matplotlib
- Seaborn
- arch (GARCH)

---

## 1. Financial Return Structure

Comparison of normalized BTC and AAPL returns after preprocessing and standardization.

![Scaled Returns](images/scaled_returns.png)

---

## 2. Persistent Homology Analysis

Persistence diagram generated from the 4D delay embedding space using Vietoris–Rips complexes.

![Persistence Diagram](images/persistence_diagram.png)

---

## 3. Topological Early Warning Signals

Evolution of the H1 persistence norm over time. Peaks above the statistical threshold may indicate periods of elevated market instability and structural complexity.

![L1 Norm](images/l1_norm.png)

---

## 4. TDA vs GARCH Volatility

Comparison between topological complexity signals and traditional GARCH(1,1) conditional volatility modelling.

![TDA vs GARCH](images/tda_vs_garch.png)

---

## Key Features

- Financial time-series preprocessing
- Delay embedding and state-space construction
- Persistent Homology and Persistence Landscapes
- Statistical validation using permutation testing
- GARCH(1,1) volatility modelling
- Quantitative analysis and data visualisation

---

## Key Findings

- Bitcoin exhibited significantly higher volatility and kurtosis than AAPL
- BTC and AAPL showed relatively weak linear correlation
- Persistence norm spikes aligned with periods of elevated market instability
- TDA captured nonlinear structural behaviour beyond traditional volatility measures

---

## Author

Youyang Qu  
MSc Data Science (Business and Management)  
The University of Manchester
