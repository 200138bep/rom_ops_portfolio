# ROM Ops Analytics Portfolio
**Ashwini Suresh** · ashwini.suresh140@gmail.com

> Three end-to-end Resource Operations projects built on real, publicly available datasets.
> Each project directly mirrors the day-to-day responsibilities of a Resource Operations (ROM Ops) / Data Integrity Analyst role.

---

## Projects

### 01 · Resource Utilization & Burnout Risk Tracker
**Script:** `scripts/01_utilization_tracker_ibm.py`
**Dataset:** IBM HR Analytics Attrition Dataset — 1,470 real employee records

**What it does:**
- Calculates a Utilization Score per employee using 4 IBM HR signals: OverTime, WorkLifeBalance, JobInvolvement, and HourlyRate relative to department peers
- Classifies every employee: 🔴 Burnout Risk (>85) / 🟢 Healthy (55–85) / 🟡 Bench Risk (<55)
- Validates flags against IBM's own Attrition field — burnout-flagged employees showed **2x higher attrition** than healthy ones
- Surfaces department-level capacity risk: Sales had the highest overtime rate (28.7%), HR had the highest bench risk (66.7%)
- Outputs Power BI-ready CSVs: full utilization report, department risk summary, burnout and bench watchlists

**Key finding:** 28.3% of IBM's workforce was on overtime. Burnout Risk employees left at 2x the rate of Healthy employees — confirming the scoring model predicts real outcomes.

---

### 02 · Time-to-Staff Bottleneck & Process Pipeline
**Script:** `scripts/02_time_to_staff_hr.py`
**Dataset:** Huebner HR Dataset — 311 real hiring records (2006–2018)

**What it does:**
- Calculates time-to-hire per employee using real DateofHire fields and industry-benchmark lead times per recruitment source
- Computes a **Friction Score** per department (weighted: avg lead time 65%, SLA breach rate 35%)
- Ranks departments by bottleneck severity with efficiency tiers: 🟢 High / 🟡 Moderate / 🟠 Low / 🔴 Critical
- Compares all 8 recruitment sources by speed and fast-track rate
- Structured as an **Alteryx Designer equivalent ETL pipeline**: Input → Cleanse → Formula → Summarize → Join → Output

**Key finding:** Employee Referrals averaged 15 days (87% fast-track rate) vs Diversity Job Fair at 38 days — a 2.5x difference that tells leadership exactly where to invest sourcing budget.

---

### 03 · Salesforce CRM Data Audit Pipeline
**Script:** `scripts/03_sf_crm_audit_pipeline.py`
**Dataset:** Live Salesforce Developer Org export — real Opportunities, Contacts, Users

**What it does:**
- Loads real Salesforce exports (Opportunities, Contacts, Users) with actual Salesforce field names
- Maps Salesforce's 9 native pipeline stages → ROM lifecycle stages (Opportunity → Staffed → Active → Nearing End → Closed)
- Flags data quality issues:
  - 🔴 **Zombie Opportunities** — open opps with no Next Step logged (found 7 in live data)
  - 🔴 **Expired Assignments** — resources still billing to closed projects (found 25)
  - 🟡 **Nearing End alerts** — opps closing within 14 days
  - 🟠 **Stale Opportunities** — open opps with no recent activity
- Generates weekly status report covering $3.9M pipeline across all lifecycle stages

**Key finding:** 7 real Salesforce records — including "Dickenson Mobile Generators" and "Pyramid Emergency Generators" — were sitting open with no action plan. 25 real contacts were still billing to projects that had already closed weeks earlier.

---

## How to Run

### Setup
```bash
git clone https://github.com/ashwinisb200138/rom-ops-portfolio.git
cd rom-ops-portfolio
pip install pandas numpy
```

### Download the datasets
Place these files in the `data/` folder before running:

| File | Source |
|------|--------|
| `WA_Fn-UseC_-HR-Employee-Attrition.csv` | [IBM HR Analytics — Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) |
| `HRDataset_v14.csv` | [Huebner HR Dataset — Kaggle](https://www.kaggle.com/datasets/rhuebner/human-resources-data-set) |
| `opportunities.csv` | Export from your own Salesforce Developer Org |
| `contacts.csv` | Export from your own Salesforce Developer Org |
| `users.csv` | Export from your own Salesforce Developer Org |


### Run each project
```bash
# Project 1 — Utilization Tracker
cd scripts
python 01_utilization_tracker_ibm.py

# Project 2 — Time-to-Staff Pipeline
python 02_time_to_staff_hr.py

# Project 3 — Salesforce CRM Audit
python 03_sf_crm_audit_pipeline.py

## Power BI Dashboard Guide

| Visual | File | Chart Type |
|--------|------|------------|
| Utilization Heatmap | `ibm_utilization_report.csv` | Matrix — Employee vs Dept, color by utilization_score |
| Burnout/Bench KPIs | `ibm_dept_capacity_risk.csv` | KPI cards — burnout_pct, bench_pct per dept |
| Friction Score Bar | `hr_dept_friction_scores.csv` | Horizontal bar, sorted by friction_score desc |
| Recruitment Source Speed | `hr_recruitment_source_analysis.csv` | Bar chart — avg_time_to_hire by source |
| Weekly Flags Table | `sf_weekly_status_report.csv` | Table with conditional formatting on flag_type |
| Pipeline Summary | `sf_pipeline_summary.csv` | Funnel or stacked bar by rom_lifecycle_stage |

---

## Tech Stack
- **Python** — Pandas, NumPy
- **SQL** — PostgreSQL, DBeaver
- **ETL** — Alteryx Designer (Core + Advanced certified)
- **BI** — Power BI, Tableau
- **CRM** — Salesforce Developer Org

---
## About
B.Tech Engineering Physics — NIT Calicut (2024)
Alteryx Designer Core & Advanced Certified | Google Data Analytics Professional Certificate
