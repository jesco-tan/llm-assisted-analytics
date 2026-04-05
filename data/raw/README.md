# Raw data

## `state_labor_monthly.csv`

This file is a **small synthetic teaching sample** for the portfolio project. Column names and units mirror **common public labor-statistics conventions** (for example state-month panels similar in spirit to BLS LAUS / CPS-style summaries), but **the numeric values are not official government statistics**.

**Why synthetic:** keeps the repository small, offline, and reproducible without API keys.

**License posture:** You may treat the file as project-local demo data. For real analysis, download official series from [BLS](https://www.bls.gov/) or [FRED](https://fred.stlouisfed.org/) under their terms.

## Optional BLS refresh (notebook)

[`llm_assisted_analytics.ipynb`](../llm_assisted_analytics.ipynb) can replace this file with a **live pull** from the BLS Public Data API v2 when `BLS_API_KEY` is set in `.env`. Series IDs are listed in [`configs/bls_series.yaml`](../configs/bls_series.yaml). Official BLS data remain subject to [BLS terms](https://www.bls.gov/bls/pss.htm). If the pull fails, the committed synthetic CSV stays as-is.
