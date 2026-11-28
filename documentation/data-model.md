# Data Model

## Overview

Star-style model with two fact tables (`CP`, `PlatformSales`) sharing two dimensions (`Dim_Make`, `Dim_Price_Band`) and a generated `Date` table.

```mermaid
erDiagram
    Dim_Make ||--o{ CP : "Make"
    Dim_Make ||--o{ PlatformSales : "Make"
    Dim_Price_Band ||--o{ CP : "Price Band"
    Dim_Price_Band ||--o{ PlatformSales : "Price Band"
```

## Relationships

| From (many) | To (one) | Key | Cardinality | Filter direction |
|---|---|---|---|---|
| `CP` | `Dim_Make` | Make | Many-to-one | Single |
| `PlatformSales` | `Dim_Make` | Make | Many-to-one | Single |
| `CP` | `Dim_Price_Band` | Price Band | Many-to-one | Single |
| `PlatformSales` | `Dim_Price_Band` | Price Band | Many-to-one | Single |

## Tables

| Table | Type | Purpose |
|---|---|---|
| `CP` | Fact (imported from Excel) | 39 columns: units (total / online / offline / per platform), prices, retail value, device type, network, OS, chipset, RAM, storage, display, battery, charging |
| `PlatformSales` | Fact (imported from Excel) | Units by e-commerce platform |
| `Dim_Make` | Dimension | Make and Brand Family |
| `Dim_Price_Band` | Dimension | Price band, band sort, Segment (Budget ≤10K, Mid-range 10–30K, Premium >30K) |
| `Date` | Calculated table (DAX) | Calendar from the first January in the data to the last month in `CP`; Year, Month, Quarter, YearMonth |
| `TopN` | Calculated table (DAX) | `GENERATESERIES(5, 20, 5)`; drives the Top N slicer on Brand Performance |
| `Channel Selector` | Calculated table (DAX) | All channels / Online / Offline selector |
| `Measure Selector.` | Calculated table (DAX) | Field-parameter style selector: Total Units, Total Retail Value, Unit Share, Share Change |
| `_Measures` | Measure container | Holds all DAX measures |

`DateTableTemplate_…` and `LocalDateTable_…` are auto-generated Power BI tables.

## Power Query steps

Each table is loaded from the Excel workbook with the same pattern: navigate to the sheet/table, promote headers (`PlatformSales` only), and set column data types. No other row- or column-level cleaning happens in Power Query, so any cleaning was done in the source workbook before import.

## Calculated column

`CP[Battery Band]` groups battery capacity into `<4,500`, `4,500-4,999`, `5,000-5,499`, `5,500-5,999`, `6,000+` and `Unknown`.

## Data characteristics

- Channel and platform columns (Online / Offline, Flipkart, Amazon, etc.) are blank for the 2,491 feature-phone rows, so channel analysis covers smartphones only.
- Specification columns (RAM, refresh rate, battery, etc.) have gaps; the spec measures exclude blank values from their denominators.
