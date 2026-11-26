# Sales Performance Dashboard — Excel & Power BI

A sales analytics project built from a messy Kaggle dataset, taken through data cleaning, formula-driven analysis, and two dashboard builds — one in Excel, one in Power BI — to compare the two tools.

**Dataset:** [Sample Sales Data](https://www.kaggle.com/datasets/kyanyoga/sample-sales-data) (Kyanyoga, Kaggle) — 2,823 rows of sales orders, 2003–2005

## What's in this repo

```
├── sales_dashboard_advanced_excel.xlsx   # Excel workbook (raw data, cleaned data, analysis, dashboard)
├── screenshots/
│   ├── excel-raw-data.png
│   ├── excel-cleaned-data.png
│   ├── excel-dashboard.png
│   └── powerbi-dashboard.png
└── README.md
```

## The problem

1,074 rows had a blank `TERRITORY` field. Turned out every one of them was a USA or Canada order — `TERRITORY` was only populated for EMEA/APAC/Japan orders. Rather than leaving those blank, I filled the gap with `"NA"` (North America) using a formula that checks the raw field for blankness, so it recalculates automatically if the source data changes.

## Excel workbook

- **Raw_Data** — the CSV, untouched
- **Cleaned_Data** — every column pulled in by formula (not hardcoded), plus derived columns: parsed dates, the `TERRITORY_CLEAN` fix above, month/quarter labels, and a discount-vs-MSRP % field
- **Summary_Analysis** — six tables built with `SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, and `INDEX/MATCH`: sales by product line, territory, and deal size, quarter-over-quarter growth, top 10 customers, and auto-generated insights (best product line, top territory, best quarter)
- **Dashboard** — KPI cards (Total Sales, Orders, Customers, Avg Order Value) and four charts, all pulling live from the formula-driven summary tables

## Power BI dashboard

Connected directly to the cleaned Excel data and rebuilt the same story using DAX measures:

```dax
Total Sales = SUM(Sales[SALES])
Total Orders = DISTINCTCOUNT(Sales[ORDERNUMBER])
Avg Order Value = DIVIDE([Total Sales], [Total Orders])
```

The upgrade over Excel: three live slicers (Territory, Year, Deal Size) so clicking any single value re-filters every KPI and chart on the page instantly.

## Results

Both builds land on the same numbers — good confirmation both were done correctly:
- **Total Sales:** $10,032,628.85
- **Total Orders:** 307
- **Total Customers:** 92
- **Avg Order Value:** $32,679.57

## Screenshots

### Excel — Raw Data
![Excel raw data](screenshots/excel-raw-data.png)

### Excel — Cleaned Data
![Excel cleaned data](screenshots/excel-cleaned-data.png)

### Excel — Dashboard
![Excel dashboard](screenshots/excel-dashboard.png)

### Power BI — Dashboard
![Power BI dashboard](screenshots/powerbi-dashboard.png)

## Key takeaway

Excel formulas make the logic transparent and easy to audit step by step. Power BI's DAX + slicers make the report interactive in a way static formulas can't match. Good to have both in the toolkit.
