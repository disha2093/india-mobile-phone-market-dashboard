# 📱 India Mobile Phone Market Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A 6-page Power BI dashboard that analyses the Indian mobile phone market from **January 2023 to July 2025**: brand share, price segments, online vs offline channels, e-commerce platforms and device specifications.

![Dashboard preview](assets/screenshots/01-executive-overview.png)

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Business Requirements](#business-requirements)
- [Tools & Technologies](#tools--technologies)
- [Dataset Description](#dataset-description)
- [Data Cleaning & Transformation](#data-cleaning--transformation)
- [Data Modeling](#data-modeling)
- [Dashboard Overview](#dashboard-overview)
- [Key KPIs](#key-kpis)
- [Business Insights](#business-insights)
- [Recommendations](#recommendations)
- [Dashboard Screenshots](#dashboard-screenshots)
- [Project Workflow](#project-workflow)
- [How to Use the Project](#how-to-use-the-project)
- [Repository Structure](#repository-structure)
- [Skills Demonstrated](#skills-demonstrated)
- [Future Improvements](#future-improvements)
- [Author](#author)

## Project Overview

The report covers **15,375 device-level records** across **48 makes** and **1,146 model families**, with a channel and e-commerce platform breakdown for smartphones. It is built as an interactive report: every page has slicers (device type, network, brand family, make, price band) and cross-filtering visuals.

| | |
|---|---|
| **Period** | Jan 2023 – Jul 2025 (2025 is year-to-date) |
| **Market** | India |
| **Devices** | Smartphones and feature phones |
| **Report pages** | 6 |
| **DAX measures** | 60+ |

## Business Problem

The mobile phone market changes quickly: unit volumes, prices, channels and specifications all move at the same time. A single sales total hides what is really happening, for example whether growth comes from selling more phones or from selling more expensive ones. This dashboard puts volume, value, brand, channel, price and technology views in one place.

## Project Objectives

- Track unit sales, retail value and average price over time.
- Compare brands by market share and see who is gaining or losing share.
- Show how the market splits across price segments and how it is premiumising.
- Compare online and offline sales, and Flipkart vs Amazon vs brand stores.
- Track technology adoption (5G, RAM, refresh rate, battery).

## Business Requirements

| Requirement | Where it is answered |
|---|---|
| Overall market size and trend | Executive Overview |
| Brand ranking, share change, concentration | Brand Performance |
| Online/offline split and platform contribution | Channel & E-commerce |
| Units vs value by price band, premium share | Price Segments |
| Technology adoption by price band and month | Specifications |
| Summary of findings and quadrant view of brands | Deep Dive & Insights |

## Tools & Technologies

| Area | Tool |
|---|---|
| Visualisation and reporting | Power BI Desktop |
| Data loading and shaping | Power Query (M) |
| Calculations | DAX |
| Data source | Excel workbook |

## Dataset Description

Four tables are imported from one Excel workbook (not included in this repository; the data is embedded in the `.pbix`).

| Table | Rows | Description |
|---|---|---|
| `CP` | 15,375 | Monthly units, online/offline and platform units, prices, retail value, and device specifications per model variation |
| `PlatformSales` | 90,188 | Monthly units by make, price band and e-commerce platform |
| `Dim_Make` | 48 | Make to brand family mapping |
| `Dim_Price_Band` | 10 | Price bands grouped into Budget (≤ Rs 10K), Mid-range (Rs 10–30K), Premium (> Rs 30K) |

More detail: [`data/README.md`](data/README.md).

## Data Cleaning & Transformation

- Imported each table from Excel with Power Query: navigated to the table, promoted headers and set data types.
- Built a `Date` table in DAX that follows the data range, enabling month-on-month, year-on-year and YTD calculations.
- Added a `Battery Band` calculated column to group battery capacity.
- Created helper tables for the Top N slicer, channel selector and measure selector.
- Channel data exists only for smartphones, so channel analysis is filtered to smartphones.

## Data Modeling

Star-style model: two fact tables (`CP`, `PlatformSales`) joined to `Dim_Make` and `Dim_Price_Band` with single-direction, many-to-one relationships, plus a `Date` table and a dedicated `_Measures` table.

See [`documentation/data-model.md`](documentation/data-model.md).

## Dashboard Overview

| Page | What it shows |
|---|---|
| **Executive Overview** | Headline cards (units, retail value, average price, online value share, offline contribution, smartphone share), monthly units, year-on-year Jan–Jul comparison, top 10 makes, smartphone vs feature phone, online vs offline |
| **Brand Performance** | #1 make, top 5 concentration, fastest grower, biggest share gainer and loser, monthly share trend, share gain/loss by make, average price by make, make scorecard table |
| **Channel & E-commerce** | Online and offline units, Flipkart / Amazon / other platform contribution, monthly units by channel, make × channel matrix, written channel observations |
| **Price Segments** | Units vs value share by price band, segment mix by year, price vs volume scatter, make × price band share table |
| **Specifications** | 5G, 8GB+ RAM, 120Hz+, 6000mAh+, Android and foldable shares; 5G share by month; 5G by price band; RAM vs price; chipset share |
| **Deep Dive & Insights** | Volume vs value quadrant for brands, fast growing and declining makes, month-by-month growth table, 12 written insights |

## Key KPIs

| KPI | Definition |
|---|---|
| Total Units / Retail Value (INR Mn) | Sum of units / retail value |
| Avg Retail Price | Retail value ÷ units |
| Unit Market Share % and Share Change (pts) | Make share, and change vs the same period last year |
| Top 5 Concentration % | Share of units held by the top 5 makes |
| MoM / YoY Growth % | Units and value growth vs prior month / prior year |
| Online vs Offline Contribution % | Channel share of smartphone units |
| Flipkart / Amazon Contribution % | Platform share of online units |
| Premium Unit / Value Share % | Share of phones above Rs 30K |
| 5G, 8GB+ RAM, 120Hz+, 6000mAh+ Share % | Technology adoption |

Full list with logic: [`documentation/kpi-definitions.md`](documentation/kpi-definitions.md).

## Business Insights

Period: Jan 2023 – Jul 2025 (2025 = Jan–Jul).

- **Value-led growth:** Jan–Jul 2025 units fell 7.0% year on year, but retail value rose 11.8% and average price rose 20.3% to about Rs 20,303.
- **Premiumisation:** phones above Rs 30K are 15.8% of units but 53.1% of value in 2025 YTD.
- **Vivo leads on volume** with 14.6% unit share, and is offline-led (21.8% online).
- **5G is now the default:** 87.2% of smartphone units in 2025 YTD, up from 52.3% in 2023. Below Rs 10K the gap remains (6% of Rs 6–8K units are 5G).
- **Offline is regaining ground:** online share of smartphone units fell from 44.9% (2023) to 39.0% (2025 YTD); Flipkart has 54.4% of online units and Amazon 40.5%.
- **Specs are trading up:** 8GB+ RAM 34.2% to 52.2%; 120Hz+ 31.2% to 73.8%; 6000mAh+ 7.3% to 23.9% (2023 to 2025 YTD).
- **Feature phones are fading:** 30.2% of units in 2023 to 24.3% in 2025 YTD.

All 12 insights: [`documentation/project-insights.md`](documentation/project-insights.md).

## Recommendations

Suggestions that follow from the findings above (analyst's view, not part of the source data):

1. **Brands in the Rs 6–10K range** have an opening in 5G, since adoption there lags the rest of the market.
2. **Online-led brands** should note that the online share is falling; offline reach matters more than the 2023 trend suggested.
3. **Plan for September:** it is the peak month for units and value, and online share rises above 50%, while November value drops sharply.
4. **Watch premium:** a small share of units now generates over half of the value, so premium mix drives revenue more than volume.

## Dashboard Screenshots

| | |
|---|---|
| ![Executive Overview](assets/screenshots/01-executive-overview.png) | ![Brand Performance](assets/screenshots/02-brand-performance.png) |
| **Executive Overview** | **Brand Performance** |
| ![Channel & E-commerce](assets/screenshots/03-channel-ecommerce.png) | ![Price Segments](assets/screenshots/04-price-segments.png) |
| **Channel & E-commerce** | **Price Segments** |
| ![Specifications](assets/screenshots/05-specifications.png) | ![Deep Dive & Insights](assets/screenshots/06-deep-dive-insights.png) |
| **Specifications** | **Deep Dive & Insights** |

## Project Workflow

```mermaid
flowchart LR
    A[Excel workbook] --> B[Power Query: load and set types]
    B --> C[Data model: facts + dimensions + Date table]
    C --> D[DAX measures: 60+]
    D --> E[6-page interactive report]
    E --> F[Insights]
```

## How to Use the Project

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download or clone this repository.
3. Open `powerbi/India_Mobile_Phone_Market_Dashboard.pbix`.
4. Use the page tabs and slicers to explore. The data is stored inside the file, so no extra setup is needed.
5. To refresh from the original workbook, update the file path in **Transform data → Source** for each table.

## Repository Structure

```
india-mobile-phone-market-analysis/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── assets/
│   └── screenshots/          # one image per dashboard page
├── data/
│   └── README.md             # data description (workbook not included)
├── documentation/
│   ├── data-model.md
│   ├── kpi-definitions.md
│   └── project-insights.md
└── powerbi/
    └── India_Mobile_Phone_Market_Dashboard.pbix
```

## Skills Demonstrated

- **Business understanding:** framing market questions around volume, value, brand, channel and technology.
- **Data modeling:** star schema, relationships, dimension tables and helper tables.
- **DAX:** time intelligence (MoM, YoY, YTD), ranking, share-of-total, dynamic measure and channel selectors.
- **Dashboard design:** multi-page navigation, slicers, cross-filtering, KPI cards, scatter and trend charts.
- **KPI monitoring:** market share, share change, concentration and growth.
- **Analytical thinking and communication:** written insights on the report pages backed by the data.

## Future Improvements

Not yet done; ideas for a next version:

- Add a one-page data dictionary for every column.
- Add forecasting for the remaining months of 2025.
- Add data refresh from a parameterised file path or a database.
- Tidy the model: remove duplicate measures and replace hard-coded years in some measures with dynamic ones.

## Author

**Disha Dhingra** – Data Analyst

- LinkedIn: [linkedin.com/in/disha-dhingra2003](https://linkedin.com/in/disha-dhingra2003)
- GitHub: [github.com/disha2093](https://github.com/disha2093)
- Portfolio: [disha2093.github.io](https://disha2093.github.io)
- Email: disha.dhingra2308@gmail.com
