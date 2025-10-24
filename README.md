# construction-kpi-dashboard


#!/usr/bin/env bash
# create_readme.sh
# Run: bash create_readme.sh
# This script creates README.md for the Construction Market KPI Dashboard project.

cat > README.md <<'EOF'
# Construction Market KPI Dashboard

**Project:** Construction Market KPI Dashboard  
**Goal:** Identify and analyze construction projects across major Indian cities (status, cost, completion timeline) using a 500+ row dummy dataset and Excel pivot tables.

---

## Project Overview
A data-driven Excel dashboard that consolidates construction project listings to deliver market insights. The dashboard uses pivot tables, pivot charts, and simple calculated fields to produce KPIs and visualizations for stakeholders and analysts.

---

## Dataset
- **File:** `construction_market_data_500.xlsx`  
- **Columns:** `Project Name | Builder Name | Location | Status | Cost (INR Cr) | Completion Date`  
- **Records:** 500+ synthetic entries (dummy data used for prototyping and dashboarding)

---

## Key KPIs (calculated in Excel)
- **Total Projects** (Count of Project Name)  
- **Projects by Status** (Ongoing / Completed / Upcoming)  
- **Average Project Cost** (Mean of Cost (INR Cr))  
- **Total Investment by Builder** (Sum of Cost by Builder)  
- **Projects Completed per Year** (Count grouped by Year)

---

## Pivot Tables & Visualizations (recommended)
1. **Pivot_Status**  
   - Rows: `Status`  
   - Values: Count of `Project Name`  
   - Chart: Pie / Column — *Project Status Distribution*

2. **Pivot_City_Projects**  
   - Rows: `Location`  
   - Values: Count of `Project Name`  
   - Chart: Bar — *Total Projects by City*

3. **Pivot_Builder_Cost**  
   - Rows: `Builder Name`  
   - Values: Sum of `Cost (INR Cr)`  
   - Chart: Bar — *Total Project Investment by Builder*

4. **Pivot_City_AvgCost**  
   - Rows: `Location`  
   - Values: Average of `Cost (INR Cr)`  
   - Chart: Column — *Average Project Cost by City*

5. **Pivot_City_Status**  
   - Rows: `Location`, Columns: `Status`  
   - Values: Count of `Project Name`  
   - Chart: Stacked Column — *City-wise Project Status*

6. **Pivot_Completion_Timeline**  
   - Rows: `Completion Date` (group by **Year** or **Month**)  
   - Values: Count of `Project Name` / Sum of `Cost (INR Cr)`  
   - Chart: Line / Scatter — *Project Completion Timeline*

> **Important:** If "Group..." is not available, ensure `Completion Date` column is real Excel date type. Use `=DATEVALUE()` then `=YEAR()` to extract year.

---

## How to use (quick)
1. Open `construction_market_data_500.xlsx` in Excel.  
2. Convert `Completion Date` to Date type if necessary.  
3. Add a `Year` column: `=YEAR([@[Completion Date]])` or `=YEAR(B2)` then fill-down.  
4. Insert → PivotTable → build pivot tables named above.  
5. Insert → PivotChart to create visuals.  
6. Use Slicers (PivotTable Analyze → Insert Slicer) for interactive filtering by `Location`, `Builder Name`, or `Status`.

---


