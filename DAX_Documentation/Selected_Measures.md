
# Selected DAX Measures – Business Insight 360

This document highlights selected DAX measures used in the Business Insight 360 Power BI dashboard.

## 1. Net Sales

**DAX Formula**

```Dax
NS $ = 
SUM(fact_actuals_estimates[net_sales_amount])
```

**Purpose:** Calculates total Net Sales by summing the net sales amount.

**DAX Function:** SUM()

**Business Use:** Used to monitor overall sales performance and revenue.

## 2. Net Sales Last Year

**DAX Formula**

```Dax
NS $ LY = 
CALCULATE(
    [NS $],
    SAMEPERIODLASTYEAR(dim_date[date])
)
```

**Purpose:** Calculates Net Sales for the equivalent period in the previous year.

**DAX Functions:** CALCULATE(), SAMEPERIODLASTYEAR()

**Business Use:** Supports year-over-year sales comparisons and performance analysis.

---

