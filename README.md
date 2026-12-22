# SWYNEX-Task-1-Inventory-lab-assets

**INTERN NAME:- MOHAMMED SUFIYAN AHMED
INTERN ID:- SWX-APP-2026-F5309**

Simulated authorized practice lab audit for **Swynex Technologies — Task 01 (Inventory lab assets)**.  24 synthetic records, asset register (LAB-01–LAB-03), T01–T03 validation evidence, and reproducible workflow.

 **Uses synthetic/fictional inputs only (no real accounts, credentials, PII, or production systems).

## Original-to-Output Workflow
1. **Input (`practice-data.csv`):** 24 records, 6 fields (`event_id`, `asset`, `service`, `severity`, `event_type`, `decision`).
2. **Schema (`data-dictionary.csv`):** Field meanings; `event_id` preserved as text.
3. **Working copy (`working_practice_data.csv`):** Preserves supplied records without silent edits or imputation.
4. **Asset register (`asset_register.csv`):** Summarizes `LAB-01` (8), `LAB-02` (10), and `LAB-03` (6); owners explicitly marked unassigned because none were supplied.
5. **Validation (`validation_results.csv`):** `T01` (normal), `T02` (missing/empty `asset`), and `T03` (constraint violation) — all `PASS`.
6. **Evidence:** Screenshots/views of input, asset register, and validation results.

## Assumptions & Limitations
- Asset owners/custodians are not present in `practice-data.csv`, so they are not invented.
- Allowed `severity` values are documented as `low`, `medium`, and `high` based on the supplied set.
- All records are fictional practice data.

## Reproducibility
1. Place `practice-data.csv` and `data-dictionary.csv` in the working directory.
2. Run Python/pandas (or spreadsheet) checks to generate `working_practice_data.csv`, `asset_register.csv`, and `validation_results.csv` without saving over raw CSV formatting.
