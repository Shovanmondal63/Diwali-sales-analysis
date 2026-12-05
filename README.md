# Diwali Sales Analysis
### Customer Behavior, Revenue Patterns & Festive Retail Insights

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-Interactive%20Charts-3F4F75?logo=plotly)](https://plotly.com/python/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An exploratory data analysis (EDA) project focused on understanding customer purchasing behavior during India's Diwali festive sales season. The project cleans retail data, segments customers, compares sales across demographics and geography, and visualizes patterns that can inform marketing, merchandising, and inventory planning.

**Repository:** [Shovanmondal63/Diwali-sales-analysis](https://github.com/Shovanmondal63/Diwali-sales-analysis)

---

## Executive Summary

The analysis explores customer and order-level attributes such as gender, age group, marital status, state, zone, occupation, product category, order count, and purchase amount. It is designed to answer practical retail questions:

- Which customer segments contribute most to sales?
- How does purchasing behavior vary by age group and gender?
- Which states and zones generate the strongest sales?
- Which occupations and product categories are associated with higher purchase amounts?
- Where could marketing campaigns and inventory allocation be focused?

The repository's notebook reports **11,251 raw records across 15 columns**. Its cleaning workflow drops two unused columns, removes rows missing `Amount`, removes duplicate records, normalizes categorical values, and produces a cleaned dataset of **11,231 rows and 13 columns**.

> **Interpretation note:** This is descriptive analysis of the supplied dataset. Sales amount is treated as revenue proxy; the data does not establish causal effects or profit/margin.

## Project Objectives

1. Prepare a consistent dataset for analysis.
2. Examine sales by customer demographics.
3. Compare geographic and occupational segments.
4. Identify product categories with notable sales contribution.
5. Translate findings into business-oriented recommendations.
6. Build reproducible, interactive visualizations.

## Dataset

The analysis uses the Diwali sales CSV included in this repository.

| Field | Description |
|---|---|
| `User_ID` | Customer identifier |
| `Cust_name` | Customer name |
| `Product_ID` | Product identifier |
| `Gender` | Customer gender |
| `Age Group` | Customer age segment |
| `Age` | Customer age |
| `Marital_Status` | Encoded marital status (0/1 in raw data) |
| `State` | Customer's state |
| `Zone` | Geographic zone |
| `Occupation` | Customer occupation |
| `Product_Category` | Product category |
| `Orders` | Order count represented in the record |
| `Amount` | Purchase amount / sales value |
| `Status`, `unnamed1` | Unused columns removed during cleaning |

### Data preparation

The notebook's documented pipeline:

- Standardizes column names and renames `Age Group` to `Age_Group`.
- Removes unused `Status` and `unnamed1` columns.
- Excludes rows where `Amount` is missing.
- Converts numeric columns to appropriate types.
- Removes duplicate rows.
- Normalizes gender, state strings, and marital-status labels.
- Resets the index after cleaning.

## Analytical Areas

| Analysis | Business question | Suggested use |
|---|---|---|
| Gender and age-group sales | Which demographic segments contribute to sales? | Audience targeting |
| Marital-status comparison | How do purchase patterns differ by segment? | Campaign personalization |
| State and zone performance | Which regions are strongest? | Regional marketing and stock planning |
| Occupation analysis | Which occupational groups show higher sales? | Segment-specific offers |
| Product-category performance | What categories lead in sales amount? | Merchandising and inventory |
| Orders and average order value | How much value is generated per order? | Offer and basket strategy |

## Key Findings

The notebook is built to evaluate the following themes across the dataset:

- **Customer segmentation:** compare sales contribution across gender and age cohorts.
- **Geographic concentration:** rank states and zones by sales amount and order activity.
- **Occupational patterns:** identify customer occupations with higher aggregate sales.
- **Category mix:** assess product categories by sales amount and order count.
- **Marketing opportunities:** prioritize segments and regions using observed sales performance.

For exact rankings and figures, run the notebook or script against the included CSV. Results depend on the cleaned dataset and should not be generalized beyond its scope.

## Tools & Technologies

- **Python** — analysis scripting
- **Pandas, NumPy** — data preparation and aggregation
- **Plotly Express / Graph Objects** — interactive charts
- **Jupyter Notebook** — exploratory workflow

## Repository Structure

```text
Diwali-sales-analysis/
├── Diwali_Sales_Data_Project/    # All output plots
├── dataset/                      # Dataset CSV
├── Main.ipynb                    # Exploratory analysis notebook
├── LICENSE
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Shovanmondal63/Diwali-sales-analysis.git
cd Diwali-sales-analysis
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

**Linux/macOS**
```bash
source .venv/bin/activate
```

**Windows**
```bash
.venv\\Scripts\\activate
```

### 3. Install dependencies

```bash
pip install pandas numpy plotly jupyter
```

### 4. Run the notebook

```bash
jupyter notebook Main.ipynb
```

### 5. Run the Python analysis script

Place the CSV in the repository root or in `dataset/`, then run:

```bash
python analysis.py
```

The script writes cleaned data, segment summaries, and interactive HTML charts to `outputs/`.

## Business Recommendations

Recommendations should be finalized after checking the generated segment rankings:

- Use the highest-contributing age and gender segments to refine festive campaign audiences.
- Align regional inventory with state/zone sales performance, while accounting for logistics and stock constraints.
- Promote categories with strong sales contribution and monitor stock availability before peak demand.
- Compare average order value with order volume before deciding whether to prioritize premium offers or broad discounts.
- Validate campaign ideas with controlled experiments; descriptive associations alone do not prove that a campaign will increase sales.

## Limitations

- The dataset represents a specific festive sales context and may not reflect year-round customer behavior.
- `Amount` is not equivalent to profit because cost, margin, returns, and discount details are not provided.
- Some columns are removed because they are unused or empty in the source.
- Customer names and identifiers are not required for aggregate analysis; avoid publishing personal-level rows.
- Findings are descriptive, not causal.

## Future Enhancements

- Add a dashboard using Streamlit or Power BI.
- Add SQL-based validation and aggregate queries.
- Develop customer segmentation using RFM features if transaction-level dates and customer-level history are available.
- Compare sales with profit/margin when those fields become available.
- Add automated data-quality checks and reproducible report generation.

## Author

**Shovan Mondal**

- GitHub: [@Shovanmondal63](https://github.com/Shovanmondal63)

## License

This project is distributed under the MIT License. See [`LICENSE`](LICENSE).
