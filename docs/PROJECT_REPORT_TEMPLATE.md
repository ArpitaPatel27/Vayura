# VAYURA — Project Report
## Drift-Aware Calibration of Low-Cost Air-Quality Sensors

**Course:** Machine Learning Bake-Off  
**Team Leader:** Arpita Patel — 2K25CSUN01255  
**Team Member:** Dhanesa — 2K25CSUN01266  
**Guide:** [Insert faculty name]  
**Institution:** [Insert institution / department]  
**Submission date:** 16 December 2026

> **Drafting rule:** Replace every bracketed instruction with verified project information. Do not copy metrics from the previous report. Do not state that a model improved performance unless the fresh held-out test results support it.

## Abstract
[Write 150–250 words after experiments are complete. Include problem, dataset, protocol, models, verified test results and limitations. Do not write results in advance.]

## 1. Introduction
### 1.1 Background
[Explain PM2.5 monitoring, low-cost optical sensors and reference monitors with verified citations.]
### 1.2 Problem statement
[State the calibration problem precisely.]
### 1.3 Aim and objectives
[List measurable objectives.]
### 1.4 Research questions
1. Do humidity and temperature improve calibration on unseen later observations?
2. How do linear and regularized models compare?
3. Do nonlinear models improve results or overfit?
4. How does performance vary across locations and time?
5. What evidence indicates temporal drift or distribution shift?

## 2. Related Work
[Summarize verified research. Distinguish published findings from this team's experiments. Verify every citation and DOI.]

## 3. Dataset
### 3.1 Source and provenance
[Campmier et al. (2023); cite the original publication and dataset landing page.]
### 3.2 Locations and observations
[Report actual row counts, date coverage and measured-hour coverage from Notebook 01.]
### 3.3 Variables
| Variable | Meaning | Role | Unit |
|---|---|---|---|
| BAM | Reference PM2.5 | Target | µg/m³ |
| PA_CF1 | PurpleAir CF1 PM2.5 | Candidate input | µg/m³ |
| PA_ATM | PurpleAir ATM PM2.5 | Candidate input | µg/m³ |
| PA_ALT | PurpleAir ALT PM2.5 | Candidate input | µg/m³ |
| PA_RH | Relative humidity | Candidate input | % |
| PA_Temperature | Temperature | Candidate input | °C |
| PA_DewPoint | Dew point (unit requires verification) | Excluded pending verification | Unverified |
### 3.4 Data-quality audit
[Missingness, duplicates, timestamp gaps, range checks, alignment and unresolved metadata.]

## 4. Methodology
### 4.1 Target and prediction task
[Predict same-hour BAM PM2.5 from sensor-available inputs.]
### 4.2 Preprocessing
[Document exact operations, fit boundaries and any excluded records. Preserve missing time gaps unless a justified method is tested.]
### 4.3 Feature sets
[Define each feature set exactly.]
### 4.4 Baselines
[Raw PA_ATM/PA_CF1 and any external correction, with its scope and assumptions.]
### 4.5 Algorithms
[Linear Regression, Ridge, and additional models actually implemented.]
### 4.6 Temporal validation protocol
[Document chronological train/validation/test boundaries, any embargo, and how tuning was nested inside training.]
### 4.7 Metrics
- RMSE (µg/m³)
- MAE (µg/m³)
- R²
- Mean signed error / bias (prediction − reference)
[Explain metric interpretation.]
### 4.8 Drift and cross-location analysis
[Describe the tests actually performed.]

## 5. Experiments and Results
### 5.1 Data audit and EDA
[Insert figures and observations.]
### 5.2 Validation results
[Insert validation-only model selection table.]
### 5.3 Final held-out test results
| Site | Method | n | RMSE | MAE | R² | Bias |
|---|---|---:|---:|---:|---:|---:|
| Delhi | [method] | | | | | |
| Hamirpur | [method] | | | | | |
| Bangalore | [method] | | | | | |
### 5.4 Drift analysis
[Insert supported temporal results.]
### 5.5 Cross-location generalization
[Report only if evaluated with a clearly stated protocol.]

## 6. Discussion
[Interpret results, failures, uncertainty and differences between sites. Do not overgeneralize from one sensor pair per site.]

## 7. Limitations
[Dataset coverage, missing hours, number of sensors, undocumented timezone/units, external validity and reference availability.]

## 8. Conclusion and Future Work
[Answer the research questions based on results. Propose realistic next steps.]

## 9. Team Contributions
| Member | Assigned work | Evidence / artifact |
|---|---|---|
| Arpita Patel | Research direction, data audit, linear/regularized models, validation, drift analysis, integration and final review | [Notebook/commit references] |
| Dhanesa | EDA, nonlinear model experiments, tuning, feature analysis, poster and dashboard support | [Notebook/commit references] |

## References
[Use one consistent citation style. Verify author names, year, title, journal, volume, pages and DOI.]

## Appendix
- Experiment configuration and software versions
- Model performance log
- AI usage disclosure
- Additional plots and code references
