# Power BI Sales Dashboard — Step-by-Step Project Guide
## Portfolio Project for Microsoft BI Analyst Role

---

## PROJECT OVERVIEW

**Project**: Sales & Revenue Analytics Dashboard
**Dataset**: SalesAnalytics_Dataset.xlsx (500 rows, 4 sheets)
**Tools**: Power BI Desktop, Power Query, DAX
**Deliverable**: Interactive dashboard with slicers, KPI cards, charts, drill-through

**Skills Demonstrated**: Data Modeling, Power Query, DAX, Data Visualization, Report Design

---

## PHASE 1 — DATA IMPORT & POWER QUERY

### Step 1.1: Connect to Data Source
1. Open **Power BI Desktop**
2. Click **Home → Get Data → Excel Workbook**
3. Browse to `SalesAnalytics_Dataset.xlsx` and click **Open**
4. In the Navigator window, check all 4 tables:
   - ☑ Sales_Data
   - ☑ Products
   - ☑ Regions
   - ☑ Sales_Reps
5. Click **Transform Data** (do NOT click Load yet)

### Step 1.2: Clean Sales_Data in Power Query
In the Power Query Editor:

1. **Rename query**: Double-click `Sales_Data` → rename to `fact_Sales`
2. **Verify data types**:
   - `Order_ID` → Text
   - `Order_Date` → Date
   - `Units_Sold` → Whole Number
   - `Unit_Price`, `Revenue`, `COGS`, `Gross_Profit` → Decimal Number
   - `Profit_Margin` → Percentage
3. **Remove duplicates**: Select `Order_ID` → Right-click → Remove Duplicates
4. **Check for nulls**: Home → Keep Rows → Keep Top Rows (for preview) — inspect for gaps
5. **Rename columns** for clarity (optional): `Sales_Rep` → keep as-is

### Step 1.3: Clean Dimension Tables
Rename the other tables:
- `Products` → `dim_Products`
- `Regions`  → `dim_Regions`
- `Sales_Reps` → `dim_SalesReps`

For `dim_Products`:
- Confirm `Gross_Margin%` is type **Percentage**

For `dim_Regions`:
- Confirm Q1–Q4 Target columns are **Whole Number**

### Step 1.4: Create the Date Dimension Table
1. In Power Query: **Home → New Source → Blank Query**
2. Click **Advanced Editor** and paste the M code from `DAX_Formulas_DataModel.md` (Section 2)
3. Rename this query to `dim_Date`
4. Click **Close & Apply**

---

## PHASE 2 — DATA MODELING

### Step 2.1: Open Model View
Click the **Model icon** (third icon on the left sidebar, looks like 3 connected boxes)

### Step 2.2: Create Relationships
Drag and drop to create relationships (or use **Manage Relationships**):

| From (Many Side)     | To (One Side)            | Direction    |
|----------------------|--------------------------|--------------|
| fact_Sales[Order_Date] | dim_Date[Date]          | Single →     |
| fact_Sales[Product_Name] | dim_Products[Product_Name] | Single → |
| fact_Sales[Region]   | dim_Regions[Region]      | Single →     |
| fact_Sales[Sales_Rep]| dim_SalesReps[Sales_Rep] | Single →     |

> **Best Practice**: All relationships should be Many-to-One (fact → dim), single direction.

### Step 2.3: Mark dim_Date as Date Table
1. Click on `dim_Date` in the Model view
2. Go to **Table Tools → Mark as date table**
3. Select `Date` as the date column
4. Click **OK**

> This is required for time-intelligence DAX functions (YTD, SAMEPERIODLASTYEAR, etc.) to work correctly.

### Step 2.4: Hide Foreign Key Columns
In Model view, right-click these columns and select **Hide in report view**:
- `fact_Sales[Product_Name]` (use dim_Products instead)
- `fact_Sales[Region]`
- `fact_Sales[Sales_Rep]`

---

## PHASE 3 — DAX MEASURES

### Step 3.1: Create a Measures Table
1. Home → **Enter data** → name it `_Measures` → click **Load**
2. This keeps all your measures organized in one place

