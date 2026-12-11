# Troutfin Reference Data

Public, static reference data for My Financial Project (MFP) and Troutfin. No budget files, personal settings, household inputs or financial records belong here.

## Initial snapshot: 20261210-1

Imported from [Retirement.Api/Data](https://github.com/william-trout/Retirement/tree/fb05b89e3cb0acd1994514838e2eb7929d5caa08/Retirement.Api/Data). Includes 15 government reference files, 3 economic/simulation defaults, and 2 strategy files. Personal or example household inputs (General.json, IncomeTable.json, ExpenseTable.json) are deliberately excluded.

- Government/: tax, Social Security, Medicare, RMD and related reference tables
- Inputs/: default inflation, investment return and Monte Carlo options
- Strategy/: available strategies and Monte Carlo profiles

The files are intended to be served by GitHub Pages at https://william-trout.github.io/troutfin-reference-data/. Start with manifest.json, which enumerates the data files and their Git blob SHAs (SHA-1 of the Git blob header plus UTF-8 file bytes). The manifest and files should be updated together in one commit; clients should validate before replacing their cached snapshot and retain the previous validated snapshot on errors or offline.

## Review items

- This is an import of the existing Troutfin data, not an independent validation of its accuracy or completeness.
- The 2026 Social Security wage base table says 174900; the calculator's taxable maximum says 184500. Both retained as-is pending review.
- The ACA premium table is only a zero-premium placeholder and must not be treated as actual premium data.
- MonteCarloSettings.json had a single inline comment removed to permit standard browser JSON parsing. ShockYears remains 5. In the original comment, values below 1 represent a proportion; otherwise they represent actual years, after which rates return to Standard.

## Updating

Change the relevant reference files, regenerate the manifest (version and blob hashes), and commit together. Do not publish personal data. MFP should read these files without sending user data. Troutfin itself is not changed by this repository.
