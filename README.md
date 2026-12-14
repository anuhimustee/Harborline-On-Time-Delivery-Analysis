# Harborline On-Time Delivery Analysis

> Disclaimer: Cedar & Finch Distribution does not exist. Every product, warehouse and supplier named in this piece is a made-up name attached to simulated data.
> The data was built to simulate a real-life inventory problem. Every figure in this article is real in the sense that I calculated it correctly from that data.
> Nothing else about it is real. Think of it as a fire drill for supply chain analytics: the alarms work, the fire doesn’t exist.


![HarbolineGIF](./visuals/HarborlineGIF.gif)


> *A Power BI review of 121,342 order lines showing that a "flat" 70.5% on-time average was hiding a collapse every November and December, two failing carrier lanes,
> and a 90% target the operation cannot reach as written.*

**Project type:** End-to-End Analysis (Data Pipeline/ETL, Data Cleaning/Wrangling, Data modelling, Dashboard/Data Visualization, Root-Cause Analysis)

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Project Scope & Tools](#3-project-scope--tools)
4. [Data Workflow](#4-data-workflow)
5. [Data Model & Schema](#5-data-model--schema)
7. [ERD - Entity Relationship Diagram](#7-erd--entity-relationship-diagram)
8. [Analysis & Metrics](#8-analysis--metrics)
9. [Key Insights](#9-key-insights)
10. [Recommendations](#10-recommendations)
11. [Assumptions & Limitations](#11-assumptions--limitations)
12. [Future Enhancements](#12-future-enhancements)
13. [Deliverables](#13-deliverables)
14. [Author](#14-author)

---



## 1. Project Overview

**Context:** Harborline Distribution Co. is a US regional distributor of household and consumer goods. It ships from four distribution centers (Columbus, Reno, Atlanta, Dallas) to 210 grocery, pharmacy, hardware and convenience stores in 32 states, using six contracted carriers and three ship modes. The Operations Director had three on-time delivery reports giving three different numbers, because each analyst had counted something different and no definition had ever been agreed.

**Problem Statement:** The CEO saw a monthly on-time average that had not moved in three years and concluded there was no problem. Store managers kept reporting that deliveries were getting worse. The Operations Director needed to know which side was right, with evidence he could put in front of the board.

**Approach:** I cleaned three years of order-line exports from two ERP systems in Power Query, built a star-schema model with 137 DAX measures, wrote down and defended a single definition of "on time", then tested the average over time and across every carrier, distribution center, ship mode, customer type, category and lane.

**Outcome:** Both sides were right. The network is 70.5% on time and flat by year, but every November and December it falls to 64.1% and 58.4%, in all three years and in every distribution center. The drop is not a warehouse bottleneck: dispatch time is flat, while transit runs slightly longer and promise dates do not adjust. Fixing the peak season and the two failing lanes lifts the network only to 72.5%, which is 17.5 points short of the 90% target. So the most important recommendation was to decide what the target actually means.

> *Harborline Distribution Co. is a fictional company created for training. All data is synthetic.*

---

## 2. Objectives

- **Primary Objective:** Determine whether the flat on-time average is representative, or whether it hides a localised or seasonal delivery failure.
- **Secondary Objective 1 (Measure):** Define "on time" in writing, and quantify how much the on-time rate moves under each defensible alternative definition.
- **Secondary Objective 2 (Locate):** Identify where and when lateness is concentrated (carrier, distribution center, ship mode, customer, product, lane and month), how large it is, and whether it is getting worse.
- **Secondary Objective 3 (Recommend):** Size each fix in percentage points and late lines, recommend what Operations should do first, and state what the data cannot show.

> 💡 *Every analysis decision in this project traces back to one of these objectives.*

---

## 3. Project Scope & Tools

### Scope

| Dimension | Details |
|-----------|---------|
| **In Scope** | On-time delivery performance for all order lines ordered 2023–2025: all 6 carriers, 4 distribution centers and 3 ship modes. The definition of "on time" and its effect on the result. Sizing each finding in lines, percentage points and revenue. |
| **Out of Scope** | General sales and profitability reporting (a separate engagement). Forecasting future performance (three years is too short a history). Carrier contract or penalty decisions, which need evidence beyond this data. Root-cause work on the ground: the data shows where and when lateness happens, not why. |
| **Time Period** | Orders placed 1 Jan 2023 – 31 Dec 2025 (data cutoff 31 Dec 2025) |
| **Granularity** | One row per order line (Order ID + Line No); 121,342 lines across 38,383 orders |

### Tools & Technologies

| Category | Tool(s) Used |
|----------|--------------|
| Data Storage | CSV exports (three yearly order files + two reference files) |
| Data Processing | Power Query (M): custom functions, header mapping, reject rules |
| Analysis | DAX (137 measures), calculated columns, field parameters, disconnected scenario tables |
| Visualization | Power BI Desktop (HTML Content visual for HTML/SVG measures); Figma for the home page |
| Version Control | Git / GitHub |
| Documentation | Markdown; PDF decision memo |
| Other | Power BI template (.pbit) with a folder-path parameter, so the model can be rebuilt on another machine |

---

## 4. Repository Structure

```
harborline-on-time-delivery-analysis/
│
├── data/
│   ├── raw/                          # Original yearly order exports - never edited
│   │   ├── Harborline_Orders_2023.csv
│   │   ├── Harborline_Orders_2024.csv
│   │   └── Harborline_Orders_2025.csv
│   └── external/                     # Reference and lookup tables
│       ├── Ref_Code_Maps.csv
│       └── Ref_Vendor_Master.csv
│
├── powerbi/
│   ├── Harborline Operations Analysis.pbix       # Finished report
│   └── Harborline Operations Template.pbit       # Rebuilds the model from /data
│
├── model/
│   ├── measures.dax                  # All 137 DAX measures, by display folder
│   └── power-query/                  # M scripts for every query and function
│
├── reports/
│   ├── Decision_Memo.pdf             # One-page memo for the Operations Director
│   └── Walkthrough.md                # Link to the three-minute walkthrough
│
├── visuals/
│   ├── 01_home.png
│   ├── 02_executive_overview.png
│   ├── 03_performance.png
│   └── erd.png
│
├── docs/
│   ├── Project_Brief.pdf             # Analysis request OPS-BI-2026-014
│   ├── Harborline_Data_Dictionary.md
│   └── Definition_of_On_Time.md      # The signed-off metric definition
│
└── README.md                         # You are here
```

> Cleaning happens inside the Power BI model (Power Query), so there is no separate `data/processed/` folder. The template rebuilds the clean tables from `data/raw/` and `data/external/`.

---

## 5. Data Workflow

```
3 yearly CSV exports (2 ERP layouts) + 2 reference files
      ↓
Power Query: folder ingestion, header mapping, source-year tagging
      ↓
Cleaning & validation: text, numbers, dates, places, products, codes, de-duplication, reject rules
      ↓
Star-schema model + DAX: judged-line logic, rates, lateness depth, stage timing, lanes, scenarios
      ↓
Two-page Power BI dashboard + one-page decision memo + walkthrough
```

1. **Source:** Three yearly order-line exports (2023, 2024, 2025) from two ERP systems with different column layouts, plus two reference files: carrier and supplier code maps, and a vendor master.
2. **Ingestion:** A folder query reads every order file through one custom function. The function finds the real header row, renames both ERP layouts to a standard set of headers (for example `OrderNumber` → `Order_ID`, `Vendor` → `Supplier_Name`) and tags each row with its source year. A `p_FolderPath` parameter points the model at the data folder.
3. **Cleaning:**
   - Text trimmed, de-spaced and title-cased; placeholder and sentinel values turned into true blanks
   - Units stripped from quantities and weights (`"12 lb"` → `12`)
   - Mixed date formats parsed by a custom function, including day-month swaps
   - State codes and names normalised; missing states filled from unambiguous city matches
   - Product and package type split from one combined field; missing weights filled from the same SKU
   - Carrier and supplier codes mapped to names through the reference tables
   - Duplicates removed on Order ID + Line No
   - **Reject rules:** rows that break a business rule are rejected, not repaired, and kept in a separate query with a reason code. The five rules are negative shipped quantity, shipped > ordered, delivered before shipped, shipped before ordered, and delivery date after 2026.
4. **Transformation:**
   - Calculated columns: `Days_Late` (delivered − promised; blank when either date is missing), `Days Late Bucket` (Early / On time / 1 / 2 / 3+ days late) and `Lane` (DC → destination state · carrier)
   - A calendar table with month letters for compact trend visuals
   - Field-parameter tables to switch the "where" dimension and the seasonality metric
   - Disconnected tables for the definition ladder and the recovery scenarios
5. **Analysis:**
   - Definition sensitivity across five definitions
   - Month-by-year trend testing
   - Group comparison across six dimensions
   - Splitting each delivery into dispatch time (order → ship) and transit time (ship → delivery)
   - Lane screening with a volume floor
   - Scenario replay to size each fix
6. **Output:**
   - A Power BI report with a Figma-designed home page and two analysis pages (Executive Overview, Performance)
   - A one-page decision memo
   - A Power BI template that rebuilds the full model from the raw files

---

## 6. Data Model & Schema

### Fact Table: `Facts_OrderLines`

| Field Name | Data Type | Description | Example Value |
|------------|-----------|-------------|---------------|
| `Order_ID` | string | Order identifier (an order can have several lines) | HD-2024-100547 |
| `Line_No` | int | Line number within the order; with `Order_ID`, the unique key | 2 |
| `Order_Date` | date | Date the order was placed; active relationship to `Dim_Date` | 2024-01-18 |
| `Ship_Date` | date | Date the line left the distribution center | 2024-01-22 |
| `Promised_Date` | date | Delivery date promised to the store, set from lane and ship mode | 2024-01-24 |
| `Delivered_Date` | date | Actual delivery date; blank for cancelled and in-transit lines | 2024-01-25 |
| `Customer_Key` | string | Store key (chain + store number) | Heritage Foods-13 |
| `SKU` | string | Product key | PER-1058 |
| `Supplier_ID` | string | Supplier key | S04 |
| `Carrier_ID` | string | Carrier key | PREX |
| `Distribution Center` | string | Shipping distribution center | Dallas |
| `Ship_Mode` | string | Standard, Freight or Expedited | Standard |
| `Order_Status` | string | Line status (delivered, cancelled, in transit, ...) | Delivered |
| `Qty_Ordered` / `Qty_Shipped` | int | Units ordered and shipped | 15 / 15 |
| `Unit_Price` | float | Selling price per unit | 6.88 |
| `Line_Revenue` | float | Revenue for the line (recognised on shipment) | 103.20 |
| `Freight_Cost` | float | Freight cost for the line | 4.50 |
| `Days_Late` | int *(calculated)* | Delivered − promised date; ≤ 0 is on time; blank = not judged | 1 |
| `Days Late Bucket` | string *(calculated)* | Early / On time / 1 day late / 2 days late / 3+ days late / Not judged | 1 day late |
| `Lane` | string *(calculated)* | DC → destination state · carrier | Dallas → Texas · Prairie Express |

> **Row count:** 121,342 order lines (37,671 / 40,600 / 43,071 by source year)
> **Date range:** Orders 1 Jan 2023 – 31 Dec 2025
> **Key join / relationship:** `Facts_OrderLines[Order_Date]` → `Dim_Date[Date]` (active); the fact joins each dimension on its key

### Dimension Tables

| Table | Key | Rows | Main attributes |
|-------|-----|------|-----------------|
| `Dim_Customers` | `Customer_Key` | 210 | Chain, store number, customer type, ship-to city and state |
| `Dim_Products` | `SKU` | 168 | Product name, package type, category, weight (lbs) |
| `Dim_Supplier` | `Supplier_ID` | 11 | Supplier name |
| `Dim_Carrier` | `Carrier_ID` | 7 | Carrier name (6 carriers + Unknown) |
| `Dim_DC` | `Distribution Center` | 4 | Columbus, Reno, Atlanta, Dallas |
| `Dim_ShipMode` | `Ship_Mode` | 3 | Standard, Freight, Expedited (with sort key) |
| `Dim_Status` | `Order_Status` | 4 | Order status |
| `Dim_Date` | `Date` | 1,826 | Year, quarter, month, year-month, month letter, weekday, weekend flag |

### Supporting Tables

| Table | Purpose |
|-------|---------|
| `_Measures` | Home for all 137 measures, in 21 numbered display folders |
| `Definition Ladder` | Drives the five-definition comparison visual |
| `Recovery Step` | Drives the scenario bridge (today → peak fixed → lanes fixed) |
| `Where Dimension` | Field parameter: switch between carrier, DC, ship mode, customer type |
| `Seasonality Metric` | Field parameter: switch the metric on the seasonality visual |

---

## 7. ERD - Entity Relationship Diagram

```mermaid
erDiagram
    Facts_OrderLines {
        string Order_ID
        int Line_No
        date Order_Date FK
        date Ship_Date FK
        date Promised_Date FK
        date Delivered_Date FK
        string Customer_Key FK
        string SKU FK
        string Supplier_ID FK
        string Carrier_ID FK
        string Distribution_Center FK
        string Ship_Mode FK
        string Order_Status FK
        float Line_Revenue
        int Days_Late
        string Lane
    }
    Dim_Date { date Date PK }
    Dim_Customers { string Customer_Key PK }
    Dim_Products { string SKU PK }
    Dim_Supplier { string Supplier_ID PK }
    Dim_Carrier { string Carrier_ID PK }
    Dim_DC { string Distribution_Center PK }
    Dim_ShipMode { string Ship_Mode PK }
    Dim_Status { string Order_Status PK }

    Dim_Date ||--o{ Facts_OrderLines : "Order_Date (active)"
    Dim_Customers ||--o{ Facts_OrderLines : "ships to"
    Dim_Products ||--o{ Facts_OrderLines : "contains"
    Dim_Supplier ||--o{ Facts_OrderLines : "supplied by"
    Dim_Carrier ||--o{ Facts_OrderLines : "carried by"
    Dim_DC ||--o{ Facts_OrderLines : "shipped from"
    Dim_ShipMode ||--o{ Facts_OrderLines : "shipped by"
    Dim_Status ||--o{ Facts_OrderLines : "has status"
```

*A star schema: one order-line fact table, eight dimensions, and one calendar joined on order date. The other four dates are inactive relationships.*

**Table Relationships Summary:**

| Relationship | Join Key | Type |
|-------------|----------|------|
| `Facts_OrderLines` → `Dim_Date` | `Order_Date` → `Date` | Many-to-One (active) |
| `Facts_OrderLines` → `Dim_Date` | `Ship_Date`, `Promised_Date`, `Delivered_Date`, `Received_Date` → `Date` | Many-to-One (inactive) |
| `Facts_OrderLines` → `Dim_Customers` | `Customer_Key` | Many-to-One |
| `Facts_OrderLines` → `Dim_Products` | `SKU` | Many-to-One |
| `Facts_OrderLines` → `Dim_Supplier` | `Supplier_ID` | Many-to-One |
| `Facts_OrderLines` → `Dim_Carrier` | `Carrier_ID` | Many-to-One |
| `Facts_OrderLines` → `Dim_DC` | `Distribution Center` | Many-to-One |
| `Facts_OrderLines` → `Dim_ShipMode` | `Ship_Mode` | Many-to-One |
| `Facts_OrderLines` → `Dim_Status` | `Order_Status` | Many-to-One |

---

## 8. Analysis & Metrics

### Analytical Approach

This was hypothesis testing, run in the order the brief set: **Measure → Test → Locate → Recommend.**

1. **Measure.** Wrote down and agreed the definition of "on time" before building any visual.
2. **Test.** Tested whether the average holds month by month and across six dimensions.
3. **Locate.** Split each delivery into its warehouse and carrier stages to find where the time was lost. Screened every lane against a volume floor.
4. **Recommend.** Sized each fix by replaying the data with that cause brought back to its normal rate.

My first hypothesis, a peak-season warehouse bottleneck, was tested and **rejected** by the data.

### Key Metrics Defined

| Metric | Plain-Language Definition | Why It Matters |
|--------|--------------------------|----------------|
| `Judgeable Lines` | Lines that have both a promised date and a delivered date. Cancelled, in-transit and unpromised lines are excluded. | Sets the denominator. 110,480 of 121,342 lines (91.0%) can be judged. |
| `On-Time %` | Judged lines delivered on or before the promised date, divided by judged lines | The headline measure: 70.5% |
| `On-Time % (1-Day Grace)` | Same, but delivery up to one day after the promise also counts | Shows how much the answer depends on the definition: 91.6% |
| `Lines Check` | Judged + delivered-no-promise + not-yet-delivered + cancelled − total lines | A reconciliation check. It returns 0, so every line is accounted for |
| `Days Late Bucket` | Each judged line placed as early, on time, 1, 2 or 3+ days late | Shows whether lateness is deep or shallow (mostly 1 day) |
| `Avg Dispatch Days` / `Avg Transit Days` | Average days from order to ship, and from ship to delivery, on judged lines | Separates warehouse delay from carrier delay |
| `Late Revenue` | Revenue on judged lines that arrived late | Revenue exposure, not revenue lost |
| Lane flag | A lane with ≥ 300 judged lines running ≥ 8 pp below the network | Keeps thin lanes from being flagged on noise |

**Core DAX**

```DAX
Judgeable Lines = CALCULATE ( [Order Lines], NOT ISBLANK ( Facts_OrderLines[Days_Late] ) )

On-Time Lines =
CALCULATE ( [Order Lines], Facts_OrderLines[Days_Late] <= 0, NOT ISBLANK ( Facts_OrderLines[Days_Late] ) )

On-Time % = DIVIDE ( [On-Time Lines], [Judgeable Lines] )

Lines Check =
[Judgeable Lines] + [Delivered No Promise Lines] + [Not Yet Delivered Lines] + [Cancelled Lines] - [Order Lines]
```

### Methods Used

- **Definition sensitivity:** the on-time rate under five definitions, from all lines to a one-day grace
- **Trend analysis:** on-time % by order month for each year, 2023–2025, against the three-year average and the monthly standard deviation
- **Segmentation:** rates and Nov–Dec rates by carrier, distribution center, ship mode, customer type and product category
- **Stage timing:** dispatch versus transit days by month, using DATEDIFF inside AVERAGEX over judged lines
- **Lane screening:** 793 DC → state · carrier lanes, filtered to the 102 with at least 300 judged lines
- **Scenario replay:** peak months set to the Jan–Oct rate and failing lanes set to the network rate, using disconnected scenario tables
- **Dynamic titles:** every visual title is a DAX measure that states the finding and updates with the slicers
- **HTML/SVG measures:** hero card, smoothed monthly trend lines and a DC × month heatmap

---

## 9. Key Insights

**Insight 1: The definition alone moves the answer by more than 27 points**
The four strict definitions give 64.1%–70.5%, and adding one day of grace gives 91.6%. Only the grace definition clears the 90% target. The three conflicting reports were not wrong. They were measuring different things, so "are we above target?" has no answer until the definition is agreed.

**Insight 2: The average is accurate for the year and misleading for the season**
On-time was 70.7%, 70.8% and 70.0% by year, but ten months a year run near 72% and November and December drop to 64.1% and 58.4%. It happens in every year. December slipped each year (59.5% → 58.6% → 57.3%). Nov–Dec holds 18.1% of judged lines but 23.4% of late lines. The stores were reporting a real, recurring seasonal failure that the annual average dilutes.

**Insight 3: The peak problem is network-wide, not a bad carrier or building**
Every carrier (69.7%–71.1%), distribution center (70.0%–71.3%), ship mode, customer type and category sits within about 1.5 points of the network, and every one drops to roughly 60–66% in Nov–Dec. There is no single owner to blame, which rules out a targeted carrier or DC fix as the main answer.

**Insight 4: It is not the warehouse; the promise does not adjust to slower peak freight**
Dispatch time is flat in peak (1.33 days in Jan–Oct, 1.34 in Nov, 1.29 in Dec). Transit rises from 2.69 to 2.78 and 2.89 days, while the promise window stays at about 3.7 days. Because lateness is shallow, that fifth of a day pushes many lines to one day late: 28.9% of December lines against roughly 18–21% in a normal month. The fix sits in promise-setting and peak transit terms, not warehouse labour.

**Insight 5: Two lanes fail, but they are a small slice of volume**
Atlanta → Florida on Ironhorse Transport runs at 57.3% on 930 lines, with transit 0.46 days slower than the network. Reno → Arizona on Coastal Carriers runs at 59.6% on 386 lines, with normal average transit, which points to a tight promise. Together they are 1.2% of judged volume. Two thinner lanes look worse but fall under the 300-line floor: Dallas → New Mexico on Ironhorse (55.2% on 181) and Reno → Idaho on Coastal (55.6% on 295). They are on watch and not escalated.

**Insight 6: Fixing both causes still leaves a 17.5-point gap to target**
Replaying peak months at the Jan–Oct rate adds 1.9 pp, and fixing the two lanes adds 0.2 pp, which brings the network to 72.5%. The remaining gap is ordinary one-day lateness all year: Jan–Oct alone is 72.4% strictly and 92.3% with one day of grace. Late lines carry $22.6M of $76.5M judged revenue (29.5%), $5.3M of it in Nov–Dec.

---

## 10. Recommendations

| Priority | Recommendation | Based On | Suggested Owner |
|----------|---------------|----------|-----------------|
| High | Decide whether the 90% target means "on the promised date" or "within one day of it", write it down, and re-baseline before judging any fix | Insights 1 & 6: strict 70.5% vs 91.6% with grace; best case after fixes is 72.5% | Operations Director with Finance |
| High | Set peak-season (1 Nov – 31 Dec) promise dates that reflect slower transit, and agree peak transit terms with carriers. Check first how the promised date is calculated | Insights 2 & 4: dispatch is flat, transit is +0.1 to +0.2 days, and the promise window does not stretch. Worth +1.9 pp | Operations with carrier account managers |
| Medium | Put Atlanta → Florida (Ironhorse) on a performance plan; request its transit and routing history | Insight 5: 57.3% on 930 lines, transit +0.46 days | Transport / carrier manager |
| Medium | Review the promised service level for Reno → Arizona (Coastal) before treating it as carrier failure | Insight 5: 59.6% on 386 lines with normal average transit | Transport / carrier manager |
| Low | Monitor Dallas → New Mexico (Ironhorse) and Reno → Idaho (Coastal) monthly; escalate only if they clear the 300-line floor and stay ≥ 8 pp below | Insight 5: thin lanes, noisy rates | BI / Operations analyst |

---

## 11. Assumptions & Limitations

### Assumptions
- The cleaned model is correct. Rows that failed the five business rules were excluded, not repaired.
- A delivery belongs to its **order month** (the model's active date). Using ship or delivered month would shift some lines between months.
- Early deliveries count as on time. A line delivered exactly on the promised date is on time.
- Cancelled lines, lines not yet delivered and lines with no promised date are not judged.
- Revenue is recognised on shipment, as Finance requires.
- The scenario replay assumes a fixed cause performs at its normal-period rate. It does not model knock-on effects such as volume moving to other carriers.

### Limitations
- **Cause:** the data measures days, not reasons. Carrier capacity, weather, hub congestion and the promise-date rule are not recorded.
- **Cost:** there is no cost-of-lateness, peak-labour or carrier-switching data, so each fix is sized in points, not return.
- **Incomplete recent months:** only 79.5% of December 2025 lines could be judged at the data cutoff. Its 57.3% may move in either direction.
- **Unjudged lines:** 9% of lines are not judged. If they are late in practice, the true rate is lower than 70.5%.
- **Revenue exposure ≠ loss:** $22.6M arrived late, but there is no data on what customers penalised.
- **Small groups:** lane rates near the 300-line floor can swing several points on a few bad weeks.
- **Short history:** a pattern repeated three times is strong evidence, not proof that it will repeat a fourth time.

> *The goal here is pre-emptive Q&A. What would a thoughtful skeptic push back on? Document the answer here, before they ask.*

---

## 12. Future Enhancements

- [ ] Bring in the promise-date rule (lane transit assumptions by mode) to test directly whether peak promises are set too tight
- [ ] Add weekly Nov–Dec ship-to-delivery data by carrier to see whether the slowdown starts on a set date or builds gradually
- [ ] Add cost-of-lateness and peak transit pricing so each recommendation can be sized in dollars, not just points
- [ ] Re-run December 2025 once outstanding deliveries land, and add a "maturity" filter that excludes months with low judged coverage
- [ ] Add confidence intervals to lane rates so the 300-line floor is replaced by a statistical test
- [ ] Publish to Power BI Service with scheduled refresh from the data folder, using the existing template parameter

---

## 13. Deliverables

| Deliverable | Description | Location |
|-------------|-------------|----------|
| Power BI report | Figma-designed home page, plus **Executive Overview** (does the average hide a problem? read in 30 seconds) and **Performance** (where, when and how big, with the line count behind every rate) | [`/powerbi/Harborline Operations Analysis.pbix`](powerbi) |
| Power BI template | The full model and report; asks for the data folder path on open and rebuilds everything from the raw files | [`/powerbi/Harborline Operations Template.pbit`](powerbi) |
| DAX measures | All 137 measures in 21 numbered display folders | [`/model/measures.dax`](model) |
| Power Query scripts | Ingestion function, header map, cleaning steps, reject rules | [`/model/power-query/`](model) |
| Decision memo | One page: finding, evidence, size, recommendation, what to check, what the data cannot show | [`/reports/Decision_Memo.pdf`](reports) |
| Dashboard screenshots | Home, Executive Overview, Performance, ERD | [`/visuals/`](visuals) |
| Project brief & definition | The original request and the signed-off on-time definition | [`/docs/`](docs) |
| Article | The full story behind the analysis | [Medium](#) |

![Executive Overview](visuals/02_executive_overview.png)
![Performance](visuals/03_performance.png)

### How to run it
1. Open `powerbi/Harborline Operations Template.pbit` in Power BI Desktop.
2. When prompted for **`p_FolderPath`**, enter the full path to this repo's `data` folder (for example `D:\harborline-on-time-delivery-analysis\data`).
3. Select **Load**. Power Query finds the order files and reference tables and rebuilds the model.

---

## 14. Author

**Mustapha Anuhi**
Data Analyst & Associate Project Manager (CAPM) · Power BI, Excel, SQL, Python

- 🔗 [LinkedIn URL]
- 💼 [Portfolio URL]
- ✍️ [Medium URL]

---

*Last updated: December 2026*
