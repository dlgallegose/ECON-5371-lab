# ECON-5371-lab

Labs for ECON-5371 (Econometrics/Time Series).

## Labs

- [Lab_1](Lab_1) — Non-Stationary Models, Seasonality (Week 5)
- [Lab_2](Lab_2) — Time Series Forecasting with ARIMA
- [Lab_3](Lab_3) — Structural Breaks
- [Lab_4](Lab_4) — Vector Autoregression
- [Lab_5](Lab_5) — Vector Error Correction Model (VECM)
- [Lab_6](Lab_6) — Volatility Models: ARCH, GARCH, GJR-GARCH

## Lab 1 — Non-Stationary Models, Seasonality (Week 5)

Applies unit root testing (ADF, KPSS), ARIMA identification, SARIMA estimation, and residual diagnostics to a synthetic quarterly series with a stochastic trend and seasonal pattern.

- [lab_1.py](Lab_1/lab_1.py) — lab script
- [gdp_synthetic.csv](Lab_1/gdp_synthetic.csv) — synthetic quarterly business activity index data
- [Lab_1_Prep.pdf](Lab_1/Lab_1_Prep.pdf) — prep materials

Requires a dedicated Python environment (`conda create -n econ5371 python=3.11`) with `pandas`, `statsmodels`, and `pmdarima` — see the setup instructions at the top of `lab_1.py`.

## Lab 2 — Time Series Forecasting with ARIMA

Builds and evaluates ARIMA models on a synthetic monthly "Widget Sales Index" (2018–2025, trend + seasonality + autocorrelated noise): stationarity testing and differencing, ACF/PACF order identification, fitting candidate models, residual checks, out-of-sample forecasts, AIC/BIC comparison, and forecast evaluation.

- [lab_2.py](Lab_2/lab_2.py) — lab script
- [widget_sales.csv](Lab_2/widget_sales.csv) — synthetic monthly widget sales index data
- [generate_synthetic_data.py](Lab_2/generate_synthetic_data.py) — script that generates `widget_sales.csv`
- [requirements.txt](Lab_2/requirements.txt) — required packages

Uses the same Python environment as Lab 1 (`conda create -n econ5371 python=3.11`). From the `Lab_2` folder, install the packages with:

```
conda activate econ5371
pip install -r requirements.txt
```

Before running, set `LAB_FOLDER` near the top of `lab_2.py` to the `Lab_2` folder's path on your computer. Then run it cell by cell (`# %%` markers) or top to bottom with `python lab_2.py`.

## Lab 3 — Structural Breaks

Tests for regime shifts in a synthetic monthly inflation series (2010–2024) with two genuine breaks: a Chow test at a known date, the QLR (sup-F) test to search for an unknown break, and Bai-Perron-style multiple-break detection.

- [lab_3.py](Lab_3/lab_3.py) — lab script
- [functions.py](Lab_3/functions.py) — Chow and QLR test functions imported by `lab_3.py`
- [inflation_synthetic.csv](Lab_3/inflation_synthetic.csv) — synthetic monthly inflation data
- [requirements.txt](Lab_3/requirements.txt) — required packages

Uses the same Python environment as Labs 1 and 2. From the `Lab_3` folder, install the packages with:

```
conda activate econ5371
pip install -r requirements.txt
```

Before running, set `LAB_FOLDER` near the top of `lab_3.py` to the `Lab_3` folder's path on your computer. Keep `functions.py` in the same folder. Then run it cell by cell (`# %%` markers) or top to bottom with `python lab_3.py`.

## Lab 4 — Vector Autoregression

Applies the full VAR workflow to a synthetic 3-variable macro system (output gap, inflation, policy rate): stationarity checks, lag selection, estimation, stability, Granger causality, impulse response functions, and forecast error variance decomposition, ending with a consolidated summary of every section's key result.

- [lab_4.py](Lab_4/lab_4.py) — lab script
- [functions.py](Lab_4/functions.py) — Granger causality grid and VAR stability functions imported by `lab_4.py`
- [macro_var_synthetic.csv](Lab_4/macro_var_synthetic.csv) — synthetic macro data
- [requirements.txt](Lab_4/requirements.txt) — required packages

Uses the same Python environment as Labs 1–3. From the `Lab_4` folder, install the packages with:

```
conda activate econ5371
pip install -r requirements.txt
```

Before running, set `LAB_FOLDER` near the top of `lab_4.py` to the `Lab_4` folder's path on your computer. Keep `functions.py` in the same folder. Then run it cell by cell (`# %%` markers) or top to bottom with `python lab_4.py`.

## Lab 5 — Vector Error Correction Model (VECM)

Applies the Johansen cointegration test and VECM estimation to a synthetic short-rate / long-rate pair (a classic cointegrated yield-curve system): unit root checks, Johansen rank selection, VECM estimation, and residual diagnostics. Introduces a `CONFIG` block at the top of the script and error handling around the data load.

- [lab_5.py](Lab_5/lab_5.py) — lab script
- [functions.py](Lab_5/functions.py) — Johansen test formatter imported by `lab_5.py`
- [yield_curve_synthetic.csv](Lab_5/yield_curve_synthetic.csv) — synthetic short and long interest rate data
- [requirements.txt](Lab_5/requirements.txt) — required packages

Uses the same Python environment as Labs 1–4. From the `Lab_5` folder, install the packages with:

```
conda activate econ5371
pip install -r requirements.txt
```

Before running, set `"lab_folder"` and `"data"` in the `CONFIG` block near the top of `lab_5.py` to the `Lab_5` folder's path on your computer. Keep `functions.py` in the same folder. Then run it cell by cell (`# %%` markers) or top to bottom with `python lab_5.py`.

## Lab 6 — Volatility Models: ARCH, GARCH, GJR-GARCH

Applies the ARCH-LM test, GARCH(1,1) estimation, and GJR-GARCH(1,1) estimation to synthetic daily returns with volatility clustering and a leverage effect (asymmetric response to negative shocks), then compares the models.

- [lab_6.py](Lab_6/lab_6.py) — lab script
- [functions.py](Lab_6/functions.py) — ARCH-LM test and GARCH model comparison functions imported by `lab_6.py`
- [returns_synthetic.csv](Lab_6/returns_synthetic.csv) — synthetic daily returns data
- [requirements.txt](Lab_6/requirements.txt) — required packages (adds `arch`)

Uses the same Python environment as Labs 1–5. From the `Lab_6` folder, install the packages with:

```
conda activate econ5371
pip install -r requirements.txt
```

Before running, set `"lab_folder"` and `"data"` in the `CONFIG` block near the top of `lab_6.py` to the `Lab_6` folder's path on your computer. Keep `functions.py` in the same folder and run from inside `Lab_6`. Then run it cell by cell (`# %%` markers) or top to bottom with `python lab_6.py`.