### Step 3.2: Add Core Measures
Right-click `_Measures` → **New Measure**. Create each measure from `DAX_Formulas_DataModel.md`:

**Priority Order**:
1. `Total Revenue`
2. `Total Orders`
3. `Gross Profit`
4. `Gross Margin %`
5. `Avg Order Value`
6. `Revenue PY`
7. `Revenue YoY %`
8. `Revenue YTD`

### Step 3.3: Format Measures
For each measure, set the format string in the **Measure Tools** ribbon:
- Revenue measures: `$#,##0`
- Percentage measures: `0.0%`
- Count measures: `#,##0`

---

## PHASE 4 — REPORT DESIGN

### Step 4.1: Setup Report Canvas
1. Go to **View → Canvas Settings**
   - Width: 1280, Height: 720 (16:9 — standard dashboard)
2. Go to **View → Themes** → choose "Accessible City Park" as base, then customize

### Step 4.2: Page 1 — Executive Overview

**Layout**:
```
┌──────────────────────────────────────────────────────┐
│ HEADER: Title + Date Slicer + Region Slicer          │
├──────────────┬──────────────┬────────────────────────┤
│ KPI: Revenue │ KPI: Orders  │ KPI: Margin  KPI: AOV  │
├──────────────┴──────────────┼────────────────────────┤
│  Revenue Trend Line Chart   │  Category Donut Chart  │
├─────────────────────────────┼────────────────────────┤
│  Region Grouped Bar Chart   │  Top Reps Bar Chart    │
└──────────────────────────────────────────────────────┘
```

**Adding Visuals**:

**KPI Cards**:
1. Select **Card** visual from the Visualizations pane
2. Drag `Total Revenue` into **Fields**
3. In Format: Title = "Total Revenue", Font Size = 24, Bold
4. Repeat for Orders, Gross Margin %, Avg Order Value

