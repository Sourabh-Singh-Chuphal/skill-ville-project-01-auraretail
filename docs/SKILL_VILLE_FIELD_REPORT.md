# Field Report: Running the Gemini Data Science Agent End-to-End on Google Cloud (Skill Ville — Project 1)

> **Code Vipassana Season 17 ("Skill Ville") Challenge Deliverable**
> Hands-on walkthrough, real benchmark metrics, two production bugs caught live, and a new reusable Agent Skill: [`bqml-cost-and-api-guard`](../.agents/skills/bqml-cost-and-api-guard/SKILL.md).

---

## What We Built & Verified

We executed **Project 1 (`project-01-data-science-agent`)** end-to-end on a live Google Cloud project across **all four execution backends** inside BigQuery Studio and Colab Enterprise—starting from raw synthetic data generation through persistent BigQuery ML models, Spark 4.0 clustering, and a semantic-gap metadata audit.

### 1. Synthetic AuraRetail Dataset (Deterministic `seed=42`)

| Table / View | Rows | Purpose |
|---|---:|---|
| `customers` | 5,000 | `19.3%` churn rate, empty `age_band` trap, undocumented `cust_tier_cd` & `chnl_src_id` |
| `orders` | 29,300 | Negative POS glitches, extreme outliers (`> $3,000`), cryptic `rev_adj_flg` |
| `support_tickets` | 2,493 | NULL `csat_score` values, escalations & resolution hours |
| `web_events` | 43,614 | 90-day session funnel events |
| `v_customer_churn_features` | 5,000 | Clean Customer-360 view for ML & Spark |
| `v_daily_region_revenue` | 1,415 | Daily regional revenue view for `ARIMA_PLUS` |

### 2. Visual Discovery in BigQuery Data Canvas (9:00 AM)

Using natural-language join prompting in Data Canvas processed just **1.22 MB** and immediately surfaced a stark tier pattern:

- **North America Tier 3:** 5,261 orders · **$759,102.40** net revenue · **22.74% churn**
- **North America Tier 1:** 2,867 orders · **$688,127.29** net revenue · **12.06% churn**
- **Europe Tier 3:** 3,577 orders · **$543,972.60** net revenue · **22.66% churn**
- **Europe Tier 1:** 1,804 orders · **$428,117.33** net revenue · **12.74% churn**

*(Note: Data Canvas initially overlapped the dual-axis churn and revenue bars instead of placing them side-by-side—a useful reminder to verify visual encodings.)*

### 3. Python EDA & Local CSV Merge (10:30 AM)

Uploading `sample_marketing_campaigns.csv` into the Colab Enterprise session `/content/` drawer and running the default Python/seaborn stage confirmed:

- Tier 3 churns nearly **2×** Tier 1 (`~23%` vs `~12%`).
- Order value distribution is strongly right-skewed (peak under `$100`).
- Campaign channel join showed **SMS** with the highest churn (`~22%`) and **Paid Social** the lowest (`~16%`).

### 4. Production Gotchas Caught Live in BigQuery DataFrames 2.0 (12:30 PM)

When we triggered the Gemini Data Science Agent with `"BigQuery DataFrames"` / `"BigFrames"`, it generated the right server-side pipeline architecture—and exposed **two real-world engineering traps**:

1. **API Mismatch + Agent Self-Healing:** `bigframes.ml.ensemble.XGBClassifier` raised:
   ```text
   TypeError: XGBClassifier.__init__() got an unexpected keyword argument 'auto_class_weights'
   ```
   Gemini caught the traceback automatically, reasoned about removing the unsupported argument, and re-ran a fixed pipeline cell on its own.
2. **800-Tree Blowup & Orphaned Backend Job:** Inspecting the compiled BigQuery ML job revealed why training stalled past 7.5 minutes:
   ```sql
   num_parallel_tree=40,  -- mapped from n_estimators=40!
   max_iterations=20      -- 40 x 20 = 800 total trees
   ```
   Even on a **5,000-row** view, that ballooned to **~20.2 GB processed** and **10.4M slot-ms**. Worse, clicking **Stop** in Colab (`KeyboardInterrupt`) only stopped the Python wait loop—the server-side BigQuery job stayed `RUNNING` until we explicitly cancelled it with `bq cancel <JOB_ID>`.

