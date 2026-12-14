# Apple Revenue Intelligence

**Financial Performance & Business Insights | Power BI Portfolio Project**

An interactive business intelligence solution designed to explore Apple's financial performance, identify revenue growth drivers, evaluate regional dynamics, and translate financial data into actionable business insights.

The project combines financial analytics, relational data modeling, dynamic DAX calculations, custom visualizations, and executive-level storytelling within an Apple-inspired dashboard.

---

## Dashboard Preview

<!-- Final dashboard screenshot will be added here -->

---

## Business Objectives

The project addresses five key business questions:

- How has Apple's revenue evolved over time?
- Which product categories contribute most to revenue growth?
- How dependent is Apple on iPhone revenue?
- Which geographic markets drive financial performance?
- What business opportunities and risks emerge from financial results?

---

## Project Scope

| Dimension | Coverage |
|---|---|
| Historical financial data | FY2022–FY2026 |
| Interactive reporting period | FY2023–FY2026 |
| Revenue analysis | Annual and quarterly |
| Product categories | 5 |
| Geographic segments | 5 |
| Data model | 10 tables |
| Business insights | Fiscal-year-specific |
| Reporting platform | Power BI |

FY2022 provides the historical baseline for year-over-year comparisons starting in FY2023.

---

## Data Sources

The financial datasets are based on Apple's official financial disclosures:

- Annual Reports (Form 10-K)
- Quarterly Reports (Form 10-Q)
- Official quarterly and annual financial results

Primary source:

