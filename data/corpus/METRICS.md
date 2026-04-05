# Metric glossary (demo corpus)

This glossary describes columns in the bundled analytics database table `observations`, loaded from `data/raw/state_labor_monthly.csv`.

## `period`

- **Meaning:** Calendar month for the observation.
- **Format:** `YYYY-MM` (ISO-8601 year-month).
- **Example:** `2022-03` means March 2022.

## `state_id`

- **Meaning:** Two-letter United States state postal code for the row.
- **Examples:** `CA`, `TX`, `NY`.

## `state_name`

- **Meaning:** Full state name matching `state_id` in this demo dataset.

## `unemployment_rate`

- **Meaning:** Unemployment rate for that state and month in **percent** (not a fraction). For example, `5.0` means 5.0 percent.
- **Units:** percentage points.

## `labor_force_thousands`

- **Meaning:** Civilian labor force level for that state and month, expressed in **thousands of people**.
- **Example:** `15200` means 15,200,000 people if interpreted literally as thousands; in this demo file, treat it as **the stored scalar in thousands** (see CSV header) and do not mix with `unemployment_rate` algebra without a documented formula.

## Caveats

- Values are **synthetic** for the portfolio demo. Do not cite them as official government statistics.
