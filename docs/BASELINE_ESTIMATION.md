# Baseline Survival: Status and Open Work

**Status: placeholder values. The earlier method is withdrawn.**

## What the code uses

S₀(5 years) = 0.52 and S₀(10 years) = 0.43.

## Where these values come from

They were adjusted by hand until the mean predicted 5-year survival in the TCGA
cohort (n=436) was about 78–80%. The value 78.4% had been noted as the mean
5-year survival of the Han et al. (2012) cohort; this still has to be checked
against the paper.

## Why this is not valid

1. **Wrong cohort.** The baseline was tuned on TCGA, not on the cohort in which
   the nomogram was developed.
2. **Wrong target.** Observed 5-year overall survival in TCGA is about 38%
   (Kaplan-Meier, 18 patients at risk at 60 months). Tuning TCGA predictions to
   about 80% makes them wrong for TCGA as well.
3. **Wrong assumption.** Earlier notes assumed a mean linear predictor near 0 and
   described the reference patient as high-risk. In this model the reference
   patient has the most favorable categories, and the mean linear predictor is
   clearly negative because of the examined-node term.
4. **It may hide another error.** The coefficient for examined nodes (−0.0943 per
   node) is implausibly strong. A low baseline partly compensates for it.

## What has to be done

1. Compare every coefficient with the Cox table in the paper, including the unit
   of the examined-node term.
2. Derive S₀(t) from the point and survival axes of the published nomogram.
3. Only then compare predictions with TCGA overall survival, using follow-up time
   and censoring.

Do not change the coefficient or the baseline separately.

## Reference

Han DS, Suh YS, Kong SH, et al. Nomogram predicting long-term survival after D2
gastrectomy for gastric cancer. *J Clin Oncol*. 2012;30(31):3834-40.
doi:10.1200/JCO.2012.41.8343
