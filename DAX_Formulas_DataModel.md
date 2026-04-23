# DAX Formulas & Data Model Reference
## Sales & Revenue Analytics — Power BI Portfolio Project

---

## 1. DATA MODEL OVERVIEW

```
┌─────────────────────────────────────────────────────────┐
│                     STAR SCHEMA                         │
│                                                         │
│   dim_Products ──────┐                                  │
│   dim_Regions  ──────┤                                  │
│   dim_SalesReps ─────┼──── fact_Sales (FACT TABLE)      │
│   dim_Date ──────────┘                                  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Table Relationships
| From Table       | From Column    | To Table        | To Column      | Cardinality |
|------------------|----------------|-----------------|----------------|-------------|
| fact_Sales       | Product_Name   | dim_Products    | Product_Name   | Many-to-One |
| fact_Sales       | Region         | dim_Regions     | Region         | Many-to-One |
| fact_Sales       | Sales_Rep      | dim_SalesReps   | Sales_Rep      | Many-to-One |
| fact_Sales       | Order_Date     | dim_Date        | Date           | Many-to-One |

---

## 2. DATE DIMENSION TABLE (Power Query M)

Create a calendar table using this M code in Power Query:

```m
let
    StartDate = #date(2022, 1, 1),
    EndDate   = #date(2024, 12, 31),
    DateList  = List.Dates(StartDate, Duration.Days(EndDate - StartDate) + 1, #duration(1,0,0,0)),
    #"To Table" = Table.FromList(DateList, Splitter.SplitByNothing(), {"Date"}, null, ExtraValues.Ignore),
    #"Date Type" = Table.TransformColumnTypes(#"To Table", {{"Date", type date}}),
    #"Add Year"    = Table.AddColumn(#"Date Type",  "Year",        each Date.Year([Date]),                    Int64.Type),
    #"Add Quarter" = Table.AddColumn(#"Add Year",   "Quarter",     each "Q" & Text.From(Date.QuarterOfYear([Date])), type text),
    #"Add Month#"  = Table.AddColumn(#"Add Quarter","Month_Number",each Date.Month([Date]),                   Int64.Type),
    #"Add Month"   = Table.AddColumn(#"Add Month#", "Month_Name",  each Date.ToText([Date], "MMMM"),          type text),
    #"Add Month3"  = Table.AddColumn(#"Add Month",  "Month_Short", each Date.ToText([Date], "MMM"),           type text),
    #"Add Week"    = Table.AddColumn(#"Add Month3", "Week_Number", each Date.WeekOfYear([Date]),              Int64.Type),
    #"Add Day"     = Table.AddColumn(#"Add Week",   "Day_Name",    each Date.ToText([Date], "dddd"),          type text),
    #"Add IsWeekend" = Table.AddColumn(#"Add Day",  "Is_Weekend",  each Date.DayOfWeek([Date]) >= 5,         type logical),
    #"Add YearQ"   = Table.AddColumn(#"Add IsWeekend","Year_Quarter", each Text.From([Year]) & " " & [Quarter], type text)
in
    #"Add YearQ"
```

---

## 3. CORE DAX MEASURES

### ── BASE MEASURES ─────────────────────────────────────────────

```dax
-- Total Revenue
Total Revenue = SUM(fact_Sales[Revenue])

-- Total Orders
Total Orders = COUNTROWS(fact_Sales)

-- Total Units Sold
Total Units = SUM(fact_Sales[Units_Sold])

-- Total COGS
Total COGS = SUM(fact_Sales[COGS])

-- Gross Profit
Gross Profit = [Total Revenue] - [Total COGS]

-- Gross Margin %
Gross Margin % = DIVIDE([Gross Profit], [Total Revenue], 0)

-- Average Order Value
Avg Order Value = DIVIDE([Total Revenue], [Total Orders], 0)

-- Average Units per Order
Avg Units per Order = DIVIDE([Total Units], [Total Orders], 0)
```

---

### ── TIME INTELLIGENCE MEASURES ───────────────────────────────

```dax
-- Prior Year Revenue (requires active relationship with dim_Date)
Revenue PY = 
    CALCULATE(
        [Total Revenue],
        SAMEPERIODLASTYEAR(dim_Date[Date])
    )

-- Year-over-Year Revenue Growth %
Revenue YoY % = 
    VAR CurrentRev = [Total Revenue]
    VAR PriorRev   = [Revenue PY]
    RETURN
        DIVIDE(CurrentRev - PriorRev, PriorRev, BLANK())

-- Year-to-Date Revenue
Revenue YTD = 
    CALCULATE(
        [Total Revenue],
        DATESYTD(dim_Date[Date])
    )

-- Prior Year-to-Date Revenue
Revenue PYTD = 
    CALCULATE(
        [Total Revenue],
        DATESYTD(SAMEPERIODLASTYEAR(dim_Date[Date]))
    )

-- Month-to-Date Revenue
Revenue MTD = 
    CALCULATE(
        [Total Revenue],
        DATESMTD(dim_Date[Date])
    )

-- Rolling 3-Month Revenue
Revenue Rolling 3M = 
    CALCULATE(
        [Total Revenue],
        DATESINPERIOD(dim_Date[Date], LASTDATE(dim_Date[Date]), -3, MONTH)
    )

-- Rolling 12-Month Revenue
Revenue Rolling 12M = 
    CALCULATE(
        [Total Revenue],
        DATESINPERIOD(dim_Date[Date], LASTDATE(dim_Date[Date]), -12, MONTH)
    )

-- Month-over-Month Growth %
Revenue MoM % = 
    VAR CurrentMonth = [Total Revenue]
    VAR PriorMonth   = CALCULATE([Total Revenue], DATEADD(dim_Date[Date], -1, MONTH))
    RETURN
        DIVIDE(CurrentMonth - PriorMonth, PriorMonth, BLANK())

-- Revenue Variance vs Prior Year
Revenue Variance PY = [Total Revenue] - [Revenue PY]
```

---

### ── RANKING & RANKING MEASURES ──────────────────────────────

```dax
-- Sales Rep Rank by Revenue
Sales Rep Rank = 
    RANKX(
        ALL(dim_SalesReps[Sales_Rep]),
        [Total Revenue],
        ,
        DESC,
        DENSE
    )

-- Top N Sales Reps Flag (for filtering/visuals)
Is Top 5 Rep = 
    IF([Sales Rep Rank] <= 5, "Top 5", "Others")

-- Product Rank by Revenue
Product Rank = 
    RANKX(
        ALL(dim_Products[Product_Name]),
        [Total Revenue],
        ,
        DESC,
        DENSE
    )

-- Region Rank
Region Rank = 
    RANKX(
        ALL(dim_Regions[Region]),
        [Total Revenue],
        ,
        DESC,
        DENSE
    )
```

---

### ── PERCENTAGE CONTRIBUTION ──────────────────────────────────

```dax
-- Revenue % of Total (ignores all filters)
Revenue % of Total = 
    DIVIDE(
        [Total Revenue],
        CALCULATE([Total Revenue], ALL(fact_Sales)),
        0
    )

-- Revenue % within Category
Revenue % of Category = 
    DIVIDE(
        [Total Revenue],
        CALCULATE([Total Revenue], ALL(dim_Products[Product_Name])),
        0
    )

-- Revenue % within Region
Revenue % of Region = 
    DIVIDE(
        [Total Revenue],
        CALCULATE([Total Revenue], ALL(dim_Regions[Region])),
        0
    )
```

---

### ── DYNAMIC TARGETS & ATTAINMENT ────────────────────────────

```dax
-- Target Revenue (from dim_Regions table)
Target Revenue = 
    CALCULATE(
        SUM(dim_Regions[Annual_Target]),
        ALLEXCEPT(dim_Regions, dim_Regions[Region])
    )

-- Attainment % vs Target
Target Attainment % = 
    DIVIDE([Total Revenue], [Target Revenue], 0)

-- Revenue Gap to Target
Revenue Gap to Target = [Target Revenue] - [Total Revenue]

-- On Track Flag
On Track Flag = 
    IF([Target Attainment %] >= 0.85, "On Track", "At Risk")
```

---

### ── ADVANCED ANALYTICS ───────────────────────────────────────

```dax
-- Customer (Rep) Concentration: % of Revenue from Top Rep
Top Rep Revenue Share = 
    VAR TopRepRev = 
        CALCULATE(
            [Total Revenue],
            TOPN(1, ALL(dim_SalesReps[Sales_Rep]), [Total Revenue], DESC)
        )
    RETURN DIVIDE(TopRepRev, CALCULATE([Total Revenue], ALL(dim_SalesReps)))

-- Revenue per Working Day
Revenue per Working Day = 
    VAR WorkingDays = 
        CALCULATE(
            COUNTROWS(dim_Date),
            dim_Date[Is_Weekend] = FALSE
        )
    RETURN DIVIDE([Total Revenue], WorkingDays, BLANK())

-- Cumulative Revenue (for waterfall / running total charts)
Cumulative Revenue = 
    CALCULATE(
        [Total Revenue],
        FILTER(
            ALL(dim_Date[Date]),
            dim_Date[Date] <= MAX(dim_Date[Date])
        )
    )

-- Z-Score for Anomaly Detection (revenue outliers by month)
Revenue Z-Score = 
    VAR AvgRev = AVERAGEX(ALL(dim_Date[Month_Number]), [Total Revenue])
    VAR StdRev = STDEVX.P(ALL(dim_Date[Month_Number]), [Total Revenue])
    RETURN DIVIDE([Total Revenue] - AvgRev, StdRev, BLANK())
```

---

## 4. CALCULATED COLUMNS (on fact_Sales)

```dax
-- Profit Tier (calculated column in fact_Sales)
Profit Tier = 
    SWITCH(
        TRUE(),
        fact_Sales[Gross_Profit] >= 500, "High",
        fact_Sales[Gross_Profit] >= 200, "Medium",
        "Low"
    )

-- Order Size Category
Order Size = 
    SWITCH(
        TRUE(),
        fact_Sales[Units_Sold] >= 15, "Bulk (15+)",
        fact_Sales[Units_Sold] >= 8,  "Medium (8-14)",
        fact_Sales[Units_Sold] >= 3,  "Small (3-7)",
        "Single (1-2)"
    )

-- Profit Margin Band
Margin Band = 
    SWITCH(
        TRUE(),
        fact_Sales[Profit_Margin] >= 0.55, "Excellent (55%+)",
        fact_Sales[Profit_Margin] >= 0.45, "Good (45-55%)",
        fact_Sales[Profit_Margin] >= 0.35, "Fair (35-45%)",
        "Poor (<35%)"
    )

-- Month-Year Label (for sorting)
Month_Year = 
    FORMAT(fact_Sales[Order_Date], "MMM YYYY")
```

---

## 5. PERFORMANCE TIPS

| Best Practice                   | Why It Matters                              |
|---------------------------------|---------------------------------------------|
| Use DIVIDE() instead of `/`     | Avoids #DIV/0! errors gracefully            |
| Avoid row-context in measures   | Use SUMX / AVERAGEX for row-level math      |
| Mark dim_Date as Date Table     | Enables all time-intelligence functions     |
| Use VAR...RETURN pattern        | Improves readability and performance        |
| Avoid FILTER on large tables    | Use CALCULATETABLE + column conditions      |
| Use ALL() vs ALLEXCEPT()        | ALL removes all filters; ALLEXCEPT preserves specified ones |
| Prefer SELECTEDVALUE over VALUES| Returns blank if multi-select (safer)       |

---

## 6. QUICK REFERENCE: COMMON PATTERNS

```dax
-- Pattern 1: Conditional calculation
Rev High Margin Products = 
    CALCULATE([Total Revenue], dim_Products[Gross_Margin%] >= 0.5)

-- Pattern 2: Dynamic segmentation with What-If parameter
-- (Create a What-If parameter named "Discount Rate" 0-30%)
Discounted Revenue = [Total Revenue] * (1 - 'Discount Rate'[Discount Rate Value])

-- Pattern 3: Last N days
Revenue Last 30 Days = 
    CALCULATE(
        [Total Revenue],
        DATESINPERIOD(dim_Date[Date], TODAY(), -30, DAY)
    )

-- Pattern 4: Compare specific period
Revenue Q4 Only = 
    CALCULATE(
        [Total Revenue],
        dim_Date[Quarter] = "Q4"
    )
```

---

*Generated for PCS Global Tech Microsoft BI Portfolio Project*
*Technologies: Power BI Desktop, DAX, Power Query (M), Star Schema*
