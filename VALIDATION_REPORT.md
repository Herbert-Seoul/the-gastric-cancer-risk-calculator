# Validation Report (Pipeline Demonstration): Gastric Cancer Risk Models on TCGA Cohort

**Study Type:** Pipeline demonstration on retrospective TCGA cohort (tumor size and node counts imputed for all patients; not an external validation)  
**Date:** November 2025  
**Author:** Maximilian Herbert Dressler  
**Status:** Educational demonstration - NOT peer-reviewed

---

## TRIPOD Checklist Compliance

This report follows the Transparent Reporting of a multivariable prediction model for Individual Prognosis Or Diagnosis (TRIPOD) guidelines where applicable for an educational demonstration.

| TRIPOD Item | Description | Status | Notes |
|-------------|-------------|--------|-------|
| Title/Abstract | Identify study as external validation | Partial | Framed as pipeline demonstration; TCGA data unsuitable for true external validation |
| Background | Clinical context and objectives | Complete | Gastric cancer recurrence and survival modeling described |
| Source of Data | Cohort origin, timeframe | Partial | TCGA PanCanAtlas 2018; retrospective genomic cohort |
| Participants | Inclusion/exclusion, baseline characteristics | Partial | TNM-coded stomach adenocarcinoma cases (n=436); genomic selection bias |
| Outcome Definition | How outcomes were measured | Partial | Recorded disease-free status used as yes/no outcome; OS times are available (435 of 440) but not used yet |
| Predictors | How predictors measured/handled | Partial | TNM staging, age, sex, location (ICD-10 subsite); 100% imputation for size and LN counts; several AJCC editions are mixed |
| Sample Size | Rationale and handling | Partial | Full TCGA stomach cohort; no power calculation |
| Missing Data | Imputation approach | Complete | Deterministic stage-informed priors (documented in README) |
| Statistical Analysis | Modeling methods and performance metrics | Complete | Heuristic logistic model; Cox model with estimated S₀(t); Brier score, distribution summaries |
| Results | Performance with CIs where possible | Complete | Bootstrap 95% CIs reported for Brier score and recurrence-vs-survival correlation (1000 seeded resamples); AUC reported as a point estimate |
| Limitations | Sources of bias and uncertainty | Partial | Unverified coefficients and baseline, imputation, ignored follow-up time |
| Interpretation | Clinical implications and next steps | Partial | Educational only; clinical deployment checklist in README |

---

## Executive Summary

**Objective:** Demonstrate the analytical pipeline (not true validation) for the Han 2012 survival nomogram and heuristic recurrence model on TCGA gastric adenocarcinoma cohort with fully imputed surgical variables.  
**Cohort:** TCGA PanCanAtlas stomach adenocarcinoma (STAD), n=436, enriched for advanced stages.  
**Models:** Han 2012 Cox survival nomogram (baseline survival estimated); heuristic logistic recurrence model (illustrative coefficients).  

**Key Findings:**
- Mean predicted 5-year survival: ~81% (Han 2012 re-implementation); observed in TCGA: about 38% (Kaplan-Meier). The re-implementation is far too optimistic here.
- Recurrence model Brier score vs. disease-free status: 0.502. Always predicting the observed rate (46 of 256, 18%) would score 0.147.
- High-risk distribution: median recurrence risk 86.6%; 77% classified Very High Risk (reflects advanced cohort).
- Correlation (recurrence vs. survival): r = -0.456 (95% CI: -0.510– -0.390; moderate inverse relationship).
- Han 2012 re-implementation, AUC vs. recorded disease-free status: 0.49 (n=256, 46 events). This is no better than chance.

**Limitations:**
- Coefficients and baseline survival of the Han 2012 re-implementation are not verified against the paper.
- Tumor size and node counts are imputed for all patients.
- Follow-up time and censoring are ignored.
- Non-representative cohort (genomic selection bias; incomplete follow-up detail).

**Conclusion:** The TCGA run is a pipeline demonstration illustrating harmonization, dual-model execution, and diagnostic tooling; it should not be interpreted as external validation until applied to a cohort with measured surgical variables and aligned endpoints.

---

## Methods Overview

