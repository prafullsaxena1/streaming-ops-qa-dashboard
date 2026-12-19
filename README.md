# Streaming Content Ops: Automated Data Cleaning & Portfolio Mix Tracker

> End-to-end synthetic streaming catalog remediation, Python QA gating, and a two-tab Tableau Public story.

A publication-ready analytics engineering portfolio project demonstrating how raw streaming catalog metadata is audited, standardized, and transformed into executive portfolio intelligence. Includes a 15-row synthetic dataset, a 4-cell Kaggle notebook, a dependency-free Python reconciliation QA script, and a complete Tableau Public blueprint comparing before/after null remediation alongside global content release velocity.

## Key Insights
- 46.7% of sample titles (7 of 15) required automated remediation across director imputation, country standardization, or duration normalization.
- TV Shows drove 100% of missing-director flags, reflecting catalog metadata conventions where series rely on studio/showrunner attribution.
- Movies average 109.8 minutes vs. 42.5 minutes per episode for TV Shows after converting heterogeneous text strings into numeric minutes.
- Release velocity is concentrated in 2023-2024 (60% of sample titles), led by United States, United Kingdom, and high-growth APAC/LATAM markets.

## What Is Inside
- `data/dataset.csv` — Clean, privacy-safe dataset ready for Tableau Public & Kaggle
- `data/dataset-metadata.json` — Ready-to-upload Kaggle dataset metadata
- `notebooks/analysis.ipynb` — Exploratory analysis & automated data checks
- `src/reconcile_qa.py` — Zero-dependency data quality & reconciliation gate
- `tableau/Preferences.tps` — WCAG-accessible Tableau custom color palette
- `tableau/calculated_fields.md` — Copy-ready Tableau calculated field formulas
- `tableau/dashboard_blueprint.md` — Step-by-step Tableau Public build & SEO spec
- `social/linkedin_post.md` — Accessible LinkedIn launch post & X thread
- `.github/workflows/daily-trend-radar.yml` — Scheduled daily data QA & refresh workflow

## Project Highlights
- Zero-PII synthetic streaming catalog dataset (15 rows, 8 standardized columns) designed for reproducible QA testing.
- 4-cell Kaggle Jupyter notebook covering ingestion, null profiling, KPI aggregation, and automated assertion gating.
- Dependency-free Python reconciliation script (reconcile_qa.py) ready for CI/CD or local pre-publish checks.
- Complete Tableau Public build specification with WCAG AA 4.5:1+ accessible color palette and Story Point script.

## Quick Start
```bash
python src/reconcile_qa.py data/dataset.csv
```

## Automated Quality & Privacy Gates
- [x] File existence check for streaming_ops_catalog.csv.
- [x] Exact row count verification (minimum 15 records, consistent column length across all rows).
- [x] Null rate audit ensuring 0.0% empty strings or NaN values post-remediation.
- [x] Duplicate primary key check on title_id.

## Links
- GitHub: https://github.com/prafullsaxena1/streaming-ops-qa-dashboard
- Kaggle: https://www.kaggle.com/prafullsaxena1
- Tableau Public: https://public.tableau.com/app/profile/prafullsaxena1

## License
MIT — Synthetic/public data only. Zero confidential employer data.