[Apple Investor Relations](https://investor.apple.com/)

---

## Data Preparation

Financial data was structured into analytical datasets suitable for product-level and geographic revenue analysis.

The preparation process included:

- Structuring financial revenue data into CSV datasets
- Standardizing fiscal years and quarters
- Organizing product categories and geographic segments
- Maintaining consistent revenue units in USD millions
- Deriving fourth-quarter revenue from annual and quarterly figures where required
- Preparing historical periods for year-over-year comparisons
- Creating fiscal period keys for relational data modeling

---

## Data Model & Architecture

The Power BI semantic model consists of 10 tables.

Its relational core follows a fact constellation architecture, with two revenue fact tables sharing a common fiscal period dimension.

### Core Model

| Table | Role |
|---|---|
| Fiscal_Period | Shared fiscal period dimension |
| Product_Revenue | Product-level revenue fact table |
| Regional_Revenue | Geographic revenue fact table |

```mermaid
flowchart TD
    FP["Fiscal_Period"]
    PR["Product_Revenue"]
    RR["Regional_Revenue"]
    FP -->|"1 to many"| PR
    FP -->|"1 to many"| RR
```

The model uses one-to-many relationships and single-direction filtering from the shared fiscal period dimension to both revenue fact tables.

### Supporting Tables

| Table | Purpose |
|---|---|
| Quarter_Axis | Quarterly chart axis |
| Quarter_Slicer | Quarter selection |
| Revenue_Trend_Axis | Dynamic revenue trend axis |
| Waterfall_Axis | Growth decomposition axis |
| Regional_Trend_Data | Regional analysis support |
| Sparkline_Years | Historical KPI trends |
| Business_Insights | Fiscal-year-specific business insights |

Disconnected supporting tables provide additional flexibility for period selection, visualization logic, historical comparisons, and analytical storytelling.

---

## Interactive Filtering & Dynamic Calculations

The dashboard supports interactive financial period selection and context-dependent analytical calculations.

### Fiscal Year Selection

Users can switch between FY2023, FY2024, FY2025, and FY2026 to explore historical financial performance.

### Quarter Selection

The revenue trend visualization supports two analytical perspectives:

- Quarterly revenue performance within the selected fiscal year
- Historical comparisons of a selected quarter across fiscal years

### Dynamic DAX Calculations

- Total revenue
- Prior-year revenue
- Absolute revenue growth
- Year-over-year percentage growth
- Revenue beyond iPhone
- Product revenue share
- Product contribution to revenue growth
- Regional revenue growth
- Historical KPI trends

Dynamic calculations and visualization logic respond to the relevant reporting context.

---

## Dashboard Features

### Executive KPIs

- Total Revenue
- Revenue Beyond iPhone
- Year-over-year growth
- Historical revenue sparklines

### Revenue Trend

Interactive quarterly revenue analysis with year-over-year performance indicators and historical comparisons for selected quarters.

### Revenue Growth Drivers

Product-level contribution analysis identifying the categories responsible for revenue expansion or decline.

### Regional Performance

Geographic analysis combining a custom world map with regional revenue growth comparisons in both absolute and percentage terms.

### Revenue Mix

Product revenue composition, category-level performance, and dynamic identification of the largest revenue contributor.

### Business Insights

A dedicated insights section presented within a custom iPhone-inspired interface.

The section connects quantitative financial results with broader business context, highlighting:

- Market recovery
- Revenue diversification
- Growth concentration
- Profitability
- Supply chain pressures
- Business opportunities and risks

The displayed insights change according to the selected fiscal year, providing a contextual narrative alongside the financial visualizations.

---

## Key Business Insights — FY2026

| Metric | Result |
|---|---:|
| Total Revenue | $478.83B |
| Annual Revenue Growth | +15.1% |
| Revenue Beyond iPhone | $224.74B |
| Revenue Beyond iPhone Growth | +8.8% |
| iPhone Revenue Share | 53.1% |
| iPhone Contribution to Revenue Growth | 71% |
| Greater China Revenue Growth | +28.0% |

### Growth Concentration

iPhone generated approximately 71% of Apple's net annual revenue growth, highlighting its continued importance to the company's financial performance.

### Revenue Diversification

Revenue beyond iPhone reached $224.74 billion, demonstrating the substantial contribution of Apple's broader product and services ecosystem.

### Regional Growth

The Americas generated the largest absolute regional revenue increase, while Greater China recorded the highest percentage growth.

---

## Analytical Quality Assurance

The Power BI report includes a dedicated Analytics QA page for supporting analytical validation.

Key validation areas include:

- Revenue aggregation
- Fiscal period consistency
- Year-over-year comparisons
- Product revenue distribution
- Regional revenue distribution
- Dynamic reporting behavior

---

## Tools & Technologies

| Technology | Application |
|---|---|
| Power BI | Interactive business intelligence reporting |
| DAX | Financial metrics and context-dependent calculations |
| Deneb | Custom analytical visualizations |
| Vega / Vega-Lite | Declarative visualization logic and formatting |
| CSV | Structured financial datasets |
| GitHub | Project documentation and portfolio presentation |

---

## Dashboard Design

The dashboard was developed using a consistent Apple-inspired design system focused on analytical clarity and executive-level presentation.

Key design principles:

- Custom executive dashboard layout
- Apple-inspired visual identity
- Consistent typography and semantic color coding
- Frosted glass analytical panels
- iPhone-inspired business insights interface
- Custom chart geometry and data labels
- Clear visual hierarchy

The design prioritizes analytical functionality while maintaining a distinctive visual identity.

---

## Skills Demonstrated

- Financial data analysis
- Business intelligence
- Relational data modeling
- Fact constellation architecture
- Financial data preparation
- Revenue growth decomposition
- Year-over-year analysis
- Product and regional performance analysis
- DAX calculations
- Filter context management
- Dynamic visualization logic
- Custom data visualization
- Interactive dashboard development
- Analytical quality assurance
- Business storytelling
- UI/UX design for analytical products

---

## Author

**Ihor Prudkyi — Data Analyst**

[GitHub Profile](https://github.com/prutkih86-oss)

---

## Disclaimer

This is an independent analytical portfolio project created for educational and professional demonstration purposes.

It is not affiliated with, sponsored by, or endorsed by Apple Inc.
