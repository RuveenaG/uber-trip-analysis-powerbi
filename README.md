# Uber Trip Analysis — Power BI Dashboard

An end-to-end Power BI portfolio project analyzing **103.7K Uber trips** (June 2024) across 3 interactive dashboards: **Overview Analysis**, **Time Analysis**, and **Details (Drill-through)**.

## Dashboard Preview

### Overview Analysis
![Overview Analysis](assets/overview-dashboard.png)

### Time Analysis
![Time Analysis](assets/time-analysis-dashboard.png)

### Details (Drill-through)
![Details Page](assets/details-drillthrough.png)

## Key KPIs
- **Total Bookings:** 103.7K
- **Total Booking Value:** $1.6M
- **Average Booking Value:** $15.0
- **Total Trip Distance:** 349K miles
- **Average Trip Distance:** 3 miles
- **Average Trip Time:** 16 mins

## Data Model & DAX Highlights
- **Star Schema:** `Trip Details` (Fact) linked to `Location Table` and `Calendar` (Dimensions).
- **Active vs. Inactive Relationships:**
  - `Trip Details[PULocationID]` → `Location Table[LocationID]` (**Active**)
  - `Trip Details[DOLocationID]` → `Location Table[LocationID]` (**Inactive**, activated via `USERELATIONSHIP` in DAX)
- **Key Features:** Dynamic Field Parameter switcher, dynamic chart titles, Top-N & farthest trip DAX measures, drill-through detail grid, and interactive bookmarks.

## How to Use
1. Download `pbix/Uber_Trip_Analysis.pbix`.
2. Open it with **Power BI Desktop**.
3. Use the slicers, dynamic measure toggle, and navigation buttons to explore the report.

## Credits
Project inspired by the [Data Tutorials Power BI End-to-End Uber Project](https://youtu.be/UHY_cOD5Jdg).