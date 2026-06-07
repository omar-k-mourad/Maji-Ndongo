# Maji Ndogo Water Crisis — SQL Analysis Project

A data-driven investigation into the water access crisis in the fictional nation of Maji Ndogo. Across four analytical notebooks, raw survey data is cleaned, audited, and transformed into an actionable infrastructure improvement plan covering five provinces and 25+ towns.

---

## Project Overview

| Detail | Value |
|---|---|
| Database | `md_water_services` (MySQL) |
| Survey records | ~60,000 visits |
| Population covered | ~27.6 million people |
| Provinces | 5 (Akatsi, Amanzi, Hawassa, Kilimani, Sokoto) |
| Survey period | January 2021 – July 2023 (924 days) |
| Tools | MySQL, Python, Jupyter, pandas, seaborn, matplotlib |

---

## Notebooks

### Part 1 — [Water Crisis Survey Exploration](part%201/water_crisis_survey_exploration.ipynb)

The first look at a freshly loaded 60,000-record survey database. This notebook establishes the schema, understands each table, and begins surfacing data quality issues.

**Key work:**
- Explored all 8 database tables via the `data_dictionary` and direct queries
- Categorised the 5 water source types (river, well, shared tap, tap in home, broken tap in home) and their characteristics
- Identified shared taps with queue times exceeding 8 hours
- Detected and corrected 64 mislabelled pollution records in `well_pollution` where biological contamination was recorded as "Clean"

---

### Part 2 — [Data Cleaning and Access Patterns](part%202/data_cleaning_and_access_patterns.ipynb)

With the database understood, this notebook shifts to cleaning the data, recognising top field workers, and drawing the first meaningful insights about water access patterns across the country.

**Key work:**
- Standardised all 56 employee email addresses and trimmed trailing whitespace from phone numbers
- Identified the top 3 field surveyors by visit count (Bello Azibo, Pili Zola, Rudo Imani)
- Calculated that **shared taps serve 43% of the population** (~2,071 people per tap on average) — making them the highest-priority improvement target
- Analysed queue times by day and hour: Saturday queues average **247 minutes** — roughly 3× higher than any weekday — with clear morning and evening peak windows on weekdays
- Ranked shared tap locations by population served to guide improvement priority
- Outlined a preliminary plan of action for water source improvements

**Key insight:** The average queue time (excluding home taps) is **123 minutes** — over two hours of daily burden for millions of residents.

---

### Part 3 — [Corruption Audit and Investigation](part%203/corruption_audit_and_investigation.ipynb)

An independent auditor re-examined 1,620 locations and found discrepancies between their scores and the database records. This notebook integrates the auditor's report and uses statistical analysis to identify corrupt field employees.

**Key work:**
- Imported the auditor's report into the database as `auditor_report`
- Generated an Entity Relationship Diagram (ERD) to map all table relationships
- Joined the auditor's scores against the employee survey records and found **102 mismatched records** across 17 employees
- Used the average error count as a statistical threshold to isolate **4 suspect employees** with significantly more discrepancies than their peers
- Cross-referenced the auditor's written statements against suspect employee records to confirm the pattern of data tampering

**Key finding:** 4 employees — Bello Azibo, Zuriel Matembo, Malachi Mavuso, and Lalitha Kaburi — were identified as suspects and flagged for escalation to the appropriate authorities.

---

### Part 4 — [Infrastructure Improvement Plan](part%204/infrastructure_improvement_plan.ipynb)

The final analytical notebook translates all findings into a concrete, database-backed action plan that engineering teams can execute in the field.

**Key work:**
- Built `combined_analysis_table`, a consolidated view joining `location`, `visits`, `water_source`, and `well_pollution` (filtered to `visit_count = 1` to avoid duplicates)
- Pivoted water source data by **province** and **town** to show the percentage of population relying on each source type
- Identified Sokoto as the province with the highest river water dependency (21%) — first target for well-drilling teams
- Identified Amanzi as having the most broken home infrastructure — 94% of taps in Amina are non-functional
- Created the `Project_progress` table to track repair status (Backlog / In progress / Complete) with fields for address, source type, improvement type, completion date, and engineer comments
- Populated `Project_progress` with **25,398 records** from the `sources_to_improve` view

**Improvement logic (CASE statement):**

| Condition | Assigned Improvement |
|---|---|
| Well — chemical contamination | Install RO filter |
| Well — biological contamination | Install UV and RO filter |
| River | Drill well |
| Shared tap — queue > 30 min | Install X taps nearby (X = `FLOOR(time_in_queue / 30)`) |
| Broken home tap | Diagnose infrastructure |

---

## Database Schema

```
employee ──────────┐
                   │ assigned_employee_id
location ──────────┤
    │ location_id  │
    └──── visits ──┘
              │ source_id
              ├──── water_source
              ├──── water_quality
              └──── well_pollution (source_id)

auditor_report (location_id → visits.location_id)
global_water_access (reference — national/global benchmarks)
```

---

## Setup

1. Import the `md_water_services` database into a local MySQL instance
2. Install Python dependencies:
   ```bash
   pip install jupysql pymysql sqlalchemy pandas seaborn matplotlib
   ```
3. Run notebooks in order — each part builds on the tables and views created by the previous one

---

## Results Summary

| Metric | Value |
|---|---|
| People without safe water access | ~18.8 million |
| Shared tap locations to upgrade | ~5,767 sources |
| Wells requiring filtration | Thousands (chemical + biological) |
| Corrupt employees identified | 4 |
| Engineer job records created | 25,398 |
