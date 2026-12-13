# Troutfin Reference Data

Public, static reference data for My Financial Project (MFP) and Troutfin. No budget files, personal settings, household inputs or financial records belong here.

## Current snapshot: 20261213-1

Originally imported from [Retirement.Api/Data](https://github.com/william-trout/Retirement/tree/fb05b89e3cb0acd1994514838e2eb7929d5caa08/Retirement.Api/Data). Updated for 2027 in this repository. Includes 14 government reference files, 3 economic/simulation defaults, and 2 strategy files. Personal or example household inputs (General.json, IncomeTable.json, ExpenseTable.json) are deliberately excluded.

- Government/: tax, Social Security, Medicare, RMD and related reference tables
- Inputs/: default inflation, investment return and Monte Carlo options
- Strategy/: available strategies and Monte Carlo profiles

The files are intended to be served by GitHub Pages at https://william-trout.github.io/troutfin-reference-data/. Start with manifest.json, which enumerates the data files and their Git blob SHAs (SHA-1 of the Git blob header plus UTF-8 file bytes). The manifest and files should be updated together in one commit; clients should validate before replacing their cached snapshot and retain the previous validated snapshot on errors or offline.

## Review items

- Except for the consolidated Social Security table, this is an import of existing Troutfin data, not an independent validation of its accuracy or completeness.
- `Government/SocialSecurityTable.json` replaces both old Social Security calculator and wage-base files. It includes official annual values for 1979–2027 from [SSA PIA bend points](https://www.ssa.gov/oact/cola/bendpoints.html) and [SSA contribution and benefit bases](https://www.ssa.gov/oact/cola/cbb.html). The 2026 wage base is 184500 and the 2027 wage base is 192300. Bend points are eligibility-year values; the current MFP approximate calculator uses current-year parameters to match its reference-dollar methodology, not a complete historical earnings calculation. The Retirement C# project has not been migrated.
- The ACA premium table is only a zero-premium placeholder and must not be treated as actual premium data.
- MonteCarloSettings.json had a single inline comment removed to permit standard browser JSON parsing. ShockYears remains 5. In the original comment, values below 1 represent a proportion; otherwise they represent actual years, after which rates return to Standard.

## Updating

Change the relevant reference files, regenerate the manifest (version and blob hashes), and commit together. Do not publish personal data. MFP should read these files without sending user data. Troutfin itself is not changed by this repository.
