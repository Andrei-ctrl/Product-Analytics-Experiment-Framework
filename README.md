# Product Analytics & Experimentation Framework

An end-to-end product analytics case study that connects PostgreSQL event modeling, SQL-based cohort aggregation, Python statistical testing and evidence-based product decision-making.

## Business question

Does a simplified onboarding flow improve early user retention in a SaaS product?

- **Control:** existing onboarding flow.
- **Variant:** simplified onboarding flow.
- **Target metric:** activity on the seventh calendar day after signup (`signup_date + 7 days`), with a unique experiment assignment and a complete observation window.
- **Statistical method:** two-sided two-sample proportion z-test, with a 5% significance threshold, confidence intervals, sample-ratio check and power analysis.
- **Data:** synthetic user events, supplied as a PostgreSQL dump.

## Architecture — UML sequence diagram

The diagram describes the current implementation, including metric validation and cohort exclusions.

```mermaid
sequenceDiagram
    actor Analyst
    participant Dump as PostgreSQL SQL dump
    participant DB as analytics.events
    participant NB as Jupyter notebook
    participant Stats as statsmodels
    participant Memo as Decision memo
    Analyst->>Dump: Restore synthetic dataset
    Dump->>DB: Create schema, table, views and events
    Analyst->>NB: Run experiment analysis
    NB->>DB: Query signup cohorts and active users via SQLAlchemy
    Note over NB,DB: Validate unique assignment, complete day-7 window and exact day-7 activity
    DB-->>NB: Validated group-level user and activity counts
    NB->>Stats: Two-sample proportion z-test, confidence intervals and power analysis
    Stats-->>NB: z-statistic, p-value, confidence intervals and power
    NB->>NB: Calculate rates and plot comparison with confidence intervals
    Analyst->>Memo: Interpret results and limitations
    Memo-->>Analyst: Recommend further experimentation
```

## Data model

The database contains one event table and three derived views. The notebook queries the event table directly; the views support broader product analytics but are not dependencies of the A/B test.

```mermaid
classDiagram
    class Events {
        +bigint event_id
        +bigint user_id
        +timestamp event_time
        +text event_type
        +text platform
        +text experiment_group
    }
    class UsersView {
        +bigint user_id
        +timestamp signup_time
        +timestamp last_seen
        +text experiment_group
    }
    class DailyActivityView {
        +bigint user_id
        +date activity_date
        +bigint events_count
    }
    class FunnelEventsView {
        +bigint user_id
        +text event_type
        +timestamp first_event_time
    }
    class ExperimentNotebook
    UsersView ..> Events : aggregates
    DailyActivityView ..> Events : aggregates
    FunnelEventsView ..> Events : filters and aggregates
    ExperimentNotebook ..> Events : queries
```

| Database object | Purpose |
| --- | --- |
| `analytics.events` | Event-level records with user, timestamp, platform and experiment assignment |
| `analytics.users` | First and last event timestamps and aggregated experiment group |
| `analytics.daily_activity` | Daily event counts per user |
| `analytics.funnel_events` | First occurrence of signup, onboarding completion, feature view and purchase |

## Experiment results

The corrected notebook validates experiment assignment and the day-7 observation window before computing retention:

- Excluded **2 users** with duplicate signup records and conflicting experiment assignments.
- Excluded **291 users** from the January 18 signup cohort because their full day-7 calendar date is not covered by the observation cutoff (`2026-01-25 21:25:33`).

| Metric | Control | Variant |
| --- | ---: | ---: |
| Eligible users | 4,923 | 4,784 |
| Users active on day 7 | 1,695 | 1,720 |
| Day-7 retention | 34.43% | 35.95% |
| 95% CI (normal approximation) | 33.10%–35.76% | 34.59%–37.31% |

- Absolute lift (variant minus control): **+1.52 percentage points** (95% CI: -0.38 to +3.42 pp).
- z-statistic: -1.5709 (control minus variant).
- Two-sided p-value: **0.1162**.
- Sample-ratio-mismatch check: p = 0.1583.
- Achieved power at the observed effect size: about 35%; detecting this effect with 80% power would require about 15,434 users per group.

The observed difference is positive but not statistically significant at the 5% level. The [decision memo](decision_memo.md) recommends extending the experiment and pre-registering the analysis before a full rollout decision.

## Reproduce the analysis

Prerequisites: Python, PostgreSQL 18 (the dump was generated using PostgreSQL 18.1), and a local PostgreSQL role named postgres.

```bash
git clone https://github.com/Andrei-ctrl/Product-Analytics-Experiment-Framework.git
cd Product-Analytics-Experiment-Framework
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
createdb -U postgres product_analytics
psql -U postgres -d product_analytics -v ON_ERROR_STOP=1 -f sql/product_analytics.sql
export DATABASE_URL="postgresql+psycopg2://postgres:password@localhost:5432/product_analytics"
python -m jupyter notebook
```

Use a fresh database. The notebook reads the connection string from the `DATABASE_URL` environment variable and uses a local placeholder fallback if it is not set. Open `notebooks/04_ab_test.ipynb` and run the cells in order. Do not commit real credentials.

## Repository structure

| File | Responsibility |
| --- | --- |
| [sql/product_analytics.sql](sql/product_analytics.sql) | Database schema, analytical views and synthetic event records |
| [notebooks/04_ab_test.ipynb](notebooks/04_ab_test.ipynb) | Data-quality checks, validated day-7 SQL aggregation, proportion testing, confidence intervals, power analysis and visualization |
| [decision_memo.md](decision_memo.md) | Business interpretation and rollout recommendation |
| [requirements.txt](requirements.txt) | Pinned Python dependencies |

## Technology stack

PostgreSQL · SQL · Python · pandas · NumPy · SQLAlchemy · psycopg2 · statsmodels · SciPy · Matplotlib · Jupyter

## Validation and remaining limitations

Implemented in the notebook:

- **Metric correctness:** day-7 retention requires an `active` event on the calendar date `signup_date + 7 days`, not any `active` event.
- **Assignment integrity:** users with duplicate signup records or conflicting experiment assignments are excluded.
- **Observation window:** signup cohorts whose full day-7 calendar date is not covered by the data cutoff are excluded.
- **Statistical rigor:** confidence intervals, a sample-ratio-mismatch check and achieved/required sample-size power calculations are reported.

Remaining limitations:

- **Synthetic data and cutoff approximation:** the observation cutoff is approximated by `MAX(event_time)`, and the dataset is synthetic.
- **Scope:** notebook-based analysis rather than a live experimentation platform.
- **Next steps:** pre-register the metric and exclusions, add automated metric-validation tests, and monitor retention and guardrail metrics during any limited rollout.

## Skills demonstrated

Event-based relational modeling, analytical SQL, cohort analysis, hypothesis testing, confidence intervals, power analysis, Python data analysis, visualization and communication of statistical findings to product stakeholders.
