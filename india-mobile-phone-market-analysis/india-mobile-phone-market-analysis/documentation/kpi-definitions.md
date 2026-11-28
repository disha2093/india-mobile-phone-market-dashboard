# KPI & Measure Definitions

All measures live in the `_Measures` table. The main ones are grouped by purpose below.

## Volume and value

| Measure | Logic |
|---|---|
| Total Units | `SUM(CP[Units])` |
| Total Retail Value (INR Mn) | `SUM(CP[Retail Value Mn])` |
| Avg Retail Price | Retail value × 1,000,000 ÷ Total Units |
| Avg Wholesale Price | Unit-weighted average of `CP[Wholesale Price]` |
| Smartphone Unit Share % | Smartphone units ÷ all units (device-type filter removed) |

## Growth and time intelligence

| Measure | Logic |
|---|---|
| MoM Units / Value Growth (and %) | Compared with the previous month (`DATEADD`, -1 month) |
| YoY Units / Value Growth % | Compared with the same period last year (`SAMEPERIODLASTYEAR`) |
| YTD Units / YTD Retail Value | `TOTALYTD` |

## Brand performance

| Measure | Logic |
|---|---|
| Unit Market Share % | Make units ÷ units across all makes |
| Unit Share / Unit Share PY / Share Change (pts) | Share within the selected makes, versus the same period last year, in percentage points |
| Make Rank (Units), Show In Top N, Show In Bottom N | `RANKX` driven by the Top N slicer |
| Top 5 Concentration % | Units of the top 5 makes ÷ total units in selection |
| #1 Make, #1 Make By Value | Top make by units / by retail value |
| Biggest Share Gainer / Loser | Make with the largest positive / negative Share Change |
| Fastest Growth | Make with the highest YoY unit growth, among makes with more than 3 million units in the prior-year period |

## Channel and e-commerce

| Measure | Logic |
|---|---|
| Online / Offline Contribution % | Channel units ÷ (online + offline units) |
| Online Value Share % | Online retail value ÷ (online + offline value) |
| Flipkart / Amazon / Other Platform Contribution % | Platform units ÷ total online units |
| Platform Share of Online % | Platform units ÷ all platform units (from `PlatformSales`) |
| Units (Selected Channel) | `SWITCH` on the Channel Selector |

## Price segments

| Measure | Logic |
|---|---|
| Price Band Unit Share % / Value Share % | Band share of total units / value |
| Premium Unit Share % / Value Share % | Share of the "Premium (>30K)" segment |

## Specifications

| Measure | Logic |
|---|---|
| 5G Share % | 5G units ÷ all units |
| 8GB+ RAM Share % | Units with RAM ≥ 8 GB ÷ units with RAM data |
| 120Hz+ Share % | Units with refresh rate ≥ 120 ÷ units with refresh-rate data |
| 6000mAh+ Share % | Units with battery ≥ 6,000 mAh ÷ units with battery data |
| Avg Battery mAh | Unit-weighted average |
| Android Share %, Foldable Share % | Share of units |
| Share % 2023 / 2025 YTD variants | The same measures filtered to a fixed year, for the 2023 vs 2025 spec comparison |
