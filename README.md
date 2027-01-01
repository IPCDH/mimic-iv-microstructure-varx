# mimic-iv-microstructure-varx

-Scope & Frozen Release: State that this repo holds the reproducible artifacts for releases/2026-12-31_v4_1 (manifests/run_ledger_v4_1.json) on MIMIC-IV v3.1 (n = 2,526 eligible stays; 103,566 rolling windows; 100.0% convergence; mean Δρ = +0.0729, median +0.0078; -3 h placebo +0.0320).

-Folder Layout: Document notebooks/, manifests/, and results/ (and note that earlier _1–_6 notebooks and manuscript drafts are excluded).

-DUA & Privacy Note: State that row-level MIMIC-IV data and .parquet files are excluded per PhysioNet DUA rules, and note that stay_id appears in four aggregate CSVs (placebo_delta_rho.csv, reversal_delta_rho.csv, reversal_target_decomposition.csv, subgroup_summary.csv) with no subject_id or hadm_id.

-BigQuery Provenance Note: Document that run_ledger_v3.json and run_ledger_v4.json list vitals/cohort job 9ec2561e-bfde-46c7-81f0-273a5b608521, while the saved notebook output shows 0e715f6d-2469-4485-bfde-e373c369d929 (demographics: 7af97e32-b50a-46b5-83f8-413deae4fe9b).
