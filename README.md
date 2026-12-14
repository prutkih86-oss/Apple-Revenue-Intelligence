# Apple Revenue Intelligence

**Financial Performance & Business Insights | Power BI Portfolio Project**

An interactive business intelligence solution designed to analyze Apple's financial performance, identify revenue growth drivers, evaluate regional dynamics, and translate financial results into strategic business insights.

The project combines financial analytics, relational data modeling, dynamic DAX calculations, custom Deneb visualizations, and executive-level storytelling within an Apple-inspired dashboard.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-414141?style=flat-square)
![Deneb](https://img.shields.io/badge/Deneb-007AFF?style=flat-square)
![Vega](https://img.shields.io/badge/Vega-4C78A8?style=flat-square)
![Vega-Lite](https://img.shields.io/badge/Vega--Lite-4C78A8?style=flat-square)
![CSV](https://img.shields.io/badge/CSV-217346?style=flat-square)

## Dashboard Preview

![Apple Business Intelligence — FY2026 dashboard](assets/dashboard-fy2026.jpg)

*Interactive executive dashboard featuring revenue KPIs, quarterly trends, product growth drivers, regional performance, revenue mix, and a dedicated iPhone-inspired Business Insights interface.*

### Historical Dashboard Views

Explore Apple's financial performance across different fiscal years. Each view demonstrates dynamic KPIs, revenue trends, regional performance, product composition, and year-specific business insights.

| FY2023 | FY2024 | FY2025 |
|:---:|:---:|:---:|
| [![FY2023](assets/dashboard-fy2023.jpg)](assets/dashboard-fy2023.jpg) | [![FY2024](assets/dashboard-fy2024.jpg)](assets/dashboard-fy2024.jpg) | [![FY2025](assets/dashboard-fy2025.jpg)](assets/dashboard-fy2025.jpg) |

*Click any dashboard preview to explore the full-size image.*

## Key Business Insights — FY2023–FY2026

The dashboard explores four fiscal years and 16 quarters of financial performance, identifying changes in revenue dynamics, growth drivers, regional performance, and strategic business challenges.

### Financial Performance Overview

| Fiscal Year | Total Revenue | YoY Growth | Business Context |
|---|---:|---:|---|
| FY2023 | $383.29B | -2.8% | Revenue contraction |
| FY2024 | $391.04B | +2.0% | Gradual recovery |
| FY2025 | $416.16B | +6.4% | Accelerating growth |
| FY2026 | $478.83B | +15.1% | Strong revenue expansion |

### FY2023 — Revenue Contraction

- Total revenue declined by 2.8%.
- Japan recorded the largest percentage revenue decline (-6.6%).
- The Americas accounted for the largest absolute regional decline (-$7.10B).

### FY2024 — Gradual Recovery

- Total revenue returned to growth (+2.0%).
- Europe recorded the strongest regional percentage growth (+7.5%).
- Greater China continued to decline (-7.7%).

### FY2025 — Accelerating Growth

- Annual revenue growth accelerated to 6.4%.
- Japan delivered the highest regional percentage growth (+14.6%).
- Greater China remained under pressure (-3.8%).

### FY2026 — Strong Revenue Expansion

<table>
<tr>
<td align="center"><h2>$478.83B</h2>Total Revenue</td>
<td align="center"><h2>+15.1%</h2>Annual Revenue Growth</td>
<td align="center"><h2>71%</h2>iPhone Contribution to Growth</td>
<td align="center"><h2>+28.0%</h2>Greater China Revenue Growth</td>
</tr>
</table>

**Growth Concentration**

Apple's annual revenue increased by approximately $62.67 billion. iPhone contributed $44.51 billion, accounting for approximately 71% of net revenue growth.

**Revenue Diversification**

Revenue beyond iPhone reached $224.74 billion, growing 8.8% year over year. The broader product and services ecosystem accounted for 46.9% of total revenue.

**Regional Growth**

The Americas generated the largest absolute regional revenue increase ($19.73 billion), while Greater China recorded the highest percentage growth (+28.0%).

### Dynamic Business Insights

The dashboard extends beyond traditional financial reporting through 12 contextual business insights distributed across four fiscal years.

Three dedicated insight cards dynamically respond to the selected fiscal year, connecting quantitative financial performance with broader strategic business context.

This approach enables users to explore Apple's evolving business performance rather than focusing exclusively on the latest reporting period.

*Financial figures are based on the project's analytical datasets. Revenue growth contribution is calculated relative to net total revenue growth, not total revenue share.*



## Business Objectives

The project addresses five key business questions:

- How has Apple's revenue evolved over time?
- Which product categories contribute most to revenue growth?
- How dependent is Apple on iPhone revenue?
- Which geographic markets drive financial performance?
- What business opportunities and risks emerge from financial results?

## Project Scope

| Dimension | Coverage |
|---|---|
| Historical financial data | FY2022–FY2026 |
| Interactive reporting period | FY2023–FY2026 |
| Revenue analysis | Annual and quarterly |
| Product categories | iPhone, Mac, iPad, Services, Accessories (dashboard label) |
| Geographic segments | Americas, Europe, Greater China, Japan, Rest of Asia Pacific |
| Semantic model | 10 tables |
| Final dashboard | 8 Deneb visuals |
| Business insights | Fiscal-year-specific |
| Reporting platform | Power BI Desktop |

FY2022 provides the historical baseline for year-over-year comparisons beginning in FY2023. The dashboard's Accessories label represents the broader Wearables, Home and Accessories category.

## Data Sources

The financial datasets are based on Apple's official financial disclosures:

- Annual Reports (Form 10-K)
- Quarterly Reports (Form 10-Q)
- Official quarterly and annual financial results

Primary source: [Apple Investor Relations](https://investor.apple.com/).

Revenue is organized into two analytical perspectives: product categories and geographic segments. Additional business context is presented separately from the core revenue calculations.

## Data Preparation

The financial data was structured into analytical datasets suitable for Power BI modeling and reporting.

- Standardized fiscal years, fiscal quarters, product categories and geographic segments.
- Maintained consistent revenue units in USD millions.
- Derived fourth-quarter values from annual revenue less Q1–Q3 where necessary.
- Included historical periods required for prior-year calculations.
- Created fiscal period keys to align both revenue fact tables.
- Presented financial amounts in USD billions for executive reporting.

## Data Model & Architecture

The Power BI semantic model consists of 10 tables. Its relational core follows a fact constellation architecture: two fact tables share a common fiscal period dimension.

```mermaid
%%{init: {"flowchart": {"padding": 25}}}%%
flowchart TD
    FP["Fiscal_Period<br/>Shared dimension"]
    PR["Product_Revenue<br/>Product fact table"]
    RR["Regional_Revenue<br/>Regional fact table"]
    FP -->|"1 to many"| PR
    FP -->|"1 to many"| RR
```

### Core Model

| Table | Role | Granularity |
|---|---|---|
| `Fiscal_Period` | Shared fiscal period dimension | Fiscal year and quarter |
| `Product_Revenue` | Product revenue fact table | Fiscal quarter and product category |
| `Regional_Revenue` | Regional revenue fact table | Fiscal quarter and region |

The model uses one-to-many relationships and single-direction filtering from `Fiscal_Period` to both fact tables. Product and regional revenue are alternative breakdowns of the same business revenue and are analyzed independently rather than summed together.

### Supporting Tables

| Table | Purpose |
|---|---|
| `Quarter_Axis` | Quarterly chart axis |
| `Quarter_Slicer` | Quarter selection |
| `Revenue_Trend_Axis` | Dynamic revenue trend axis |
| `Waterfall_Axis` | Growth decomposition axis |
| `Regional_Trend_Data` | Supporting regional trend data |
| `Sparkline_Years` | Historical KPI trends |
| `Business_Insights` | Fiscal-year-specific business narratives |

These seven tables are disconnected in the final model view, supporting flexible visualization logic, period selection, historical comparisons, and business storytelling without additional physical relationships to the core fact tables.

![Power BI Data Model](assets/data-model.jpg)

*Power BI semantic model: two fact tables, one shared fiscal period dimension, and seven disconnected supporting tables.*

## Interactive Filtering & DAX

The dashboard combines fiscal-year filtering with a dedicated quarter selector and context-dependent calculations.

### Fiscal Year Selection

Switching between FY2023, FY2024, FY2025 and FY2026 updates the annual financial analysis, including executive KPIs, product growth drivers, regional performance, revenue mix and fiscal-year-specific business insights.

### Revenue Trend: Two Analytical Modes

| Mode | Behavior |
|---|---|
| Year | Displays Q1–Q4 for the selected fiscal year with quarterly YoY indicators |
| Quarter | Compares the selected quarter across FY2023–FY2026, including an average-value reference line |

The quarter selector enables like-for-like seasonal comparisons and changes the analytical perspective of the Revenue Trend visual. Business Insights retain their fiscal-year context.

![Revenue Trend — Q4 comparison across FY2023–FY2026](assets/revenue-trend-quarter.jpg)

*Quarter selection mode: historical Q4 revenue comparison across four fiscal years, including an average revenue reference line.*

### Dynamic DAX Calculations

| Measure group | Analytical purpose |
|---|---|
| Total and prior-year revenue | Financial performance and comparison baseline |
| Absolute and percentage revenue growth | YoY performance |
| Revenue beyond iPhone | Diversification analysis |
| Product revenue share | Revenue composition |
| Product contribution to net growth | Growth decomposition |
| Regional revenue growth | Market performance |
| Historical KPI trends | Financial momentum |

The calculation logic combines fiscal-period context, dynamic comparisons and supporting tables to produce context-aware results rather than static annual summaries.

## Dashboard Features

### Executive KPIs

Total Revenue and Revenue Beyond iPhone, accompanied by YoY indicators and historical revenue sparklines.

### Revenue Trend

Interactive quarterly revenue analysis, quarterly YoY growth indicators and historical comparisons for selected quarters.

### Revenue Growth Drivers

Product-level decomposition of net annual revenue growth, distinguishing positive and negative contributions to financial performance.

### Regional Performance

A custom geographic visualization combined with regional revenue growth comparisons in both absolute and percentage terms.

### Revenue Mix

Product revenue composition, category-level YoY performance and identification of the largest revenue contributor.

### Business Insights & Storytelling

A dedicated iPhone-inspired interface presents three contextual business insights for each selected fiscal year, creating a consistent narrative framework across FY2023–FY2026.

The insights combine quantitative results with broader business context, including market dynamics, revenue diversification, growth concentration, profitability, supply chain pressures, and business opportunities and risks.

Unlike purely numerical KPIs, these cards provide an executive-level interpretation of financial performance. The `Business_Insights` table includes source, source URL and period fields. The `Show Business Insight` measure is used as a visual-level filter to display the relevant narratives. Contextual market observations are distinguished from calculations derived directly from revenue data.

<!-- Add alternative fiscal-year insights screenshots here when available. -->

## Analytical Quality Assurance

The report includes a dedicated `Analytics QA` page that exposes core measures and supporting visuals separately from the final presentation layer.

Validation areas represented on the QA page include:

- Total revenue and year-over-year growth.
- Product revenue, regional revenue and revenue composition.
- iPhone and Services revenue and revenue share.
- Services YoY growth and change in revenue share (percentage points).
- Product-level revenue change and regional YoY performance.
- Growth-driver, regional-momentum and revenue-mix insight outputs.

The QA page contains 18 visual elements, including the fiscal-year slicer, KPI cards and analytical charts. It supports numerical validation and troubleshooting separately from the final dashboard. The report also contains dedicated year and quarter selectors and tooltip specifications in the final Deneb visuals.

<!-- Add the Analytics QA screenshot after uploading assets/analytics-qa.png. -->

## Dashboard Design

The dashboard uses a consistent Apple-inspired design system that balances analytical clarity with distinctive executive-level presentation.

- Custom executive dashboard layout.
- Frosted-glass analytical panels and restrained semantic color coding.
- Consistent typography and clear visual hierarchy.
- Custom Deneb chart geometry, data labels and map visualizations.
- Central iPhone-inspired business insights interface.
- Dynamic metrics, charts, labels and contextual narratives.

The visual identity supports the analytical experience rather than replacing it.

## Tools & Technologies

| Technology | Application |
|---|---|
| Power BI Desktop | Interactive BI reporting and semantic modeling |
| DAX | Financial measures, YoY comparisons and filter-context logic |
| Deneb | Custom analytical visualizations |
| Vega | Custom geographic visualization and Business Insights interface |
| Vega-Lite | Declarative analytical charts and formatting |
| CSV | Structured financial datasets |
| GitHub | Documentation and portfolio presentation |

## Repository Structure

```
Apple-Revenue-Intelligence/
├── README.md
├── assets/
│   ├── dashboard-fy2023.jpg
│   ├── dashboard-fy2024.jpg
│   ├── dashboard-fy2025.jpg
│   ├── dashboard-fy2026.jpg
│   ├── revenue-trend-quarter.jpg
│   └── data-model.jpg
└── data/
    ├── Apple_Product_Revenue_FY2022_2026_COMPLETE.csv
    └── Apple_Regional_Revenue_FY2022_2026_COMPLETE.csv
```

### Financial Datasets

- [Product Revenue — FY2022–FY2026](data/Apple_Product_Revenue_FY2022_2026_COMPLETE.csv)
- [Regional Revenue — FY2022–FY2026](data/Apple_Regional_Revenue_FY2022_2026_COMPLETE.csv)

### Power BI Project Availability

The original PBIX file is intentionally kept private to protect the proprietary dashboard design and analytical implementation.

A live demonstration and technical walkthrough are available upon request for recruitment and interview purposes.

## Skills Demonstrated

- Financial data analysis
- Business intelligence
- Relational data modeling
- Fact constellation architecture
- Financial data preparation
- Revenue growth decomposition
- Year-over-year analysis
- Product and regional performance analysis
- DAX
- Filter context management
- Custom data visualization
- Interactive dashboard development
- Analytical quality assurance
- Business storytelling
- UI/UX design for analytical products

## Author

**Ihor Prudkyi — Data Analyst**

[GitHub Profile](https://github.com/prutkih86-oss)

## Disclaimer

This is an independent analytical portfolio project created for educational and professional demonstration purposes.

It is not affiliated with, sponsored by, or endorsed by Apple Inc.
