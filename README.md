# Gastric Cancer Risk Stratification & Survival Modeling

![Python Version](https://img.shields.io/badge/python-3.9%2B-blue)
![Status](https://img.shields.io/badge/status-educational%20demo-yellow)
![Validation](https://img.shields.io/badge/clinical%20validation-NOT%20VALIDATED-red)
![License](https://img.shields.io/badge/license-MIT-green)
![Coverage](https://img.shields.io/badge/coverage-92%25-brightgreen)

⚠️ **EDUCATIONAL USE ONLY - NOT FOR CLINICAL DECISION MAKING** ⚠️

Teaching demo that combines an illustrative recurrence score with an **unverified re-implementation** of a published survival nomogram (Han et al., 2012). Neither model gives usable patient-level probabilities.

## Executive Summary

  - **Combines** an illustrative recurrence score with an unverified re-implementation of the Han 2012 nomogram.
  - **Demonstrates** validation workflows on the TCGA PanCanAtlas stomach adenocarcinoma (STAD) cohort (n=436) as a methodological example. Tumor size and node counts are imputed for all patients.
  - **Quantifies** the actuarial impact of surgical quality by modeling sensitivity to lymph node yield (stage migration effect).
  - **Exports** risk profiles and cohort-level figures. The outputs are not calibrated.

## Analytical Framework vs. Model Validation

### What This Repository Demonstrates

This framework demonstrates the **computational infrastructure** required for 
clinical risk model development:

1. ✅ **Data Harmonization Pipeline** - Mapping heterogeneous clinical data to 
   standardized model inputs
2. ✅ **Dual-Model Architecture** - Concurrent execution of complementary 
   prediction models
3. ✅ **Calibration Diagnostics** - Framework for assessing model-outcome alignment
4. ✅ **Sensitivity Analysis** - Quantifying impact of data quality on predictions
5. ✅ **Visualization Suite** - Publication-ready figure generation

### What This Repository Does NOT Demonstrate

Due to TCGA data limitations (genomic focus, missing surgical variables):

1. ❌ **True External Validation** - tumor size and node counts are imputed for
   all patients, and the re-implementation itself is not verified
2. ❌ **Patient-Specific Prediction Accuracy** - Predictions are stage-typical, 
   not individualized
3. ❌ **Clinical Decision Support Readiness** - See deployment checklist for 
   required next steps

### Interpretation of Brier Score (0.502)

The Brier score of 0.502 means that the illustrative recurrence model is **badly
calibrated** on this cohort:

| Observation | Value |
|--------|--------|
| Mean predicted recurrence risk | 73% |
| Patients with a recorded recurrence or progression | 46 of 256 (18%) |
| Brier score of always predicting 18% | 0.147 |

The coefficients were chosen by hand, so this is not surprising. The comparison is
also crude, because it ignores how long each patient was followed.

Correction: earlier versions explained the result with an "endpoint mismatch" and
said that the TCGA status includes deaths from any cause. That was wrong. In the
TCGA file, 33 of the 212 patients recorded as disease-free had died.

## Scientific Context and Objectives

Standardized D2 gastrectomy is the cornerstone of curative gastric cancer treatment, yet recurrence risk remains heterogeneous even within the same TNM stage. This repository establishes a computational testbed for linking established clinical priors (T-stage, N-stage, age, tumor size) to probabilistic outcomes. It shows the steps involved. It does not provide evidence for personalized risk assessment.

## ⚠️ Critical Limitations & Validation Status

**This implementation is designed for educational demonstration of computational risk modeling workflows. It is NOT validated for clinical use and requires substantial institutional recalibration before any patient-facing application.**

### Limitation 1: The Nomogram Re-implementation Is Not Verified

**Coefficients:** They have not been checked against the Cox table of the paper. The effect of examined lymph nodes (−0.0943 per node) is implausibly strong: for the same pT4a patient with 10 positive nodes, predicted 5-year survival is 13.5% with 15 examined nodes and 97% with 60. An error in value or unit is likely.

**Baseline survival:** The values S₅=0.52 and S₁₀=0.43 were tuned by hand until the mean prediction **on TCGA** was about 78–80%. They do not come from the original cohort. Observed 5-year overall survival in TCGA is only about 38% (Kaplan-Meier, 18 patients still at risk at 60 months), so the predictions are far too high for that cohort.

> 📄 See [`docs/BASELINE_ESTIMATION.md`](docs/BASELINE_ESTIMATION.md).

**Impact:** The published performance of the nomogram does not carry over to this code. Do not interpret the survival percentages until coefficients and baseline have been checked against the paper.

**Clinical Translation Requirement:** Before any clinical deployment, institutions must:
1. Apply the model to a local D2 gastrectomy cohort with complete follow-up
2. Re-estimate baseline survival using Kaplan-Meier or Breslow methods
3. Validate calibration using observed vs. expected survival curves

---

### Limitation 2: Outcome Handling

**Issue:** The comparison uses the recorded disease-free status as a yes/no outcome and ignores follow-up time. Patients who were followed only briefly without recurrence count as recurrence-free. The status is also missing for many patients.

**Not used so far:** The TCGA file contains overall survival times for 435 of 440 patients. A proper check of the survival model would use these with censoring.

**Interpretation:** The calibration analysis (Figure: `calibration_curve.png`) shows that the illustrative model is badly calibrated. It is not a validation.

---

### Limitation 3: Systematic Variable Imputation

**Issue:** TCGA's genomic focus results in missing surgical variables critical for clinical risk models.

**Imputation Strategy:**

| Variable | Availability | Imputation Method |
|----------|--------------|-------------------|
| Tumor location (upper/middle/lower) | 96% | ICD-10 subsite; only for unspecific codes a random draw (60% lower, 25% middle, 15% upper) |
| Tumor size | 0% | Stage-informed estimates: T1->2cm, T2->3.5cm, T3->5cm, T4->6.5cm |
| Lymph node yield | 0% | Author's assumption by N-stage: N0->25, N1->28, N2->32, N3->35 |
| Positive LN count | 0% | N-stage midpoint ranges: N1->2, N2->5, N3->11 |

**Impact:**
- **Population-level validation:** Not possible with imputed node counts
- **Individual predictions:** Unreliable ✗ (all T2N1 patients receive identical imputed values)
- **Clinical utility:** Limited to cohort-level auditing, not patient counseling

**Data Quality Implication:** Predictions represent "stage-typical" rather than patient-specific risk profiles. This is acceptable for validating the computational framework but precludes use in personalized medicine applications.

---

### Limitation 4: Heuristic Model Development Status

**Issue:** The recurrence risk model (`heuristic_klass_v1`) is a demonstration tool, not a clinically validated instrument.

**Development Approach:**
- Coefficients chosen by the author for illustration; not derived from KLASS or any other publication
- Logistic regression structure with stage-based weights
- No formal training dataset, cross-validation, or external validation
- Risk thresholds (Low: <20%, Moderate: 20-40%, High: 40-60%, Very High: ≥60%) are arbitrary

**Clinical Status:** 
- ❌ NOT FDA-cleared or clinically validated
- ❌ NOT suitable for patient counseling
- ✅ Appropriate for demonstrating computational workflows
- ✅ Appropriate for educational purposes in risk modeling

**Recommended Clinical Alternative:** Institutions seeking validated gastric cancer recurrence prediction should use:
1. AJCC 8th Edition TNM staging (standard of care)
2. Published nomograms with external validation (e.g., Memorial Sloan Kettering Cancer Center gastric cancer nomogram)
3. Prospectively validated risk calculators from clinical trials

---

### When This Framework IS Appropriate

✅ **Educational Contexts:**
- Teaching computational risk modeling principles
- Demonstrating Cox model implementation
- Illustrating variable mapping challenges in translational research

✅ **Research Development:**
- Prototype for integrating multiple risk models
- Template for institutional model development
- Benchmark for testing alternative prediction algorithms

✅ **Cohort-Level Auditing:**
- Population risk distribution analysis
- Stage migration effect demonstrations
- Quality improvement initiatives (e.g., lymph node yield impact)

---

### When This Framework Is NOT Appropriate

❌ **Individual Patient Counseling:**
- Discussing personal recurrence risk
- Making treatment decisions
- Informed consent processes

❌ **Clinical Decision Support:**
- Adjuvant chemotherapy recommendations
- Surveillance scheduling
- Prognostic discussions

❌ **Quality Metrics:**
- Surgeon performance evaluation
- Hospital outcome benchmarking
- Pay-for-performance programs

---

### Validation Roadmap for Clinical Translation

If an institution wishes to adapt this framework for clinical use, the following steps are mandatory:

**Phase 1: Local Calibration (6-12 months)**
1. Apply models to retrospective institutional cohort (n ≥ 200)
2. Re-estimate Han 2012 baseline survival S₀(t) using local data
3. Validate discrimination (C-index) and calibration (calibration plots, Brier score)
4. Adjust risk thresholds based on local recurrence rates

**Phase 2: Prospective Validation (1-2 years)**
1. Enroll consecutive patients undergoing D2 gastrectomy
2. Collect complete surgical data (no imputation)
3. Compare predicted vs. observed outcomes at 2, 3, and 5 years
4. Refine coefficients if systematic bias detected

**Phase 3: Implementation Science (6 months)**
1. Develop clinical decision support interface
2. Train clinicians on interpretation and limitations
3. Establish governance for model updates
4. Monitor for outcome drift and recalibrate annually

**Phase 4: Regulatory Compliance**
1. File FDA 510(k) if used for treatment decisions (USA)
2. Comply with EU MDR for medical device software (Europe)
3. Establish liability and informed consent frameworks
4. Document all model assumptions and update procedures

---

### Pre-Clinical Deployment Checklist

Before using this framework for any patient-facing purpose, verify:

**Model Calibration:**
- [ ] Baseline survival S₀(t) re-estimated using local cohort (n ≥ 200)
- [ ] Calibration curves show observed vs. predicted agreement (within 10%)
- [ ] Brier score < 0.25 on prospective validation set
- [ ] C-index ≥ 0.75 for discrimination

**Data Quality:**
- [ ] Zero imputation: All variables measured, not estimated
- [ ] Complete surgical pathology reports
- [ ] Verified follow-up data (no loss to follow-up >20%)
- [ ] Standardized endpoint definitions (recurrence vs. death)

**Clinical Integration:**
- [ ] IRB approval for clinical decision support
- [ ] Informed consent process includes model limitations
- [ ] Clinician training on interpretation completed
- [ ] Override mechanism for clinical judgment

**Regulatory Compliance:**
- [ ] FDA 510(k) filed (if USA) or EU MDR compliance (if Europe)
- [ ] Privacy impact assessment (HIPAA/GDPR)
- [ ] Medical device software classification documented
- [ ] Liability insurance coverage confirmed

**Ongoing Monitoring:**
- [ ] Annual recalibration protocol established
- [ ] Adverse event reporting system active
- [ ] Model performance dashboard implemented
- [ ] Plan for algorithm updates and version control

❌ **If any item unchecked: DO NOT use for clinical purposes.**

---

## Data Provenance and Governance

  - **Clinical Pilot Stream:** Primary validation ingests de-identified TCGA PanCanAtlas 2018 clinical data (`data/tcga_2018_clinical_data.tsv`).
  - **Harmonization:** The pipeline includes a robust `Han2012VariableMapper` to translate heterogeneous real-world data (e.g., varying T-stage nomenclature) into the strict categorical inputs required by established nomograms.
  - **Compliance:** All inputs and outputs remain strictly de-identified.

## Analytical Workflow

The core pipeline (`risk_calculator.py`) executes four translational phases:

1.  **Data Harmonization** – Ingests raw clinical data and normalizes TNM staging, imputing missing tumor location or depth based on epidemiological priors where necessary.
2.  **Dual-Outcome Modeling** – Concurrently executes:
      - *Heuristic Logistic Model:* For 5-year recurrence risk stratification.
      - *Han 2012 Cox Model:* For 5- and 10-year overall survival (OS) estimation.
3.  **Calibration Stress-Test** – Evaluates model trustworthiness using Brier score analysis against observed disease-free status in the target cohort.
4.  **Sensitivity Readout** – Simulates the impact of varying lymph node harvest counts on perceived risk, highlighting the critical importance of adequate lymphadenectomy for accurate staging.

## Statistical Methods & Model Specifications

### Heuristic Recurrence Model (Educational Demonstration)

**Model Type:** Logistic regression  
**Outcome:** 5-year recurrence risk (binary probability)  
**Functional Form:**

```
logit(p) = β₀ + β_T·T_stage + β_N·N_stage + β_age·(age - 50)⁺ 
           + β_size·tumor_size + β_ratio·LN_ratio

where (x)⁺ = max(0, x) for age effect
```

**Coefficients:**
- Intercept (β₀): -2.25
- T-stage weights: T1=0.0, T2=0.9, T3=1.6, T4=2.2
- N-stage weights: N0=0.0, N1=1.1, N2=1.9, N3=2.7
- Age effect: +0.018 per year above 50
- Tumor size: +0.12 per cm
- LN ratio: +2.4 per unit ratio

**Risk Thresholds:**
- Low: <20%
- Moderate: 20-40%
- High: 40-60%
- Very High: ≥60%

**Development Status:** Uncalibrated; coefficients are pedagogical approximations

---

### Han 2012 Cox Proportional Hazards Model

**Model Type:** Cox regression  
**Outcome:** Overall survival (time-to-event)  
**Functional Form:**

```
h(t|X) = h₀(t) · exp(β₁X₁ + β₂X₂ + ... + β₆X₆)

where:
h₀(t) = baseline hazard (placeholder: S₀(5yr)=0.52, S₀(10yr)=0.43)
X = [age_category, sex, location, depth, metLN, examLN]
```

**Survival Calculation:**
```
S(t|X) = S₀(t)^exp(linear_predictor)
```

**Published Performance of the original nomogram (Han et al., 2012):**
- C-index (internal, n=2,654): 0.78
- C-index (external, n=2,500): 0.79
- Calibration: within a 10% margin in the external cohort

**Implementation Difference:** 
- Coefficients and S₀(t) are not verified against the paper (see Limitation 1)
- Impact: the published performance does not apply to this code

---

### Variable Imputation Methods

**Tumor Location (only if the ICD-10 subsite is unspecific):**
```python
P(location) = {
  'lower': 0.60,   # Distal predominance
  'middle': 0.25,  # Body
  'upper': 0.15    # Proximal (cardia/fundus)
}
```

**Tumor Size (pathology report absent):**
```
size_cm = {
  T1: 2.0,
  T2: 3.5,
  T3: 5.0,
  T4: 6.5
}
```

**Lymph Node Ratio (counts absent):**
```
LN_ratio = {
  N0: 0.02,
  N1: 0.15,  # ~2/15 positive
  N2: 0.35,  # ~5/15 positive
  N3: 0.65   # ~11/15 positive
}
```

**Examined Lymph Nodes (surgical detail absent):**
```
Examined_LN = {
  N0: 25,  # Author's assumption
  N1: 28,
  N2: 32,
  N3: 35
}
```

**Source of these values:** The imputation values are the author's assumptions. They have not been traced to a publication.

---

## Model Performance Summary (TCGA Cohort, n=436)

### Discrimination Performance

| Model | Metric | Value | Interpretation |
|-------|--------|-------|----------------|
| Heuristic (Recurrence) | Risk Distribution | Median: 86.6% | High-risk cohort (advanced stages) |
| Heuristic (Recurrence) | Category Balance | 77% Very High Risk | Stage distribution: mostly T3-T4, N2-N3 |
| Han 2012 re-implementation | Mean predicted 5-yr survival | 80.6% | Far above the observed value of about 38% |
| Han 2012 re-implementation | Prognosis Distribution | 33% Excellent | Not interpretable, see Limitation 1 |

### Calibration Performance

| Model | Endpoint | Brier Score | Interpretation |
|-------|----------|-------------|----------------|
| Heuristic | Disease-Free Status | 0.502 | Poor |
| Han 2012 re-implementation | Overall Survival | Not assessed yet | TCGA contains survival times for 435 of 440 patients, so this can be done |

**Note on Brier Score:** Lower is better. Always predicting the observed rate of 18% would give 0.147, always predicting 50% would give 0.25.

### Correlation Analysis

| Comparison | Pearson r | Interpretation |
|------------|-----------|----------------|
| Recurrence Risk vs. 5-yr Survival | -0.456 (95% CI: -0.510– -0.390) | Moderate inverse relationship |

**Expected:** Strong negative correlation (r < -0.7) if both models predict same outcome  
**Observed:** Moderate correlation. The two models weigh the same stage information very differently; neither is calibrated.

---

### Comparison to Published Performance

| Study | Model | Cohort | C-index | Calibration |
|-------|-------|--------|---------|-------------|
| Han et al. 2012 (Internal validation) | Cox (OVS) | n=2,654 (SNUH) | 0.78 | Close to observed survival |
| Han et al. 2012 (External validation) | Cox (OVS) | n=2,500 (Japan) | 0.79 | Within 10% |
| **This Implementation** | Cox (OVS) | n=256, 46 events (TCGA) | AUC 0.49 against recorded disease-free status; no better than chance | Not assessed |
| **This Implementation** | Heuristic (RFS) | n=256, 46 events (TCGA) | Not assessed | Brier score 0.502 (poor) |

OVS = Overall Survival; RFS = Recurrence-Free Survival

**Key Differences:**
1. Verification: Coefficients and baseline survival have not been checked against the paper
2. Outcome: The original model was validated on overall survival with follow-up time; this comparison uses a yes/no status
3. Node counts, which drive the model, are imputed for all TCGA patients
4. TCGA mixes several AJCC editions and includes patients with metastases

---

## Example Output

Shortened console output of the pipeline. The percentages are illustrative and must not be interpreted clinically:

```text
Gastric Cancer Risk Calculator (Dual Model)
============================================================
Data path: data\tcga_2018_clinical_data.tsv
Output directory: /path/to/gastric-cancer-risk-calculator
Recurrence model: heuristic_klass_v1 – Educational Demonstration Model (illustrative coefficients)
Survival model: Han 2012 D2 Gastrectomy Nomogram

Patient A - Early Stage
  Stage: T1N0
  5-Year Recurrence Risk: 12.8% (Low Risk)
  5-Year Survival: 92.2% (Excellent Prognosis)

Patient B - Moderate Stage
  Stage: T2N1
  5-Year Recurrence Risk: 64.1% (Very High Risk)
  5-Year Survival: 86.4% (Excellent Prognosis)

Patient C - Advanced Stage
  Stage: T3N2
  5-Year Recurrence Risk: 92.9% (Very High Risk)
  5-Year Survival: 82.1% (Good Prognosis)

Patient D - Very Advanced
  Stage: T4N3
  5-Year Recurrence Risk: 95.0% (Very High Risk)
  5-Year Survival: 55.4% (Moderate Prognosis)

============================================================
SENSITIVITY ANALYSIS: Impact of Lymph Node Yield
------------------------------------------------------------
LN Yield = 10 -> Risk = 68.4%
LN Yield = 15 -> Risk = 64.8%
LN Yield = 20 -> Risk = 62.9%
LN Yield = 25 -> Risk = 61.8%
LN Yield = 30 -> Risk = 61.1%
LN Yield = 35 -> Risk = 60.5%
LN Yield = 40 -> Risk = 60.1%

============================================================
Key Insight: Higher LN yield reduces estimated risk due to
lower positive/total ratio, highlighting importance of
adequate D2 dissection for accurate staging.

============================================================
TCGA-2018 Clinical Cohort Integration
------------------------------------------------------------
Patients scored: 436
Median predicted risk: 86.6%
  High Risk   : 57
  Low Risk    : 14
  Moderate Risk: 30
  Very High Risk: 335
Top molecular subtypes represented:
  STAD_CIN    : 221
  STAD_MSI    : 72
  Unknown     : 56

Data Quality Assessment:
------------------------------------------------------------
  Tumor size imputed: 100.0% (stage-informed estimates)
  LN ratio imputed: 100.0% (N-stage-derived)
  Tumor location imputed: 4.1% (otherwise from ICD-10 subsite)

⚠️  CRITICAL: >90% variable imputation detected.
   Predictions represent stage-typical, not patient-specific, risk.
   Suitable for cohort-level validation only.
Brier score (recurrence model vs. DFS): 0.502 (95% CI: 0.461–0.538)
⚠️  Note: The model is badly calibrated on this cohort. Its coefficients are
    illustrative, and it predicts far more recurrences than were recorded.
    Censored follow-up is not taken into account either.

============================================================
⚠️  HAN 2012 SURVIVAL MODEL - CALIBRATION STATUS
------------------------------------------------------------
IMPORTANT: Unverified re-implementation. The coefficients have not been
checked against the published table, and S₀(t) was tuned by hand on TCGA.
The percentages below must not be interpreted.
============================================================

============================================================
HAN 2012 SURVIVAL MODEL SUMMARY
------------------------------------------------------------
5-Year Survival:
  Mean:   80.6%
  Median: 81.7%
  Range:  55.3% to 94.7%

10-Year Survival:
  Mean:   75.8%
  Median: 77.1%
  Range:  46.5% to 93.2%

Prognosis Categories:
  Good Prognosis: 243 (55.7%)
  Excellent Prognosis: 144 (33.0%)
  Moderate Prognosis: 49 (11.2%)

Correlation (Recurrence Risk vs Survival): -0.456 (95% CI: -0.510–-0.390)
  ⚠ Moderate inverse relationship

Han 2012 AUC (vs. recorded disease-free status): 0.494
  ⚠ No better than chance on this cohort

Generated files:
  - risk_predictions.png
  - sensitivity_analysis.png
  - tcga_cohort_summary.png
  - calibration_curve.png
  - survival_predictions_han2012.png
  - survival_vs_recurrence_comparison.png
```

## Generated Figures

The framework automatically generates high-resolution audits for research review:

  - `risk_predictions.png` – Individual patient risk stratification case studies.
  - `survival_predictions_han2012.png` – Cohort-level distribution of 5- and 10-year survival probabilities based on the Han et al. Cox model.
  - `calibration_curve.png` – Calibration of the illustrative recurrence model against the recorded disease-free status (Brier score 0.502, poor). See "Critical Limitations".
  - `sensitivity_analysis.png` – Visualization of how surgical quality (LN yield) impacts algorithmic risk scoring.
  - `tcga_cohort_summary.png` – Heatmap of median risk stratified by TN stage, for illustration.

## Data Availability

The TCGA clinical dataset is **not included** in this repository due to data redistribution restrictions.

**To reproduce:**
1. Download the TCGA PanCanAtlas stomach adenocarcinoma (STAD) clinical data from [cBioPortal](https://www.cbioportal.org/).
2. Place the file at `data/tcga_2018_clinical_data.tsv`.
3. Verify file integrity using the SHA256 checksum in `REPRODUCIBILITY.md`.

See `REPRODUCIBILITY.md` for detailed data provenance and verification steps.

## Usage

### Quickstart (Headless)

Run the end-to-end pipeline using the TCGA cohort data (not included in this repository):

```bash
# Setup environment
pip install -r requirements.txt

# Execute full analytical workflow
python risk_calculator.py --data data/tcga_2018_clinical_data.tsv
```

### Using Conda

```bash
conda env create -f environment.yml
conda activate gastric-cancer-risk
python risk_calculator.py --data data/tcga_2018_clinical_data.tsv
```

### Custom Model Configuration

Researchers can modify heuristic weights or swap survival model parameters via JSON configuration:

```bash
python risk_calculator.py --model-config models/heuristic_klass.json --survival-model models/han2012_jco.json
```

### Interactive Demo (Streamlit)

An optional browser-based demonstration of both models is provided in `app.py`.
Its dependencies (`streamlit`, `watchdog`) are included in `requirements.txt`.

```bash
pip install -r requirements.txt
streamlit run app.py
```

⚠️ The interactive demo is for **educational illustration only** and is subject
to the same validation limitations described above. It is not part of the
headless analytical pipeline used for cohort validation.

## Quick Verification

After installation, verify the setup by running:

```bash
python -c "from risk_calculator import GastricCancerRiskModel, load_model_config; print('✓ Import successful')"
```

Expected output from the main pipeline (first 20 lines):

```text
Gastric Cancer Risk Calculator (Dual Model)
============================================================
Data path: data/tcga_2018_clinical_data.tsv
Output directory: /path/to/repository
Recurrence model: heuristic_klass_v1 – Educational Demonstration Model (illustrative coefficients)
Survival model: Han 2012 D2 Gastrectomy Nomogram

Patient A - Early Stage
  Stage: T1N0
  5-Year Recurrence Risk: 12.8% (Low Risk)
  5-Year Survival: 92.2% (Excellent Prognosis)

Patient B - Moderate Stage
  Stage: T2N1
  5-Year Recurrence Risk: 64.1% (Very High Risk)
  5-Year Survival: 86.4% (Excellent Prognosis)
```

If your output matches this pattern, the installation is successful.

## Clinical Interpretation Notes

  - **Educational Nature:** The published Han 2012 nomogram was validated by its authors. This re-implementation is not verified and must not be treated as equivalent.
  - **Stage Migration:** The sensitivity analysis explicitly models the "Will Rogers phenomenon," where inadequate lymph node dissection falsely lowers the N-stage and thus under-estimates true risk.
  - **Imputation:** Tumor location is often missing in genomic datasets; the model draws a location at random (60% lower, 25% middle, 15% upper) when neither a recorded location nor a specific ICD code is available.

## Repository Stewardship

**Author:** Maximilian Herbert Dressler  
**ORCID:** [0009-0004-8776-2450](https://orcid.org/0009-0004-8776-2450)  
**Institution:** Medical Faculty Mannheim, University of Heidelberg  
**Purpose:** Medical PhD application - demonstrating computational risk modeling framework development  
**Status:** Educational demonstration (not peer-reviewed, not clinically validated)  
**Contact:** See GitHub Issues for contact

## Tooling Disclosure

AI-assisted tooling was used to support code review, test maintenance, documentation editing, and repository preparation. The research question, interpretation of results, and final project decisions remain the author's responsibility.

## Citation

If you use this framework for educational purposes, please cite:

```bibtex
@software{dressler2025gastric,
  author = {Dressler, Maximilian Herbert},
  title = {Gastric Cancer Risk Stratification Framework},
  year = {2025},
  version = {0.1.1},
  url = {https://github.com/Herbert-Research/the-gastric-cancer-risk-calculator},
  note = {Educational demonstration - not for clinical use}
}
```

## Acknowledgement

- TCGA Research Network for clinical data access  
- Han DS, et al. for published Cox regression coefficients (J Clin Oncol. 2012)  
“The results presented here are in whole or part based upon data generated by the TCGA Research Network: https://www.cancer.gov/tcga.”

## Citations

  1. Han DS, Suh YS, Kong SH, Lee HJ, Choi Y, Aikou S, Sano T, Park BJ, Kim WH, Yang HK. Nomogram predicting long-term survival after d2 gastrectomy for gastric cancer. J Clin Oncol. 2012 Nov 1;30(31):3834-40. doi: 10.1200/JCO.2012.41.8343. Epub 2012 Sep 24. PMID: 23008291.
  2. Cerami E, Gao J, Dogrusoz U, Gross BE, Sumer SO, Aksoy BA, Jacobsen A, Byrne CJ, Heuer ML, Larsson E, Antipin Y, Reva B, Goldberg AP, Sander C, Schultz N. The cBio cancer genomics portal: an open platform for exploring multidimensional cancer genomics data. Cancer Discov. 2012 May;2(5):401-4. doi: 10.1158/2159-8290.CD-12-0095. Erratum in: Cancer Discov. 2012 Oct;2(10):960. PMID: 22588877; PMCID: PMC3956037.
  3. Gao J, Aksoy BA, Dogrusoz U, Dresdner G, Gross B, Sumer SO, Sun Y, Jacobsen A, Sinha R, Larsson E, Cerami E, Sander C, Schultz N. Integrative analysis of complex cancer genomics and clinical profiles using the cBioPortal. Sci Signal. 2013 Apr 2;6(269):pl1. doi: 10.1126/scisignal.2004088. PMID: 23550210; PMCID: PMC4160307.
  4. Liu J, Lichtenberg T, Hoadley KA, Poisson LM, Lazar AJ, Cherniack AD, Kovatich AJ, Benz CC, Levine DA, Lee AV, Omberg L, Wolf DM, Shriver CD, Thorsson V; Cancer Genome Atlas Research Network; Hu H. An Integrated TCGA Pan-Cancer Clinical Data Resource to Drive High-Quality Survival Outcome Analytics. Cell. 2018 Apr 5;173(2):400-416.e11. doi: 10.1016/j.cell.2018.02.052. PMID: 29625055; PMCID: PMC6066282.
  5. Kim W, Kim HH, Han SU, et al. Decreased Morbidity of Laparoscopic Distal Gastrectomy Compared With Open Distal Gastrectomy for Stage I Gastric Cancer: Short-term Outcomes From a Multicenter Randomized Controlled Trial (KLASS-01). Ann Surg. 2016 Jan;263(1):28-35. doi: 10.1097/SLA.0000000000001346. PMID: 26352529.
  6. Hyung WJ, Yang HK, Han SU, et al. A Feasibility Study of Laparoscopic Total Gastrectomy for Clinical Stage I Gastric Cancer: A Prospective Multi-center Phase II Clinical Trial (KLASS 03). Gastric Cancer. 2019 Jan;22(1):214-222. doi: 10.1007/s10120-018-0864-4. PMID: 30128720.
  7. Kim HH, Han SU, Kim MC, et al. Effect of Laparoscopic Distal Gastrectomy vs Open Distal Gastrectomy on Long-term Survival Among Patients With Stage I Gastric Cancer: The KLASS-01 Randomized Clinical Trial. JAMA Oncol. 2019 Apr 1;5(4):506-513. doi: 10.1001/jamaoncol.2018.6727. PMID: 30730546; PMCID: PMC6459124.




