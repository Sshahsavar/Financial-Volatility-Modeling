# Financial Volatility Modeling in SAS

A quantitative econometrics project implementing ARCH and GARCH time-series models in SAS to analyze, estimate, and forecast dynamic volatility and conditional risk in financial asset returns.

---

## Overview

Traditional constant-variance models fail to capture the time-varying nature of financial risk. This repository provides a structured SAS framework to model **volatility clustering**, leverage effects, and non-linear dependencies in financial return series.

Using **SAS/STAT** procedures, this project fits GARCH-family models to estimate time-varying variance and evaluate tail risk metrics for financial decision-making.

---

## Key Features

* **ARCH / GARCH Estimation:** Fits GARCH(1,1), EGARCH, and GARCH-M models using `PROC AUTOREG`.
* **Diagnostic Testing:** Evaluates residual series using ARCH-LM tests and Ljung-Box Q-statistics to confirm model adequacy.
* **Leverage Effect Analysis:** Captures asymmetric volatility responses to positive and negative market shocks.
* **Risk Forecasting:** Computes Value-at-Risk (VaR) and out-of-sample conditional variance forecasts.

---

## Repository Structure

```text
├── financial_volatility.sas    # Main SAS script for model estimation & diagnostics
├── README.md                   # Project documentation
