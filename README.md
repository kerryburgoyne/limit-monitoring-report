# Daily Limit Monitoring Report

A Python report that checks trading desks' risk exposures against limits,
flags breaches and near-breaches, and produces a colour-coded table, chart and Excel file.

## What it does
- Holds sample exposures (VaR, delta, vega, stop-loss) by desk and trader, with limits set at each level.
- Calculates utilisation and headroom, and flags each line as BREACH (100%+), WARNING (80-99%) or OK.
- Compares with yesterday to highlight new issues and breaches that remain unresolved.
- Prints escalation lines and exports a colour-coded Excel report.

## Example output
3 breaches, 5 warnings and 4 lines within limits across Metals, Energy and FX Options desks.
Two breaches are new today; one stop-loss breach is unresolved from yesterday.

The data is illustrative.

Built as part of my return to market risk, using Python and an AI coding assistant.
