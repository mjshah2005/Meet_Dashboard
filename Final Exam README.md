# MeetShahFinalExam.xlsx — Project README

**Author:** Meet Shah  
**File:** `MeetShahFinalExam.xlsx`  
**Purpose:** Excel Final Exam — Sales Data Analysis

---

## Overview

This workbook contains a complete sales data analysis project built on a dataset of **1,500 sales transactions**. The exam covers data cleaning, formatting, formula writing, pivot tables, statistical analysis, conditional formatting, and dashboard creation.

---

## Dataset

**Sheet: `Data Set`**

The raw data source used across all questions. Each row represents one sales transaction.

| Column | Description |
|---|---|
| Date / OrderDate / DeliveryDate | Transaction and delivery dates |
| Region | Sales region (East, West, North, South, Central) |
| Product | Product type (Laptop, Phone, Desk, Chair, Monitor, Tablet) |
| Quantity | Number of units sold |
| UnitPrice | Price per unit |
| TotalPrice | Final sale value after discount |
| StoreLocation | Store A, B, C, or D |
| CustomerType | Retail or Wholesale |
| Discount | Discount rate applied (0–15%) |
| Salesperson | Sales rep name (Alice, Bob, Carlos, Diana, Eva, Frank) |
| PaymentMethod | Cash, Credit Card, Debit Card, Gift Card, Online |
| Promotion | Promo code used (FREESHIP, SAVE10, WINTER15, or none) |
| Returned | Whether the order was returned (0 = No, 1 = Yes) |
| OrderID | Unique order identifier (e.g., REG100000) |
| CustomerName | Customer identifier |
| ShippingCost | Cost of shipping |
| RegionManager | Manager responsible for the region |

---

## Sheets & Questions

### Question 1 — Data Cleaning (TRIM & CLEAN)

Demonstrates use of Excel text-cleaning functions on the dataset:

- **`=TRIM(C2)`** — Removes extra spaces from the Product column
- **`=CLEAN(A2)`** — Removes non-printable characters from the Date column
- Notes confirm the dataset was verified to have **no duplicate values**

---

### Question 2 — Number Formatting

Applies different number formats to specific columns, colour-coded for clarity:

| Colour | Column | Format Applied |
|---|---|---|
| Yellow | TotalPrice | Currency |
| Blue | Quantity | Number |
| Grey | Discount | Percentage |
| Red | Date | Full Date |

Also includes the steps to remove duplicates: `Data → Remove Duplicates → Select All or choose by columns`.

---

### Question 3 — Pivot Tables & Descriptive Statistics

**Pivot Table** — Total Sales by Region:

| Region | Sum of TotalPrice |
|---|---|
| Central | ₹8,47,153.68 |
| East | ₹8,83,633.72 |
| North | ₹9,67,957.98 |
| South | ₹8,27,768.19 |
| West | ₹8,53,478.86 |
| **Grand Total** | **₹43,79,992.43** |

**Descriptive Statistics** (on TotalPrice):

| Statistic | Value |
|---|---|
| Mean | 2,919.99 |
| Median | 2,174.72 |
| Standard Deviation | 2,522.79 |
| Minimum | 6.97 |
| Maximum | 11,077.00 |
| Skewness | 0.97 (right-skewed) |

---

### Question 4 — Excel Formulas

Applies four key formula types across all rows:

| Formula Type | Example |
|---|---|
| **VLOOKUP** | `=VLOOKUP(A2, A:F, 6, FALSE)` — looks up StoreLocation |
| **IF Condition** | `=IF(E1>200,"High","Low")` — classifies UnitPrice |
| **Nested IF** | `=IF(E1>200,"High",IF(E1>100,"Medium","Low"))` — 3-tier classification |
| **INDEX-MATCH** | `=INDEX(B:B, MATCH(A2, A:A, 0))` — flexible lookup for Region |

---

### Question 5 — Conditional Formatting

Applies multiple conditional formatting rules to highlight data visually:

| Column | Rule Applied |
|---|---|
| TotalPrice | Less Than (highlights low-value orders) |
| Quantity | Greater Than (highlights high-quantity orders) |
| UnitPrice | Between (highlights mid-range prices) |
| UnitPrice | Top 10 Items |
| UnitPrice | Bottom 10 Items |
| UnitPrice | Icon Set |
| UnitPrice | Text Contains |

---

### Question 5 Charts — Chart Data

Contains pivot data used to generate charts comparing **Sum of TotalPrice by Region**, supporting visual analysis in the Dashboard.

---

### Question 6 — Slicer / Timeline Filter

A pivot table filtered using a **Months timeline slicer**, demonstrating dynamic data filtering. The filtered result shown: East region with a TotalPrice of **105.42**.

---

### Dashboard

A dedicated **Dashboard sheet** has been created to present key insights visually. It contains charts and visuals built from the pivot and summary data across the other sheets.

---

### Summary

A written summary sheet documenting the purpose and content of each sheet in the workbook, serving as a guide to the overall project structure.

---

## Key Excel Skills Demonstrated

- ✅ Data cleaning with `TRIM` and `CLEAN`
- ✅ Removing duplicates
- ✅ Number formatting (Currency, Number, Percentage, Date)
- ✅ Pivot Tables with Grand Totals
- ✅ Descriptive Statistics (via Data Analysis ToolPak)
- ✅ `VLOOKUP`, `IF`, Nested `IF`, `INDEX-MATCH`
- ✅ Conditional Formatting (multiple rule types)
- ✅ Charts and data visualisation
- ✅ Timeline / Slicer filtering
- ✅ Dashboard creation

---


Author: Meet Shah