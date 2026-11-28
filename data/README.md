# Data

The dashboard reads one Excel workbook, `CP data Jul 25.xlsx`, which is **not included** in this repository.
The data is already embedded inside the `.pbix` file, so you can open and explore the report without the workbook.

## Source tables in the workbook

| Sheet / Table | Rows | Grain | Used for |
|---|---|---|---|
| `CP` | 15,375 | Month × device model variation | Main fact table: units, channel split, prices, value, specifications |
| `PlatformSales` | 90,188 | Month × make × price band × e-commerce platform | Platform contribution analysis |
| `Dim_Make` | 48 | One row per make | Make → Brand Family mapping |
| `Dim_Price_Band` | 10 | One row per price band | Band sort order and Budget / Mid-range / Premium segment |

Coverage: **January 2023 – July 2025** (31 months). 2025 is a partial year (Jan–Jul), so the report compares like-for-like Jan–Jul periods for year-on-year figures.

## Source and licence

Source: workbook `CP data Jul 25.xlsx`. Add the original data provider and its usage terms here before publishing.
