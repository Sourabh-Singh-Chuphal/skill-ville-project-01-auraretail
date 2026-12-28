---
name: bqml-cost-and-api-guard
description: >-
  Audits BigQuery DataFrames (BigFrames 2.0), BigQuery ML SQL, and PySpark
  notebooks for real-world cost blowups, API mismatches, orphaned backend jobs,
  and missing semantic metadata before running on Google Cloud. Built as a
  Code Vipassana Season 17 ("Skill Ville") extension to Project 1.
---

# BigFrames, BQML & Spark Cost/API Guard Skill

Use this skill whenever reviewing, generating, or debugging a Colab Enterprise /
BigQuery Studio notebook that uses `bigframes`, BigQuery ML (`CREATE MODEL`),
or Managed Service for Apache Spark (`DataprocSparkSession`).

## 5-Point Pre-Flight Checklist

### 1. BigFrames `XGBClassifier` API Compatibility
- **Check:** Scan for `bigframes.ml.ensemble.XGBClassifier(... auto_class_weights=...)`.
- **Issue:** Recent BigFrames releases raise
  `TypeError: XGBClassifier.__init__() got an unexpected keyword argument 'auto_class_weights'`.
- **Fix:** Remove `auto_class_weights` from `bigframes.ml.ensemble.XGBClassifier`, or
  use native BigQuery ML SQL (`MODEL_TYPE = 'BOOSTED_TREE_CLASSIFIER'` with
  `AUTO_CLASS_WEIGHTS = TRUE`) when class balancing is required.

### 2. Tree-Count Multiplication Trap (`n_estimators` → `num_parallel_tree`)
- **Check:** Scan for `XGBClassifier(n_estimators=N)` in BigFrames where `N >= 10`.
- **Issue:** BigFrames compiles `n_estimators` into BigQuery ML's
  `num_parallel_tree`, which multiplies against `max_iterations` (default `20`).
  For example, `n_estimators=40` compiles into **40 × 20 = 800 trees**, causing
  multi-GB scans and 8+ minute training jobs even on a 5,000-row table.
- **Fix:** Use `n_estimators=1` or `2` for prototyping in BigFrames, or train
  directly in BigQuery ML SQL where `num_parallel_tree` defaults to `1`.

### 3. Orphaned Backend Jobs After `KeyboardInterrupt`
- **Check:** Whenever a user interrupts or stops a slow BigFrames / BQML notebook
  cell, verify the server-side BigQuery job is actually cancelled.
- **Commands:**
  ```bash
  bq --project_id="<PROJECT_ID>" ls -j --max_results=10
  bq --project_id="<PROJECT_ID>" cancel "<JOB_ID>"
  ```
- **Why:** Stopping the Python client (`KeyboardInterrupt`) stops waiting for the
  response, **not** necessarily the running BigQuery job consuming slots/credits.

### 4. Semantic Gap Audit Before Modeling
- **Check:** Run a metadata check on key identifier, tier, and flag columns
  before trusting agent-generated SQL or ML interpretations:
  ```sql
  SELECT
    table_name,
    column_name,
    data_type,
    COALESCE(description, 'MISSING SEMANTIC DESCRIPTION') AS column_description
  FROM `<PROJECT_ID>.<BQ_DATASET>.INFORMATION_SCHEMA.COLUMN_FIELD_PATHS`
  ORDER BY table_name, column_name;
  ```
- **Why:** Undocumented numeric codes (such as `cust_tier_cd = 1` vs `3`) and
  adjustment flags (`rev_adj_flg = 'Y'`) silently invert business reasoning.

### 5. Spark Lifecycle & Hygiene Checks
- Confirm `spark.stop()` is called after `DataprocSparkSession` jobs finish.
- Confirm `sns.barplot(..., palette=...)` passes `hue=...` and `legend=False`
  (avoids seaborn 0.14+ deprecation warnings).
- Confirm zero hardcoded project IDs, emails, API keys, or tokens exist in
  tracked files (parameterize via `.env` and gitignore it).