**Adding trend indicator to KPI**:
- Select the card → **Format → Callout value → Trend axis**
- Add `Revenue YoY %` to the **Trend axis** field
- Set color: Positive = Green (#22C55E), Negative = Red (#F43F5E)

**Line Chart (Revenue Trend)**:
1. Select **Line Chart** visual
2. X-axis: `dim_Date[Month_Name]`
3. Y-axis: `Total Revenue`
4. Secondary Y-axis (optional): `Revenue PY`
5. Legend: Year from `dim_Date[Year]`
6. Format: Line color = teal, smooth line = ON, marker = ON

**Donut Chart (Category)**:
1. Select **Donut Chart** visual
2. Legend: `dim_Products[Category]`
3. Values: `Total Revenue`
4. Center label: Gross Margin %

**Clustered Bar Chart (Region)**:
1. Select **Clustered Bar Chart**
2. Y-axis: `dim_Regions[Region]`
3. X-axis: `Total Revenue`
4. Sort: Descending by Total Revenue

**Top Reps Bar (Sales Reps)**:
1. Select **Clustered Bar Chart**
2. Y-axis: `dim_SalesReps[Sales_Rep]`
3. X-axis: `Total Revenue`
4. Filters pane: Add `Sales Rep Rank` → Less than or equal to 10

### Step 4.3: Add Slicers

**Year Slicer**:
1. Select **Slicer** visual
2. Field: `dim_Date[Year]`
3. Format: Style = Dropdown, Title = "Select Year"

**Region Slicer**:
1. Select **Slicer** visual
2. Field: `dim_Regions[Region]`
3. Format: Style = Dropdown, Title = "Select Region"

**Sync slicers**: View → **Sync Slicers** → check both slicers to sync across all pages

### Step 4.4: Page 2 — Sales Trends (Drill-Down Page)
1. Add a new page (click + at bottom)
2. Rename to "Sales Trends"
3. Add: Matrix visual showing Revenue by Month × Year
4. Add: Waterfall chart for Revenue variance
5. Add: Area chart for Revenue YTD vs PYTD

### Step 4.5: Page 3 — Product & Rep Analysis
1. Add new page → "Products & Reps"
2. Add: Table with Products, Revenue, Margin %, Rank
3. Add: Scatter plot: X = Avg Order Value, Y = Total Orders, Size = Gross Profit, Color = Category
4. Add: Treemap: Category → Product → Revenue

---

## PHASE 5 — INTERACTIVITY & POLISH

### Step 5.1: Enable Cross-Filtering
1. Select a visual (e.g. Region bar chart)
2. Format → **Edit interactions**
3. Set other visuals to Filter (funnel icon) or Highlight (highlight icon) when this visual is clicked

### Step 5.2: Add Tooltips
1. Create a new page → rename to "Tooltip Page"
2. Go to **Page Information → Tooltip → ON**
3. Add small KPI cards on this page
4. On the main charts, set **Format → Tooltip → Page** = "Tooltip Page"

### Step 5.3: Add Drill-Through
1. On Page 2 (Sales Trends), go to **Visualizations → Drill through**
2. Add `dim_Regions[Region]` to the drill-through field
3. Now right-clicking a region in Page 1 charts allows drill-through to Page 2

### Step 5.4: Conditional Formatting
On the Products/Reps table visual:
1. Click the column header arrow → **Conditional Formatting → Background color**
2. For Gross Margin %: Red (below 40%) → Yellow (40-50%) → Green (above 50%)
3. For Revenue: Data bar (blue gradient)

### Step 5.5: Bookmarks (Storytelling)
1. View → **Bookmarks pane**
2. Create bookmarks for:
   - "Default View" (all slicers reset)
   - "2024 North Region" (pre-filtered view)
   - "Top Products" (product visual maximized)
3. Add **Bookmark buttons** to your dashboard for one-click navigation

---

## PHASE 6 — PUBLISH & SHARE

### Step 6.1: Optimize Performance
1. **View → Performance Analyzer** → Record → Refresh visuals
2. Look for visuals with > 500ms load time
3. Simplify those visuals or add more specific filters

### Step 6.2: Publish to Power BI Service
1. **Home → Publish**
2. Select your workspace (e.g., "My Workspace" or a shared workspace)
3. Click **Publish** — wait for upload

### Step 6.3: Share & Embed
In Power BI Service (app.powerbi.com):
1. Open your report
2. **File → Embed report → Website or portal** (to get an embed link)
3. Or **Share** → enter email addresses of stakeholders

---

## INTERVIEW TALKING POINTS

When presenting this project, be ready to answer:

**On Data Modeling:**
> "I used a star schema with one fact table (fact_Sales) and four dimension tables. All relationships are many-to-one pointing from fact to dimensions, following Kimball methodology."

**On DAX:**
> "I used CALCULATE with time-intelligence functions like SAMEPERIODLASTYEAR for YoY comparisons, and DIVIDE instead of division operators to handle zero-denominator cases gracefully."

**On Power Query:**
> "I created the date dimension dynamically using M code so it auto-extends each year. I also renamed all tables with dim_ and fact_ prefixes to clearly separate dimensions from facts."

**On Design:**
> "The dashboard follows the F-pattern reading flow — KPIs at the top, trend charts below, and detail tables at the bottom. I used consistent color coding: teal for revenue, blue for orders, amber for averages."

---

## TECHNOLOGIES CHECKLIST (for PCS Global Tech Interview)

- ☑ **Power BI Desktop** — Report authoring
- ☑ **Power Query (M)** — Data transformation, calendar table
- ☑ **DAX** — Calculated measures & columns
- ☑ **Data Modeling** — Star schema, relationships, cardinality
- ☑ **Data Warehousing Concepts** — Fact/dim tables, Kimball methodology
- ☑ **SQL knowledge** — Translatable to Power Query steps
- ☑ **Data Visualization** — KPIs, line, bar, donut, scatter, treemap
- ☑ **SharePoint** — Publish dataset to SharePoint (Home → Export → Publish to web)

---

*Project Duration: ~8-10 hours for full build*
*Difficulty: Intermediate (suitable for internship showcase)*
*Author: Hardik V. — Microsoft BI Analyst Portfolio*
