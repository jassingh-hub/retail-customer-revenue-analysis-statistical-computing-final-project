# Retail Customer Segmentation & Revenue Growth Analysis

## Project Overview

This project analyzes customer purchasing behavior for Regork,
a fictional national grocery retailer, to identify actionable
opportunities for revenue growth through targeted marketing,
customer segmentation, and increased shopping frequency.

The analysis integrates transaction, household demographic,
and product data to develop data-driven recommendations
for executive decision-making.

## Business Objective

How can Regork increase revenue by improving shopping
frequency among high-spending customer segments through
targeted product promotions and customer engagement?

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Complete Journey Dataset
- Microsoft PowerPoint

## Dataset Overview

| Metric | Value |
|---|---:|
| Transaction Records | 1,469,307 |
| Recorded Revenue | $4,596,039.58 |
| Unique Households | 2,469 |
| Household Demographic Profiles | 801 |
| Shopping Baskets | 155,848 |
| Unique Products Purchased | 68,509 |
| Average Basket Value | $29.49 |

## Analytical Methodology

1. Data extraction and preparation
2. Missing value and duplicate assessment
3. Multi-table data integration and validation
4. Exploratory data analysis
5. Customer demographic segmentation
6. Product department performance analysis
7. Household spending gap analysis
8. Sensitivity analysis excluding fuel purchases
9. Financial revenue scenario modeling
10. Strategic business recommendations

## Key Business Findings

### 1. Customer Revenue Concentration

Customers aged 35–54 account for approximately 64.6%
of revenue among households with demographic information,
representing approximately $1.70 million in recorded sales.

![Revenue by Age](visualizations/revenue_by_age.png)

### 2. High-Spending Customer Growth Opportunity

Customers aged 25–34 demonstrate the highest average
non-fuel basket value at $35.29 while recording the
lowest shopping frequency at 83 baskets per household.

This identifies a potential opportunity to increase
revenue through repeat purchasing and customer engagement.

![Customer Growth Opportunity](visualizations/customer_growth_opportunity.png)

### 3. Grocery Department Performance

The Grocery department generates approximately
$2.32 million in recorded revenue, accounting for
50.40% of total sales.

![Department Revenue](visualizations/department_revenue.png)

### 4. Department Spending Gap

Customers aged 25–34 spend $210.50 less per household
on groceries than customers aged 35–44.

Grocery represents the largest spending gap among
the merchandise departments evaluated.

![Department Spending Gap](visualizations/department_spending_gap.png)

### 5. Financial Growth Scenarios

A hypothetical increase in shopping frequency could
generate additional revenue among the 142 observed
households in the target customer segment.

| Growth Scenario | Potential Incremental Revenue |
|---|---:|
| 5% Frequency Increase | $22,668.62 |
| 10% Frequency Increase | $45,337.25 |
| 15% Frequency Increase | $68,005.87 |
| 20% Frequency Increase | $90,674.49 |

A separate 10% increase in grocery revenue represents
a potential incremental revenue opportunity of $23,134.86.

These scenarios are illustrative, overlap, and should
not be interpreted as guaranteed revenue or profit.

![Revenue Scenarios](visualizations/revenue_growth_scenarios.png)

## Business Recommendations

- Target customers aged 25–34 with personalized
  grocery promotions.
- Introduce repeat-visit loyalty incentives.
- Conduct an 8–12 week randomized marketing pilot.
- Monitor shopping frequency, average basket value,
  incremental revenue, and profitability.
- Expand the campaign only after demonstrating
  positive incremental profitability.

## Limitations

- Demographic information is available for only
  56.41% of transaction records.
- Customer segments vary in sample size.
- Descriptive analysis does not establish causality.
- Product cost and profit margin data are unavailable.
- Revenue scenarios depend on assumptions regarding
  customer behavior and spending.

## Skills Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis
- Multi-Table Data Integration
- Customer Segmentation
- Retail Analytics
- Data Visualization
- Financial Scenario Modeling
- Sensitivity Analysis
- Business Intelligence
- Strategic Decision-Making
- Executive Communication

## Project Deliverables

- [Python Analysis Notebook](retail_revenue_analysis.ipynb)
- [Full Analytical Report](retail_revenue_analysis.html)
- [Executive Presentation](presentation/Regork_Executive_Presentation.pdf)
- [PowerPoint Presentation](presentation/Regork_Executive_Presentation.pptx)

## Reproducing the Analysis

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Open the Jupyter Notebook and execute all cells.

## Data Source

Complete Journey retail transaction, demographic,
and product datasets accessed through the
completejourney_py Python package.

## Author

Jasdeep Singh

Graduate Student — Business Analytics

University of Cincinnati

Background in Operations Management

