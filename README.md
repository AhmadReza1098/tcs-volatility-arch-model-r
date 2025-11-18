# TCS Stock Volatility Analysis and ARCH(1) Modeling in R

This repository provides a comprehensive tutorial and code for **volatility estimation and ARCH(1) modeling** of TCS (NSE: TCS.NS) daily stock returns from 2015 to 2024 using R. The workflow covers real-world financial data download, cleaning, volatility computation (historical and range-based), rolling forecasts, ARCH model fitting with diagnostics, and model performance evaluation.

---

## Features

- Download daily stock prices for TCS from Yahoo Finance (2015–2024)
- Compute **log returns**
- Estimate and compare annualized volatility with:
  - Close-to-Close (standard)
  - Parkinson’s High-Low
  - Garman-Klass (range and overnight)
- Plot and compare volatility estimates visually
- Rolling, moving average, and exponential (EMA, EWMA) volatility forecasts
- **ARCH effect testing** (ARCH-LM and ACF)
- **ARCH(1) model** fitting, parameter interpretation, and advanced diagnostics
- Out-of-sample volatility forecasting and forecast performance metrics (MSE, MAE, DAC)
- All results fully interpreted in code comments

## Highlights

- Volatility clustering is visually and statistically confirmed.
- Range-based volatility estimators (Parkinson, Garman-Klass) compared with Close-to-Close.
- ARCH(1) effect strongly present, motivating GARCH-family models.
- ARCH(1) captures some, but not all, market features (residual serial correlation and asymmetry remain).
- Plots, code, and interpretations provided throughout.


