# Skill Ville Project 1 — AuraRetail Agentic Data Science & Cost/API Guard

> **Code Vipassana Season 17 ("Skill Ville") Submission**
> Extended from [`AbiramiSukumaran/project-01-data-science-agent`](https://github.com/AbiramiSukumaran/project-01-data-science-agent) (Part 1 of 5: Modern Agentic Data Science Stack on Google Cloud).

![Gemini Data Science Agent Architecture](docs/images/architecture_diagram.jpg)

## What This Repository Delivers

This repo captures a **complete, live end-to-end run** of Google Cloud's **Gemini Data Science Agent** inside **BigQuery Studio & Colab Enterprise** across all four execution engines—plus **three original Challenge extensions**:

1. **New Reusable Agent Skill — [`bqml-cost-and-api-guard`](.agents/skills/bqml-cost-and-api-guard/SKILL.md):** A 5-point pre-flight audit skill that catches BigFrames `XGBClassifier` API mismatches, `n_estimators → num_parallel_tree × max_iterations` tree-count blowups, orphaned backend BigQuery jobs after `KeyboardInterrupt`, missing `INFORMATION_SCHEMA` semantic metadata, and Spark/seaborn/secret-hygiene issues.
2. **Hands-On Field Report — [`docs/SKILL_VILLE_FIELD_REPORT.md`](docs/SKILL_VILLE_FIELD_REPORT.md):** Full technical write-up with verified live metrics, root-cause analysis of two real-world BigFrames gotchas (including Gemini's automatic self-healing), and the 5:00 PM Semantic Gap bridge to Project 2.
3. **Production Fixes to the Starter Notebook — [`notebooks/01_day_in_the_life_dsa_walkthrough.ipynb`](notebooks/01_day_in_the_life_dsa_walkthrough.ipynb):** Removed unsupported `auto_class_weights=True` from `bigframes.ml.ensemble.XGBClassifier`, lowered `n_estimators=2` (preventing an **800-tree / ~20 GB** scan blowup), and fixed seaborn 0.14 `hue` deprecation warnings.

---

## Live Execution Results at a Glance

| Stage | Engine / Surface | Verified Output |
|---|---|---|
| **Dataset Load** | BigQuery (`auraretail_ds`, US) | `5,000` customers (`19.3%` churn) · `29,300` orders · `2,493` tickets · `43,614` web events · 2 views |
| **9:00 AM Discovery** | BigQuery Data Canvas | `1.22 MB` join — NA Tier 3 (`$759,102.40`, `22.74%` churn) vs Tier 1 (`$688,127.29`, `12.06%` churn) |
| **10:30 AM EDA** | Python (`pandas` / `seaborn`) | Caught missing `age_band`, negative POS glitches, outliers, and SMS (`~22%`) vs Paid Social (`~16%`) churn |
| **12:30 PM Scale** | BigQuery DataFrames 2.0 | Caught `auto_class_weights` `TypeError` (auto-healed by Gemini) + `num_parallel_tree=40 × 20 = 800` trees trap |
| **2:30 PM ML + XAI** | BigQuery ML (`BOOSTED_TREE_CLASSIFIER`) | **ROC-AUC `0.8840`** · **Recall `0.7562`** · Precision `0.5914` · F1 `0.6638` · Top driver: `recency_days` (`0.4553`) |
| **2:30 PM Forecast** | BigQuery ML (`ARIMA_PLUS`) | 30-day multi-region forecast with 95% CIs trained in **16s** (plotted in **3s**) |
| **4:00 PM Cohorts** | Managed Spark 4.0 (Spark Connect) | 4 cohorts in **2m** — VIP Champions (`2.1%` churn, `$2,921.52` LTV) vs High-Risk Dormant (`55.7%` churn) |
| **5:00 PM Audit** | `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` | Confirmed `MISSING SEMANTIC DESCRIPTION` on `cust_tier_cd`, `rev_adj_flg`, `chnl_src_id`, `net_amount_usd` |

![Day in the Life Workflow](docs/images/day_in_the_life_workflow.jpg)

---

## Real Gotchas Caught & Fixed

| Issue Encountered Live | Root Cause | Fix Included in This Repo |
|---|---|---|
| `TypeError: XGBClassifier.__init__() got an unexpected keyword argument 'auto_class_weights'` | Parameter unsupported in current `bigframes.ml.ensemble.XGBClassifier` | Removed from notebook Stage 3; use native BigQuery ML SQL (`AUTO_CLASS_WEIGHTS = TRUE`) for class weighting |
| BigFrames XGBoost training hung `7.5+ min` (`~20.2 GB` scanned, `10.4M` slot-ms) | BigFrames maps `n_estimators=40` to `num_parallel_tree=40` × `max_iterations=20` = **800 trees** | Set `n_estimators=2` in notebook; added check to [`bqml-cost-and-api-guard`](.agents/skills/bqml-cost-and-api-guard/SKILL.md) |
| Stopping the Colab cell did not stop BigQuery slot burn | `KeyboardInterrupt` only stops the Python client wait loop | Documented `bq ls -j` + `bq cancel <JOB_ID>` in the new Agent Skill |
| `sns.barplot(..., palette=...)` `FutureWarning` | Seaborn 0.14 deprecates `palette` without `hue` | Added `hue=...` and `legend=False` across all notebook bar plots |

---

## Repository Structure

```text
skill-ville-project-01-auraretail/
├── .agents/skills/
│   ├── auraretail-dsa-lab/                    # Original interactive Project 1 lab skill
│   └── bqml-cost-and-api-guard/               # NEW: 5-point BigFrames/BQML/Spark guardrail skill
├── config/
│   └── custom_instructions.md                 # Enterprise Gemini Custom Instructions for Colab Enterprise
├── data/
│   ├── generate_auraretail_data.py            # Zero-dependency synthetic dataset generator (seed=42)
│   └── sample_marketing_campaigns.csv         # Local CSV for Colab upload & join
├── infra/
│   ├── 01_enable_apis_and_iam.sh              # Enables 8 GCP APIs & 7 least-privilege IAM roles
│   ├── 02_load_bigquery_dataset.sh            # Generates data, loads 4 BigQuery tables & 2 views
│   └── 99_cleanup.sh                          # Clean dataset teardown script
├── sql/
│   ├── 01_create_analytics_views.sql          # Customer-360 view + daily regional revenue view
│   ├── 02_bqml_churn_model.sql                # BOOSTED_TREE_CLASSIFIER + ML.EVALUATE + Shapley XAI
│   └── 03_bqml_revenue_forecast.sql           # Multi-region ARIMA_PLUS 30-day forecast
├── notebooks/
│   ├── 01_day_in_the_life_dsa_walkthrough.ipynb  # Fixed runnable Colab Enterprise notebook
│   └── dsa_prompt_playbook.md                 # Engine-routing prompts for Data Canvas & DSA
├── docs/
│   ├── IMPLEMENTATION_GUIDE.md                # Step-by-step console guide & checklist
│   ├── SKILL_VILLE_FIELD_REPORT.md            # NEW: Full challenge blog post with verified metrics
│   └── images/                                # Architecture, workflow, and semantic-gap diagrams
├── tests/
│   └── validate_project.py                    # Local syntax, AST, SQL & zero-secret checks
├── .env.example                               # Parameterized config template (never commit .env!)
└── requirements.txt                           # Python dependencies
```

---

## Quickstart

### 1. Configure Environment
```bash
cp .env.example .env
# Edit .env with your PROJECT_ID, REGION (e.g., us-central1), and PRINCIPAL_EMAIL
```

### 2. Enable APIs & Load BigQuery Data
```bash
./infra/01_enable_apis_and_iam.sh
./infra/02_load_bigquery_dataset.sh
```
*(On Windows PowerShell where `.sh` or `gcloud.ps1` are restricted, run the equivalent commands with `gcloud.cmd`, `bq.cmd`, and `python`.)*

### 3. Run the Interactive Lab Skills
Open this repository in **Antigravity** (or Claude Code / Cursor / Codex):
- Type **`Start the lab`** to launch the interactive step-by-step walkthrough ([`auraretail-dsa-lab`](.agents/skills/auraretail-dsa-lab/SKILL.md)).
- Ask your agent to audit any BigFrames / BQML / Spark notebook using [`bqml-cost-and-api-guard`](.agents/skills/bqml-cost-and-api-guard/SKILL.md).

### 4. Local Validation (Zero Cloud Spend)
```bash
python tests/validate_project.py
```

### 5. Teardown (When Finished With Project 2)
```bash
./infra/99_cleanup.sh
```

---

## Series Progress (Code Vipassana Season 17 — "Skill Ville")

- [x] **Project 1:** Gemini Data Science Agent (`auraretail_ds` kept live for Project 2)
- [ ] **Project 2:** Knowledge Catalog, Semantic Enrichment & Context Sets
- [ ] **Project 3:** Zero-Copy Multi-Engine Analytics (Apache Iceberg)
- [ ] **Project 4:** AlloyDB Lakehouse Federation & Sync
- [ ] **Project 5:** Multi-Agent ADK + MCP Toolbox App

## Credits & Security Note
- Upstream lab series created by [Abirami Sukumaran](https://github.com/AbiramiSukumaran/project-01-data-science-agent) (Google Cloud).
- **Zero credentials, project IDs, or PII** are committed—all cloud identifiers are parameterized via `.env` (gitignored).
