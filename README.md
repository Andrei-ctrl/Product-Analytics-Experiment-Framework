# Product Analytics & Experimentation Framework

An end-to-end product analytics case study that connects PostgreSQL event modeling, SQL-based cohort aggregation, Python statistical testing and evidence-based product decision-making.

## Business question

Does a simplified onboarding flow improve early user retention in a SaaS product?

- **Control:** existing onboarding flow.
- **Variant:** simplified onboarding flow.
- **Target metric:** activity on the seventh calendar day after signup.
- **Statistical method:** two-sample proportion z-test, with a 5% significance threshold.
- **Data:** synthetic user events, supplied as a PostgreSQL dump.

## Architecture — UML sequence diagram

The diagram describes the current implementation, including its metric-validation limitation.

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
    Note over NB,DB: Current query does not enforce day-seven activity
    DB-->>NB: Group-level user and activity counts
    NB->>Stats: Two-sample proportion z-test
    Stats-->>NB: z-statistic and p-value
    NB->>NB: Calculate rates and plot comparison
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

The committed notebook reports the following results from its current activity proxy:

| Metric | Control | Variant |
| --- | ---: | ---: |
| Users counted | 5,077 | 4,925 |
| Users with activity | 1,754 | 1,781 |
| Activity rate | 34.5% | 36.2% |

- Absolute lift: approximately **+1.7 percentage points**.
- z-statistic: -1.6886 (control minus variant).
- Two-sided p-value: **0.0913**.

The observed difference is positive but not statistically significant at the 5% level. The [decision memo](decision_memo.md) recommends continuing the experiment before a full rollout. These are historical notebook outputs, not newly reproduced results or validated day-seven retention estimates.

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
python -m jupyter notebook
```

Use a fresh database. Open `notebooks/04_ab_test.ipynb`, configure the local SQLAlchemy connection string with your database credentials, and run the cells in order. Do not commit real credentials.

## Repository structure

| File | Responsibility |
| --- | --- |
| [sql/product_analytics.sql](sql/product_analytics.sql) | Database schema, analytical views and synthetic event records |
| [notebooks/04_ab_test.ipynb](notebooks/04_ab_test.ipynb) | SQL extraction, proportion testing and visualization |
| [decision_memo.md](decision_memo.md) | Business interpretation and rollout recommendation |
| [requirements.txt](requirements.txt) | Python dependencies |

## Technology stack

PostgreSQL · SQL · Python · pandas · NumPy · SQLAlchemy · psycopg2 · statsmodels · Matplotlib · Jupyter

## Limitations and next steps

- **Metric correctness:** the current notebook joins signup users to any active event by user ID; it does not compare activity dates with signup date plus seven days. Correct this before interpreting the result as day-seven retention.
- **Assignment integrity:** the dump contains examples of users with multiple signup records or conflicting group assignments. Validate unique experiment assignment and deduplicate users before testing independent proportions.
- **Observation window:** exclude cohorts without a complete seven-day follow-up period.
- **Statistical rigor:** add confidence intervals, sample-ratio checks, and prospective sample-size/power calculations. A non-significant result alone does not establish insufficient power.
- **Reproducibility:** pin dependency versions, externalize database credentials and add automated metric-validation tests.
- **Scope:** synthetic data and a notebook-based analysis, not a live experimentation platform.

## Skills demonstrated

Event-based relational modeling, analytical SQL, cohort analysis, hypothesis testing, Python data analysis, visualization and communication of statistical findings to product stakeholders.
