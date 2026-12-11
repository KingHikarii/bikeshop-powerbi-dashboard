# Bike Shop Sales Overview: Power BI Dashboard

An end-to-end Power BI project built on a MySQL sales database for a bike retailer: data cleaning in Power Query, a star-schema data model, DAX measures, an interactive dashboard, and row-level security. **Every measure was validated against SQL before it was trusted.**

![Dashboard](screenshots/dashboard_2018.png)

---

## Business questions

- How much revenue are we generating, and how is it trending month to month?
- How did this year compare with last year?
- Which regions drive the most revenue?
- How can each regional manager see only their own region's data?

---

## Tools

| Tool | Used for |
|---|---|
| **MySQL / MySQL Workbench** | Source database, data export, validation queries |
| **Power Query** | Cleaning and shaping the data |
| **Power BI Desktop** | Data model, DAX measures, dashboard, row-level security |
| **SQL** | Independent checks of every dashboard number |

---

## Data preparation (Power Query)

- Exported the source tables from MySQL Workbench. The first export silently stopped at **1,000 rows** because of Workbench's default row limit; I caught it when totals didn't match SQL and re-exported all **9,772 orders**.
- Converted text values of `"NULL"` to real null values before changing data types.
- Fixed numeric columns (IDs, amounts) that were imported as text.
- Removed unused columns and set correct data types for dates and currency.

---

## Data model

A **star schema** with fact tables at the center and dimension tables around them, connected by one-to-many, single-direction relationships.

| Type | Tables |
|---|---|
| **Facts** | `orders`, `orderdetails` |
| **Dimensions** | `customers`, `regions`, `products`, `category`, `salesreps`, `status`, `Date` |

- A dedicated **Date table** built with `CALENDAR`, marked as the date table, with month names sorted by month number.
- All measures live in a separate `_Measures` table to keep the model organized.

![Data model](screenshots/model_view.png)

---

## DAX measures

```DAX
Total Revenue   = SUM ( orders[OrderAmount] )

Total Orders    = COUNTROWS ( orders )

Avg Order Value = DIVIDE ( [Total Revenue], [Total Orders] )

Revenue PY      = CALCULATE ( [Total Revenue], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

YoY %           = DIVIDE ( [Total Revenue] - [Revenue PY], [Revenue PY] )
```

`DIVIDE` is used instead of `/` so the measures return blank instead of an error when the denominator is zero.

---

## Validation against SQL

Every card was checked against an independent SQL query on the source database.

| Measure | Year | Power BI | SQL | Match |
|---|---|---|---|---|
| Total Revenue | All | $17,408,778.93 | $17,408,778.93 | ✅ |
| Total Orders | All | 9,772 | 9,772 | ✅ |
| Total Revenue | 2018 | $3,294,469.86 | $3,294,469.86 | ✅ |
| Revenue PY | 2018 | $2,041,079.99 | $2,041,079.99 (2017) | ✅ |
| YoY % | 2018 | 61.41% | 61.41% | ✅ |
| YoY % | 2017 | −52.59% | −52.59% | ✅ |
| Avg Order Value | 2018 | $1,768.37 | $1,768.37 | ✅ |

**A debugging example:** the YoY card first showed **0.03%**. The card had no year context, so it was comparing all years against all years shifted back one, and the only difference was a single stray order from 2019 worth $5,545.42. Making the KPIs respond to a single-select year slicer fixed it, and the correct values were confirmed in SQL.

---

## Dashboard features

- **KPI row:** Total Revenue, YoY %, Avg Order Value, Total Orders, Revenue PY
- **Revenue by Month** line chart
- **Revenue by Region** bar chart, sorted largest first
- **Single-select Year slicer** that drives every visual, including the YoY and prior-year KPIs
- **Row-level security:** a `Northeast` role filters the `regions` dimension so a regional manager only sees Northeast data, tested with *View as role*

![Row-level security](screenshots/rls_northeast.png)

---

## Data-quality findings

Issues I found and documented instead of hiding:

| Finding | Impact | How it was handled |
|---|---|---|
| **178 customers with no region** | Their revenue appears as "(Blank)" in the region chart | Kept visible and labeled on the dashboard so region totals still add up to company revenue |
| **Order lines with a status code missing from the status table** (3,325 lines, about $3.6M) | Those lines can't be grouped by status | Documented as an orphaned key for follow-up with the data owner |
| **Duplicate order line items** (14 OrderID + ProductID pairs) | Risk of double-counting at the line level | Identified with `GROUP BY … HAVING COUNT(*) > 1` |
| **A stray order dated 2019** in otherwise 2014–2018 data | Distorted an unfiltered YoY calculation | Explained the 0.03% YoY result; handled with year selection |
| **1,000-row export limit** in MySQL Workbench | Silently truncated the first export | Re-exported the full table and reconciled totals |

---

## What I learned

- Never trust a number until it's reconciled against the source. Two convincing-but-wrong results (a truncated export and a 0.03% YoY) were caught only because I checked.
- Filter context is the heart of DAX: the same measure means different things depending on what a visual is filtered by.
- Hard-coded visual filters break interactivity. A single slicer driving every KPI is the professional setup.
- Surfacing data-quality issues builds more trust than hiding them.

---

## How to open

1. Download `Bikeshop Power BI.pbix`.
2. Open it in **Power BI Desktop** (free from Microsoft).
3. Use the **Year** slicer to explore, or go to **Modeling → View as → Northeast** to see row-level security.

---

*Built by Degnan Kopa*
