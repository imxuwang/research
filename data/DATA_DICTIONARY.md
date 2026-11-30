# Historical Annual Total Return Datasets for Portfolio Backtesting

All values in the CSV files are expressed as **annual percentage total returns** (e.g., `17.88` means `+17.88%`, `-13.0` means `-13.00%`), inclusive of reinvested dividends and bond coupons, measured in **USD**.

---

## 1. Files Overview

| File | Period | Years | Primary Use Case |
| :--- | :--- | :---: | :--- |
| `backtest_1988_2025_all_country.csv` | **1988–2025** | 38 | **All-Country Modern Era**: S&P 500, Bloomberg US Aggregate Bond, MSCI ACWI (Developed + Emerging), MSCI World, MSCI World ex-USA, MSCI Emerging Markets, Bloomberg Global Aggregate Bond (from 1990), and NYU Stern series. |
| `backtest_1976_2025_world.csv` | **1976–2025** | 50 | **Modern Broad Bond + Developed World Era**: S&P 500, Bloomberg US Aggregate Bond, MSCI World (23 Developed Markets), MSCI World ex-USA, Bloomberg Global Aggregate Bond (from 1990), and NYU Stern series. |
| `nyu_stern_1928_2025_full.csv` | **1928–2025** | 98 | **Full NYU Stern (Aswath Damodaran) Reference**: Nominal and Real (inflation-adjusted) annual returns for US Large Cap, Small Cap, 3M T-Bills, 10Y T-Bonds, Baa Corporate Bonds, Real Estate, Gold, and US CPI Inflation. |

---

## 2. Column Definitions & Sources

### Equity & Broad Bond Index Columns
* **`SP500_Official_TR_pct`** *(1926–2025)*: Official **S&P 500 Total Return Index** (reinvested monthly/daily dividends). Sourced from S&P Dow Jones Indices / Dimensional Matrix Book (1926–2023) and S&P / Callan institutional benchmark reports (2024–2025).
* **`Bloomberg_US_Agg_Bond_pct`** *(1976–2025)*: **Bloomberg US Aggregate Bond Index** (`LBUSTRUU`, USD Total Return). Broad US investment-grade Treasuries, agencies, corporate bonds, MBS, and ABS. Inception: January 1, 1976.
* **`MSCI_ACWI_Gross_USD_pct`** *(1988–2025)*: **MSCI All Country World Index** (Gross Dividends Reinvested, USD). Covers 23 Developed + 24 Emerging Markets (~85% of global investable equities). Launched May 1990; officially backfilled by MSCI to January 1, 1988.
* **`MSCI_World_Gross_USD_pct`** *(1970–2025)*: **MSCI World Index** (Gross Dividends Reinvested, USD). Covers 23 Developed Markets (including the US, which represents ~60–72% of index cap in recent decades).
* **`MSCI_World_ex_USA_Gross_USD_pct`** *(1970–2025)*: **MSCI World ex USA Index** (Gross Dividends Reinvested, USD). Covers 22 Developed Markets excluding the US—ideal when pairing directly with S&P 500 to avoid double-counting US equities.
* **`MSCI_EM_Gross_USD_pct`** *(1988–2025)*: **MSCI Emerging Markets Index** (Gross Dividends Reinvested, USD). Inception: January 1, 1988.
* **`Bloomberg_Global_Agg_USD_Hedged_pct`** *(1990–2025; blank for pre-1990)*: **Bloomberg Global Aggregate Bond Index (Hedged to USD)** (`LEGATRUH`). Flagship multi-currency global investment-grade bond benchmark (sovereign, government-related, corporate, and securitized debt across developed and emerging markets) hedged back to USD via 1-month FX forwards. Officially launched December 1998 and backfilled by Bloomberg to **January 1, 1990** (no index history exists prior to 1990).
* **`Bloomberg_Global_Agg_ex_USD_Hedged_pct`** *(1990–2025; blank for pre-1990)*: **Bloomberg Global Aggregate ex-USD Bond Index (Hedged to USD)** (`LG38TRUH`). Non-USD global investment-grade bonds hedged to USD (the institutional counterpart to Vanguard `BNDX`)—ideal when pairing with Bloomberg US Aggregate Bond to avoid double-counting USD bonds.

