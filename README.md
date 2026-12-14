# VAYURA
## Drift-Aware Calibration of Low-Cost Air-Quality Sensors

**Machine Learning Bake-Off | B.Tech CSE (AI/ML)**

### Team
- **Team Leader:** Arpita Patel — 2K25CSUN01255
- **Team Member:** Dhanesa — 2K25CSUN01266

### Research objective
Investigate whether supervised machine-learning models can calibrate hourly PurpleAir PM2.5 measurements against co-located Beta-Attenuation Monitor (BAM) reference measurements, and assess how performance changes over time and across locations.

### Dataset
Campmier et al. (2023), collocated PurpleAir/BAM measurements at Delhi, Hamirpur and Bangalore. The original workbook contains three sheets and 18,584 rows in total. Keep the original source workbook unchanged.

### Important research rules
1. The target is BAM PM2.5 for the same observation.
2. BAM must never be used as an input feature.
3. Split chronologically; do not randomly shuffle time-ordered observations.
4. Fit imputation, scaling, feature selection and model steps on training data only.
5. Use validation data for model selection and hold out test data for final evaluation.
6. Do not interpolate long time gaps without a defensible method and explicit justification.
7. Do not use the dew-point field in primary models until its units and derivation are verified.
8. Record all experiments, including unsuccessful runs.
9. Never copy old report metrics into the fresh results log as if they were newly generated.
10. Clearly disclose AI assistance and verify all references and claims.

### Repository layout
```text
VAYURA/
├── data/
│   ├── raw/                 # Do not commit private/large raw data
│   └── processed/
├── notebooks/
│   ├── 01_data_audit.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   ├── 03_baselines.ipynb
│   ├── 04_model_training.ipynb
│   └── 05_final_evaluation.ipynb
├── src/
├── models/
├── results/
├── docs/
└── website/
```

### Getting started in Google Colab
1. Upload the original `Campmier_Manuscript_Data.xlsx` when Notebook 01 asks for it.
2. Run the notebook from top to bottom.
3. Review all warnings and output tables before proceeding.
4. Save the notebook to this repository using **File → Save a copy in GitHub**.
5. Keep the original workbook unchanged.

### Deliverables
- Reproducible Jupyter notebooks
- Project report
- AI usage disclosure
- Model performance log
- Research poster
- Presentation slides
- E-Portfolio website

**Status:** Fresh project scaffold. Experimental results are intentionally blank until produced and checked.