To prevent others from hitting these traps, we packaged the fix directly into the notebook (`n_estimators=2`, removed `auto_class_weights`) and created the reusable Agent Skill [`.agents/skills/bqml-cost-and-api-guard/SKILL.md`](../.agents/skills/bqml-cost-and-api-guard/SKILL.md).

### 5. Persistent BigQuery ML Models & Explainability (2:30 PM)

Running native BigQuery ML SQL directly (`sql/02_bqml_churn_model.sql` and `sql/03_bqml_revenue_forecast.sql`) persisted two governed models inside BigQuery:

#### `churn_boosted_tree_v1` (`BOOSTED_TREE_CLASSIFIER`, `AUTO_CLASS_WEIGHTS = TRUE`)
| ROC-AUC | Recall | Precision | F1 Score | Accuracy | Log Loss |
|---:|---:|---:|---:|---:|---:|
| **0.8840** | **0.7562** | 0.5914 | 0.6638 | 0.8460 | 0.4197 |

Top 5 global churn drivers from `ML.GLOBAL_EXPLAIN`:
1. `recency_days` (`0.4553`)
2. `escalated_tickets` (`0.1408`)
3. `return_rate` (`0.0822`)
4. `web_events_90d` (`0.0597`)
5. `net_lifetime_spend_usd` (`0.0541`)

Sample high-LTV retention alerts from `ML.EXPLAIN_PREDICT` (`net_lifetime_spend_usd >= 1000`):
- `CUST-000754` (Tier 2, `$4,599.73` LTV) — **82.2%** churn probability
- `CUST-004906` (Tier 1, `$2,276.51` LTV) — **81.9%** churn probability
- `CUST-001205` (Tier 3, `$2,226.54` LTV) — **81.9%** churn probability

#### `revenue_arima_plus_v1` (`ARIMA_PLUS`, 30-day multi-region forecast)
- Trained and forecasted across all 4 regions in **16 seconds** (and plotted in **3 seconds** inside the notebook).
- Captured clean weekly seasonality (e.g., APAC baseline trend `$2,823.44/day`, Monday lift `+$368` to `+$392`, Friday dip `-$270` to `-$282`).

### 6. Managed Service for Apache Spark 4.0 Segmentation (4:00 PM)

Using `DataprocSparkSession` (Spark Connect) completed `StandardScaler → PCA (k=3) → KMeans (k=4)` in **2 minutes** and stopped the session cleanly:

| Segment | Customers | Avg LTV | Avg Recency | Avg Return % | Churn Rate | Behavioral Archetype |
|---:|---:|---:|---:|---:|---:|---|
| `0` | 3,006 | `$563.45` | 109.6 d | 4.5% | 16.7% | Core Steady Shoppers |
| `1` | 469 | `$584.41` | 136.6 d | 7.4% | **55.7%** | High-Risk Dormant |
| `2` | 404 | `$192.76` | 138.3 d | **67.9%** | **43.8%** | Serial Returners |
| `3` | 1,121 | **`$2,921.52`** | **21.1 d** | 8.3% | **2.1%** | VIP Champions |

### 7. The 5:00 PM Semantic Gap Diagnostic

Querying `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` confirmed **`MISSING SEMANTIC DESCRIPTION`** across every critical business column (`chnl_src_id`, `cust_tier_cd`, `net_amount_usd`, `rev_adj_flg`). That proves why agentic analytics needs curated metadata and unstructured document grounding—setting up **Project 2: Knowledge Catalog & Context Sets**.

---

## Deliverables Included in This Repository

1. **Fixed starter notebook:** [`notebooks/01_day_in_the_life_dsa_walkthrough.ipynb`](../notebooks/01_day_in_the_life_dsa_walkthrough.ipynb) (fixed BigFrames `XGBClassifier` kwargs/tree count + seaborn 0.14 `hue` warnings).
2. **New reusable Agent Skill:** [`.agents/skills/bqml-cost-and-api-guard/SKILL.md`](../.agents/skills/bqml-cost-and-api-guard/SKILL.md) (5-point cost, API, orphan-job, semantic-gap & hygiene guardrail).
3. **This field report:** [`docs/SKILL_VILLE_FIELD_REPORT.md`](SKILL_VILLE_FIELD_REPORT.md) (ready to publish on Medium / Dev.to or link in the Skill Ville Challenge Form).

## Security Note
All environment identifiers, project IDs, and emails are strictly excluded via `.env` (gitignored) and validated with `python tests/validate_project.py`.
