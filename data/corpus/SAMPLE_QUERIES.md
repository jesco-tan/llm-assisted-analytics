# Example analyst questions (demo)

These are representative prompts the system should handle using **retrieved glossary text**, **retrieved chunks**, and **allowlisted SQL** results when applicable.

1. What does `unemployment_rate` measure, and what are its units?
2. Which state had the lowest average unemployment rate in 2022 in this demo database?
3. For Texas (`TX`), what was the unemployment rate in `2022-06`?
4. Compare California and Florida: which had a higher average unemployment rate across all months in the file?
5. What is the sum of `labor_force_thousands` for New York across all rows?

Questions that should **refuse** if evidence is missing:

6. What was the GDP of France in 1999? (not in corpus)
