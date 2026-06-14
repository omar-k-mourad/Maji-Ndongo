# Maji Ndogo Water Crisis — SQL Analysis Project

A data-driven investigation into the water access crisis in the fictional nation of Maji Ndogo. The project runs in two phases: **Parts 1–4** use SQL and Python to clean, audit, and transform raw survey data into an actionable infrastructure improvement plan, and **Parts 5–6** turn those findings into interactive Power BI reports that communicate the crisis to government and funding stakeholders — covering five provinces and 25+ towns.

---

## Project Overview

| Detail | Value |
|---|---|
| Database | `md_water_services` (MySQL) |
| Survey records | ~60,000 visits |
| Population covered | ~27.6 million people |
| Provinces | 5 (Akatsi, Amanzi, Hawassa, Kilimani, Sokoto) |
| Survey period | January 2021 – July 2023 (924 days) |
| Tools | MySQL, Python, Jupyter, pandas, seaborn, matplotlib, Power BI |

---

## Phase 1 — SQL & Python Notebooks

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

## Phase 2 — Power BI Reports

With the analysis complete, the project pivots from *finding* the truth to *telling* it. President Aziza Naledi tasked the team with turning the survey findings into a clear, compelling report for national and local governments and funders. These two parts build that report in Power BI, adding a new dimension to the analysis: the **gender composition** of water queues (derived by Sanaa's team using machine learning on field photographs) and a decade of **water-source-related crime** data.

### Part 5 — [Visualising Maji Ndogo's Past](part%205/Maji-Ndongo.pbix)

A first Power BI report built on a single flattened table (`Md_summary.csv`), used to recreate the key SQL findings visually and explore the new gender data before committing to a full data model.

**Data source:** `Md_summary.csv` (~60,000 rows, one table) — imported with data-type fixes for `percent_male`, `percent_female`, and `percent_child` (Power BI loads them as text by default).

**Report pages and visuals:**

| Page | Visuals |
|---|---|
| **National** | Pie chart of population by location type (rural vs. urban); clustered column of people served by water source type |
| **Province** | Shape map of the five provinces (using `MD_Provinces.json` / `MD_Map.png`) shaded by water source distribution |
| **Queue & Gender** | Average queue time by day of week; queue-time line chart by hour and day; average male/female/child queue composition per week; scatter of people served vs. average queue time |

**New dimension:** Field photographs were analysed with machine learning to estimate the **percentage of men, women, and children** in each queue — surfacing the gender inequality embedded in water collection.

---

### Part 6 — [Moulding Data into Visual Stories](part%206/Maji_Ndongo_Report.pbix)

The full stakeholder report. This part levels up from one flat table to a proper **multi-table data model** imported from an Excel workbook, then recreates and extends the visuals across four themed pages — culminating in the new crime analysis.

**Data source:** `Md_water_services_data.xlsx` (multiple related tables: `location`, `visits`, `water_source`, `well_pollution`, `queue_composition`, `water_source_related_crime`).

**Data modelling work:**
- Fixed column headers on `location` via Power Query so relationships resolved automatically
- Removed Sanaa's redundant identifier column from `queue_composition`
- Connected `water_source_related_crime` to the model by linking its non-unique `loc_id` through a table with a **unique set of `location_id`s** — avoiding a problematic many-to-many relationship
- Set all 1-to-many relationships to **single-directional filtering** to keep filter behaviour predictable

**Report pages and visuals:**

| Page | Visuals |
|---|---|
| **National** | Province shape map by people served; population pie (rural/urban); treemap and clustered column of water source types; water-source breakdown by town |
| **Queue** | Queue traffic line chart by hour and day; average queue time by day; gender queue-composition donut; total time in queue by province |
| **Pollution** | Province shape map by pollution; donut of well results (clean vs. chemically/biologically contaminated) |
| **Crime** | Crime counts by type; victim gender split; crime by hour of day; crime by day and type; crime by province |

**New dimension:** A decade of `water_source_related_crime` records links long queues and water scarcity to incidents (harassment, assault, murder, and more) at or near water sources — disproportionately affecting women and girls.

---

## Database Schema

![ERD — md_water_services](./part%203/md_water_service_ERD.png)

---

## Setup

1. Import the `md_water_services` database into a local MySQL instance
2. Install Python dependencies:
   ```bash
   pip install jupysql pymysql sqlalchemy pandas seaborn matplotlib
   ```
3. Run notebooks in order — each part builds on the tables and views created by the previous one
4. For the Power BI reports (Parts 5–6), open the `.pbix` files in [Power BI Desktop](https://powerbi.microsoft.com/desktop/). The data is bundled in the accompanying `Md_summary.csv` and `Md_water_services_data.xlsx` files; if you re-import, copy the data files locally first to avoid slow loads

---

## Results Summary

| Metric | Value |
|---|---|
| People without safe water access | ~18.8 million |
| Shared tap locations to upgrade | ~5,767 sources |
| Wells requiring filtration | Thousands (chemical + biological) |
| Corrupt employees identified | 4 |
| Engineer job records created | 25,398 |
| Interactive Power BI reports | 2 (single-table + full data model) |
| New analytical dimensions added | Queue gender composition; water-source-related crime |
