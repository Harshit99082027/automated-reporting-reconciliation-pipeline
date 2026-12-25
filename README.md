# Automated Reporting Reconciliation and Data Preparation Pipeline

Simulated data, executed analysis (seeded, deterministic). SQL joins, CTEs and window-style checks in SQLite.

## Finding
3.82% of 60,000 simulated rows broke source-to-reporting reconciliation: 918 missing, 484 duplicates, 890 amount mismatches.

## Action
Automated triage auto-replayed missing rows and removed duplicates; genuine mismatches were routed to owners.

## Impact
61.2% of breaks auto-recovered, leaving a 1.48% residual for owner review.

## Run
`python3 analysis.py`
