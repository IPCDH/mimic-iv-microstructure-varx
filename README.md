# MIMIC-IV Microstructure LASSO-VARX (`releases/2026-12-31_v4_1`)

Reproducible analysis code, audit notebooks, JSON manifests, and aggregated summary CSVs for the manuscript *Modelling the Microstructure of Clinical Deterioration for Intervention Optimization and Reversal Pathways in the Intensive Care Unit* (MIMIC-IV v3.1).

## Key Frozen Results (`2026-12-31_v4_1`)
- **Cohort & Convergence:** 3,311 extracted stays (>50 vital rows) → 2,526 eligible stays (>1 alarm dimension) → 103,566 rolling 4-hour windows with 100.0% solver convergence.
- **Outcome-Free Phenotypes:** `PreT0_Vaso_Plus_Fluid` (n = 2,488), `Elevated_Final_Spectral_Radius` (n = 29), `PreT0_Vasopressor_Only` (n = 9).
- **Primary Δρ (n = 2,452):** Mean `ρ_pre = 0.0529`, mean `ρ_post = 0.1257`, mean `Δρ = +0.0729` (95% stay-clustered bootstrap CI `[0.0648, 0.0808]`), median `+0.0078` (range `-0.7749` to `+0.9793`).
- **Negative-Control Placebo (−3 h, n = 2,441):** Mean `Δρ_placebo = +0.0320` (~44% of the primary shift).

## Repository Layout
- `notebooks/` — Final analysis notebook (`MIMIC_IV_Swiss_31_12_2026_updated_code_7_final.ipynb`) and latest audit notebook (`Audit_MIMIC_IV_Swiss_2.ipynb`).
- `manifests/` — Provenance and hash ledgers (`run_ledger_v3.json`, `run_ledger_v4.json`, `run_ledger_v4_1.json`).
- `results/` — Aggregated tables and summary CSVs (`table1_attrition.csv`, `table1_cohort_context.csv`, `interventions_rate_nulls.csv`, `subgroup_summary.csv`, `reversal_delta_rho.csv`, `reversal_target_decomposition.csv`, `placebo_delta_rho.csv`, `sensitivity_alpha_window.csv`).

## Data Use Agreement (DUA) & Identifier Notes
- Row-level MIMIC-IV v3.1 data, `.parquet` checkpoints, earlier `_1`–`_6` notebooks, and manuscript drafts are **not** stored in this repository in compliance with PhysioNet Data Use Agreement restrictions.
- `subject_id` and `hadm_id` are absent from CSV outputs; `stay_id` appears only in stay-level summary exports where permitted by project DUA review.

## BigQuery Provenance Reconciliation
- `manifests/run_ledger_v3.json` and `manifests/run_ledger_v4.json` record vitals/cohort job ID `9ec2561e-bfde-46c7-81f0-273a5b608521`, whereas the saved notebook output displays `0e715f6d-2469-4485-bfde-e373c369d929`.
- Demographics extraction (Table 1) traces to job ID `7af97e32-b50a-46b5-83f8-413deae4fe9b`.

## License
Released under the MIT License (see `LICENSE`).
