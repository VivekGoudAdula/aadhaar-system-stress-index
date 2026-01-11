# Aadhaar Stress Index Pipeline

Quick notes for hackathon judges and teammates:
- **Data** lives in `data/` split across enrolment, demographic, biometric CSV chunks.
- **Notebooks**: `01_data_loading.ipynb` builds the merged master table and baseline visuals; later notebooks extend analysis (enrolment, demographic, biometric deep-dives, stress index experiments).
- **Outputs**: charts and tables land in `outputs/` (add subfolders per chart if helpful).

Run order (recommended):
1) `01_data_loading.ipynb` to merge, feature-engineer, aggregate, and compute metrics (DUI, ASSI, anomalies).
2) `02_enrolment_analysis.ipynb`, `03_demographic_analysis.ipynb`, `04_biometric_analysis.ipynb` for domain slices.
3) `05_stress_index.ipynb` to iterate on scoring, normalization, and scenario testing.

Keep plots lightweight and save key artifacts into `outputs/charts/` and `outputs/tables/` for quick judging.
