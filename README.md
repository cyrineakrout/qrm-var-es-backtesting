# FIN-417 Quantitative Risk Management – Project (VaR and ES)

Code for the project report *VaR and ES – Estimation, Backtesting, and Model Comparison*
(AAPL, META, JPM; daily data 2013–2026).

All code is in one notebook, `Project_template.ipynb`. This note says where in the notebook each
table and figure of the report is produced.

## How to run

1. Keep `QRM_2026_Project_prices.csv` in the same folder as the notebook (the data file is read, never downloaded again).
2. Install the packages: `numpy`, `pandas`, `scipy`, `statsmodels`, `arch`, `matplotlib`.
3. Run **all cells from top to bottom, in order** (*Run All*). One run regenerates every number, table and figure.
   Figures are saved in `output/`.

Notes on reproducibility:
- The random seed is fixed in cell 3 (`SEED = 0`, `numpy.random.default_rng(0)`). The generator is shared by the
  simulation cells (27 and 41), so the Acerbi–Székely p-values are reproduced only when the notebook is run in order.
- The rolling AR–GARCH fits (cells 36 and 38) use numerical optimisation. Their results can differ in the last digits
  across machines and package versions. The report uses the outputs stored in the committed notebook.
- The rolling loops (cells 23, 38, 45) and the simulations (cells 27 and 41) take several minutes in total.

## Cell numbers

"Cell N" is the position of the cell in the notebook, counting from 0 and including text (markdown) cells.
It is not the execution counter shown as `In [ ]`. Each cell also starts with a comment (shown below) that
can be used to find it.

## Tables

| Report | Content | Notebook cell(s) | First line of the cell |
|---|---|---|---|
| Table 1 | Ljung–Box tests on returns and squared returns | 11 | `# Ljung-Box test with H = 10 ...` |
| Table 2 | Skewness, kurtosis, Jarque–Bera | 13 | `# Jarque-Bera test` |
| Table 3 | Single-window VaR and ES (historical, Gaussian, Student-t) | 16, 17, 18; side-by-side table in 20 | `# Question 2.a ...`, `2.b`, `2.c`; `# VaR and ES of the three methods side by side` |
| Table 4 | Diebold–Mariano test, best vs second-best (Question 3) | 29 | `# Diebold-Mariano test between the best and second-best method` |
| Table 5 | AIC and BIC of AR(p), p = 0..3 | 33 | `# Question 4.a (i) ...` |
| Table 6 | Ljung–Box on AR residuals and squared residuals | 35 | `# Question 4.a (iii) ...` |
| Table 7 | Full-sample AR(p)–GARCH(1,1) fits (Gaussian and Student-t) | 36 | `# Question 4.b ...` |
| Table 8 | Ljung–Box on standardised residuals | 37 | `# Ljung-Box on the standardized residuals ...` |
| Table 9 | FZ ranking of the five methods and Diebold–Mariano test | 42 (Z p-values from 41) | `# Question 4.d ...` |
| Table 10 | Quantile crossing of the quantile-regression forecasts | 47 | `# Question 5.a -- quantile crossing ...` |
| Table 11 | Diebold–Mariano: quantile regression vs GARCH-t | 49 | `# Question 5.b ...` |
| Table 13 | 95% thresholds and numbers of exceedances | 52 | `# Question 6` |
| Table 14 | GPD maximum-likelihood estimates, fourth-moment check | 53 | `# Question 6.c` |
| Table 15 | GPD-based 99.9% VaR and ES | 54 | `alpha_extreme = 0.999` |
| Table 16 | Gaussian and Student-t vs GPD at 99.9% | 55 | `# Question 6.e` |
| Table A.1 and A.2 | Combined VaR backtests at 97.5% and 99% | final tables in 46 (rows added in 25, 40 and 46) | `# Question 5.a -- reuse the backtests of Question 3 ...` |
| Table A.3 | ES backtests at 97.5%: Z statistic, p-value, FZ score | 41 (Questions 3 rows in 27–30) | `# ES backtests at 97.5% ...` |

Intermediate numbers quoted in the text:
- Fitted AR(p) parameters, standard errors, μ̂: cell 34.
- Number of GARCH refits, convergence and boundary fits: cell 38 (summary table printed at the end of the cell).
- Quantile-regression fits, training-window sizes and iterations used: cell 45.
- Test functions (Kupiec, Christoffersen, pinball loss): cell 24. Z statistic: cell 26. FZ score: cell 28. Diebold–Mariano: cell 29.

Tables 12 and 17 are not produced by code. Table 12 summarises model choices (text). Table 17 (Question 7) is assembled
by hand from Tables A.1, A.2 and A.3 and from the Diebold–Mariano results above.

## Figures

| Report | Content | Notebook cell | File in `output/` |
|---|---|---|---|
| Figure 1 | Daily log-returns | 9 | `Q1a_log_returns.png` |
| Figure 2 | ACF of returns and squared returns | 10 | `Q1b_ACF.png` |
| Figure 3 | Normal QQ-plots | 12 | `Q1c_QQplots.png` |
| Figure 4 | Fitted densities vs histogram | 19 | `Q2d_densities.png` |
| Figure 5 | 99% VaR: rolling Student-t vs GARCH-t | 39 | `Q4c_var_garch.png` |
| Figure 6 | Empirical mean excess functions | 52 | `q6_mean_excess.pdf` |
| Figure 7 | GPD tail fit diagnostics | 53 | `q6_gpd_fit.pdf` |

## Questions at a glance

| Question | Cells |
|---|---|
| Setup, data, returns and losses | 3, 5, 7 |
| Q1 Stylized facts | 9–13 |
| Q2 Single-window VaR and ES | 15–20 |
| Q3 Backtesting | 22–30 |
| Q4 AR–GARCH | 32–42 |
| Q5 Quantile regression | 44–49 |
| Q6 Extreme value theory | 52–55 |
| Q7 Recommendation | text only (uses Tables A.1–A.3) |