- **Design:** Pipeline demonstration on retrospective genomic cohort (TCGA STAD, 2018 release); unsuitable for true external validation because surgical predictors are fully imputed.
- **Predictors:** TNM stage, age, sex; tumor location from the ICD-10 subsite; deterministic imputation for tumor size and LN metrics.
- **Outcomes:** Disease-free status (proxy) for recurrence calibration; survival predictions are model-generated using estimated S₀(t) values (S₅=0.52, S₁₀=0.43).
- **Performance Metrics:** Risk distribution summaries, Brier score vs. DFS, prognosis category counts, correlation between recurrence and survival outputs. Time-to-event calibration has not been assessed yet, although TCGA provides OS times for 435 of 440 patients.
- **Software:** `risk_calculator.py` (dual-model pipeline), Matplotlib visualizations; reproducible via `python3 risk_calculator.py --data data/tcga_2018_clinical_data.tsv`.

---

## Sensitivity Analysis: Lymph Node Yield

### Clinical Motivation

Adequate lymph node harvest is critical for accurate gastric cancer staging (Will Rogers phenomenon). Insufficient lymphadenectomy leads to stage migration, underestimated recurrence risk, and potential undertreatment.

### Methodological Approach

- **Test Case:** T2N1 patient with 2 positive nodes (fixed).  
- **Variable:** Total lymph nodes examined (10–40).  
- **Metric:** Predicted 5-year recurrence risk (heuristic model).

### Results

| LN Yield | LN Ratio | Predicted Risk | Change from Baseline |
|----------|----------|----------------|----------------------|
| 10 | 0.20 | 68.4% | Reference |
| 15 | 0.13 | 64.8% | -3.6% |
| 20 | 0.10 | 62.9% | -5.5% |
| 25 | 0.08 | 61.8% | -6.6% |
| 30 | 0.067 | 61.1% | -7.3% |
| 35 | 0.057 | 60.5% | -7.9% |
| 40 | 0.05 | 60.1% | -8.3% |

### Interpretation

These differences follow directly from the hand-chosen LN-ratio coefficient. They describe the formula, not a clinical effect.

### Model Behavior

The model penalizes inadequate lymph node harvest via the LN ratio term:

```
logit(p) = ... + 2.4 × (positive_LN / total_LN)
```

Lower denominator (inadequate harvest) → Higher ratio → Higher predicted risk.

### Limitations of This Analysis

- Assumes positive node count fixed (clinical scenarios may vary).  
- Does not model stage migration explicitly.  
- Ignores nodal basin distribution (D1 vs. D2 dissection).

---

## AUC Close to 0.5

The AUC of the Han 2012 re-implementation against the recorded disease-free status is 0.49 (n=256, 46 events; 95% CI roughly 0.4 to 0.6). This is indistinguishable from chance. It is not evidence of a systematically reversed ranking.

The cause is open. Possible reasons are errors in the unverified coefficients, the imputed node counts, the mixed AJCC editions, and the ignored follow-up time. Earlier versions of this report ruled out a defect in the coefficients; there was no basis for that.

---

## Patient Exclusion Criteria: Known Gap

The Han 2012 Cox model was developed on patients meeting specific inclusion criteria (documented in `models/han2012_jco.json`):

- R0 (complete) resection only
- D2 lymphadenectomy
- Minimum 15 lymph nodes examined
- No neoadjuvant therapy reported in the development cohort

**This pipeline does not apply any of these filters to the TCGA cohort.** The only exclusion is patients with missing age (`risk_calculator.py`, `dropna(subset=["age"])`). Consequently:

- **M1 (metastatic) patients** may be scored despite the model being designed for curative-intent resection
- **Neoadjuvant recipients** are scored identically to treatment-naive patients
- **Non-D2 resections** and **R1/R2 margins** are not filtered

**Rationale:** The TCGA STAD dataset does not provide resection margin status, lymphadenectomy type, or detailed neoadjuvant fields in a format that permits reliable filtering. Applying partial exclusion criteria (e.g., filtering by the `neoadjuvant` column alone) could introduce selection bias without meaningfully improving model applicability, since the node counts remain 100% imputed regardless.

**Impact on results:** The inclusion of ineligible patients may contribute to the poor AUC and calibration. A future analysis on a surgical cohort with complete data should apply the documented inclusion criteria strictly.

---

## Recommended Next Steps

1. Re-estimate S₀(t) using local time-to-event data; report calibration plots with confidence intervals.  
2. Replace deterministic imputation with multiple imputation or exclude cases with missing surgical variables when possible.  
3. Collect prospective cohort with standardized recurrence endpoints to reassess Brier score and discrimination (C-index).  
4. Document full TRIPOD item compliance with uncertainty estimates once time-to-event data are available.  