### NYU Stern (Aswath Damodaran) Columns (`histretSP.xls`, 1928–2025)
* **`NYU_SP500_pct`**: S&P 500 including year-end dividend yield approximation (`(P_t - P_{t-1} + D_t) / P_{t-1}`). Differs slightly (~0.1–0.3%/yr) from `SP500_Official_TR_pct` due to intra-year dividend reinvestment timing.
* **`NYU_US_Small_Cap_pct`**: US Small Cap stocks (bottom decile of NYSE/US market cap).
* **`NYU_US_3M_TBill_pct`**: 3-Month US Treasury Bills (average annual rate / cash return).
* **`NYU_US_10Y_TBond_pct`**: Constant-maturity 10-Year US Treasury Bond total return (coupon + price change).
* **`NYU_US_Baa_Corp_Bond_pct`**: Moody's Baa-rated US Corporate Bond total return.
* **`NYU_US_Real_Estate_pct`**: Case-Shiller US Residential Real Estate price index return.
* **`NYU_Gold_pct`**: Gold spot price annual return in USD.
* **`NYU_US_CPI_Inflation_pct`**: US Consumer Price Index (CPI-U) annual inflation rate (December-to-December).
* **`*_Real_pct`** *(in `nyu_stern_1928_2025_full.csv`)*: Exact Fisher-adjusted real return `((1 + r_nominal) / (1 + cpi) - 1)`.

---

## 3. Handling Pre-1990 Years for Global Aggregate Bond

Because Bloomberg's Global Aggregate Bond Index begins on **January 1, 1990**, rows for `1988–1989` (in the 1988–2025 file) and `1976–1989` (in the 1976–2025 file) are intentionally left blank (`""`) rather than fabricated. For backtests starting in 1988 or 1976 that include a Global Bond sleeve, standard institutional practice (e.g., Dimensional Fund Advisors' Core Allocations) is one of:
1. Start the Global Bond allocation test in **1990–2025** (36 years), or
2. Proxy pre-1990 Global Aggregate Hedged USD returns (`1976–1989`) using `Bloomberg_US_Agg_Bond_pct` (since FX-hedged global sovereign/aggregate bond returns converge closely to domestic USD interest-rate carry plus global term premium).

---

## 4. Extended Datasets for *How Much Can I Spend in Retirement?* (`docs/retirement-spending/`)

| File | Span / Scope | Primary Use Case & Sources |
| :--- | :--- | :--- |
| `shiller_us_1871_2025_annual.csv` | **1871–2025** (155 yrs) | **Long-Run US Stocks, 10Y Bonds, CAPE (`PE10`), Yields & CPI**: Robert Shiller `ie_data.xls` (Jan-to-Jan S&P TR, 10Y Bond TR, CPI, `PE10`, `GS10` for 1871–2023), extended through 2025 with NYU Stern (`1928–2025` T-Bills & 2024–2025 returns), `datasets/s-and-p-500` prices, and FRED (`CPIAUCSL`, `GS10`, `TB3MS`). `Jan_PE10_CAPE` is blank (`""`) for 1871–1880 before 10 years of earnings exist. |
| `us_treasury_tips_yields.csv` | **2003–2026** (25 snapshots) | **Nominal Treasury & TIPS Real Yield Curves + Breakeven Inflation**: FRED constant-maturity nominal yields (`DGS1`–`DGS30`), TIPS real yields (`DFII5`–`DFII30`), and implied breakeven inflation (`BEI_5Y`–`BEI_30Y`) on the first January trading day each year (plus `2017-01-03` book baseline and latest `2026-11-24`). Pre-2010 `DFII30` and pre-2004 `DFII20` gaps remain blank (`""`). |
| `pfau_2017_strips_tips_quotes.csv` | **2017–2046** (30 rungs) | **WSJ Jan 3, 2017 Bond Ladder Quotes (Exhibits 7.11 & 7.12)**: Exact 30-year Treasury STRIPS ask prices & YTMs and TIPS real coupons, real ask prices, accrued principals, nominal ask prices, real YTMs, and maturity gaps (`2030–2031`, `2033–2039` have `TIPS_Available=0`). |
| `mortality_and_rmd_tables.csv` | **Ages 50–120** (71 rows) | **Mortality & Statutory RMD Divisors**: Official SSA Period Life Table (`table4c6`), SOA 2012 Individual Annuity Mortality Basic (`2581`/`2582`) & Period (`2585`/`2586`) tables, SOA Projection Scale G2 (`2583`/`2584`), Pre-2022 IRS Uniform Lifetime Table (extended to ages 60–69 per Ch. 6), and 2022+ SECURE Act RMD divisors. |
| `dms_global_swr_benchmarks.csv` | **1900–2015** (22 series) | **International 4% Rule Benchmarks (Exhibits 5.2–5.3)**: Dimson-Marsh-Staunton / Morningstar 20-country + World + World Ex-US 30-year 50/50 Stocks/Bills SAFEMAX, SAFEMAX year, 10th-percentile MWR, and 4%/5% failure statistics as published in Ch. 5. |

