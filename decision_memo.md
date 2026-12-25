# Decision Memo — Onboarding Experiment

## Context
User drop-off during onboarding was identified as a key driver of early churn.
A redesigned onboarding flow was tested to improve early retention.

## Hypothesis
Reducing onboarding friction increases 7-day user retention.

## Metric
7-day retention, defined as at least one `active` event on the seventh calendar day after signup (`signup_date + 7 days`).

## Experiment Design
- Control: existing onboarding flow
- Variant: simplified onboarding flow
- Eligible sample: 4,923 control users and 4,784 variant users
- Test: two-sided two-sample proportion z-test at a 5% significance level
- Exclusions: 2 users with duplicate signup records or conflicting experiment assignments; 291 users from the January 18 cohort without a complete day-7 observation window
- Observation cutoff: 2026-01-25 21:25:33 (`MAX(event_time)` in the dump)

## Results
- Control retention: 34.43% (95% CI: 33.10%–35.76%)
- Variant retention: 35.95% (95% CI: 34.59%–37.31%)
- Absolute lift (variant - control): +1.52 percentage points (95% CI: -0.38 to +3.42 pp)
- z-statistic: -1.5709 (control minus variant)
- Two-sided p-value: 0.1162
- Sample-ratio-mismatch p-value: 0.1583
- Achieved power at the observed effect size: about 35%; about 15,434 users per group would be required for 80% power

## Interpretation
The variant shows a positive point estimate, but the difference is not statistically significant at the 95% confidence level: the confidence interval for the absolute lift includes zero. The current sample also has limited power to detect an effect of this size.

## Risks & Limitations
- Short time horizon and early retention only
- Synthetic data
- Observation cutoff approximated by the last recorded event timestamp
- Results are not sufficient evidence for a full rollout

## Recommendation
Continue or extend the experiment to reach the pre-calculated sample size before making a full rollout decision. Pre-register the day-7 metric definition, exclusion rules and analysis plan. If business constraints require action, consider a limited rollout only with ongoing monitoring of retention and guardrail metrics.