---

## 5. Historical US Health Insurance & Medical Care Inflation Dataset (`us_health_insurance_and_medical_cpi_1935_2025.csv`)

Embedded in `docs/retirement-simulation/index.html` (`RAW_DATA`) to model health insurance expense growth separately from general US CPI inflation, defaulting to **private individual (non-group) health insurance**:

* **`ACA_Benchmark_Monthly_USD`** & **`ACA_Private_Ins_pct`** *(levels 2014–2025; YoY % 2015–2025; blank pre-2015)*: U.S. national average monthly second-lowest-cost Silver (benchmark) premium for a 40-year-old in the ACA Individual Marketplace (county plan-selection weighted), from **KFF State Health Facts** (*Marketplace Average Monthly Benchmark Premiums*, analysis of HealthCare.gov and state marketplace filings). 2015–2025 CAGR: **+5.60%/yr** (`$273/mo` in 2014 to `$497/mo` in 2025; range `-3.35%` to `+33.98%`, reflecting real individual-market rate shocks such as 2017–2018 silver loading). Note: KFF has already published post-2025 benchmark rates of `$625/mo` in 2026 (`+25.75%`) and `$703/mo` in 2027 (`+12.48%`), bringing 2014–2027 CAGR to **+7.55%/yr** (kept outside the 1928–2025 market dataset window).
* **`KFF_Family_Premium_USD`** & **`KFF_Health_Ins_Family_pct`** *(levels 1999–2025; YoY % 2000–2025; blank pre-2000)*: Average annual employer-sponsored private commercial family health insurance premiums and year-over-year percentage increases from the **KFF Employer Health Benefits Survey** (2026 EHBS Figure 1.12; Kaiser/HRET 1999–2017). 2000–2025 CAGR: **+6.09%/yr** (`$5,809` in 1999 to `$26,993` in 2025; `7.40%/yr` over 2000–2014 pre-ACA).
* **`KFF_Single_Premium_USD`** & **`KFF_Health_Ins_Single_pct`** *(levels 1999–2025; YoY % 2000–2025; blank pre-2000)*: Average annual single-coverage employer health insurance premiums and YoY % increases from the same KFF EHBS Figure 1.12 table. 2000–2025 CAGR: **+5.72%/yr** (`$2,195` in 1999 to `$9,325` in 2025).
* **`BLS_Medical_Care_CPI_Index`** & **`BLS_Medical_Care_CPI_pct`** *(index 1935–2025; YoY % 1936–2025; blank pre-1936)*: U.S. Bureau of Labor Statistics Consumer Price Index for All Urban Consumers: Medical Care (`CUUR0000SAM`, annual average, 1982–84=100) and YoY % inflation. 1936–2025 CAGR: **+4.59%/yr**.
* **Handling pre-inception years:** Pre-2015 ACA cells, pre-2000 KFF cells, and pre-1936 BLS Medical Care cells remain intentionally blank (`""` / `null`) rather than fabricated. When the retirement simulator runs in the default *Private Ins. (ACA)* mode, it applies `ACA_Private_Ins_pct` for 2015–2025, falls back transparently to `KFF_Health_Ins_Family_pct` (private commercial insurance) for 2000–2014, to `BLS_Medical_Care_CPI_pct` for 1936–1999, and to `NYU_US_CPI_Inflation_pct` for 1928–1935 (composite 1988–2025 CAGR: **+6.31%/yr**; 2000–2025 CAGR: **+6.63%/yr**).

