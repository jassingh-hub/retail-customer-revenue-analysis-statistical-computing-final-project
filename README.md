# Retail Customer Segmentation & Revenue Growth Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue)
![Seaborn](https://img.shields.io/badge/Seaborn-Analytics-teal)

## Executive Summary

This project analyzes customer purchasing behavior for
Regork, a fictional national grocery retailer, to identify
revenue growth opportunities through customer segmentation,
shopping frequency analysis, and targeted marketing strategies.

Using Python, over 1.46 million transaction records
representing approximately $4.60 million in revenue were
analyzed alongside household demographic and product data.

The analysis identified customers aged 25–34 as a promising
target segment due to their high average basket value
and relatively low shopping frequency.

A hypothetical 10% increase in shopping frequency could
generate approximately $45,337 in additional revenue
among the observed target households, assuming average
basket value remains constant.

The project concludes with a recommendation to implement
a controlled grocery marketing pilot to evaluate incremental
revenue and profitability.

## Business Objective

**How can Regork increase revenue by improving shopping
frequency among high-spending customer segments through
targeted product promotions and customer engagement strategies?**

The analysis focuses on:

- Identifying high-value customer segments.
- Understanding demographic purchasing behavior.
- Evaluating shopping frequency and basket value.
- Identifying product department growth opportunities.
- Quantifying potential incremental revenue.
- Developing actionable business recommendations.

## Dataset Overview

The analysis integrates three datasets from the
Complete Journey retail dataset:

| Dataset | Records | Purpose |
|---|---:|---|
| Transactions | 1,469,307 | Customer purchasing behavior |
| Demographics | 801 | Household segmentation |
| Products | 92,331 | Product and department analysis |

### Key Business Metrics

| Metric | Value |
|---|---:|
| Total Recorded Revenue | $4,596,039.58 |
| Transaction Records | 1,469,307 |
| Unique Households | 2,469 |
| Unique Shopping Baskets | 155,848 |
| Unique Products Purchased | 68,509 |
| Average Basket Value | $29.49 |
| Demographic Coverage | 56.41% |
| Target Segment Households | 142 |

Demographic coverage represents the percentage of
transaction records with available demographic information.

## Tools and Technologies

| Tool | Application |
|---|---|
| Python | Data analysis and transformation |
| Pandas | Data manipulation and integration |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analytical development and documentation |
| Complete Journey | Retail datasets |
| Microsoft PowerPoint | Executive communication |
| GitHub | Project documentation and version control |

## Analytical Methodology

The project follows a structured business analytics workflow:

1. Data extraction and exploration.
2. Missing value and duplicate assessment.
3. Data cleaning and transformation.
4. Multi-table integration and validation.
5. Exploratory data analysis.
6. Customer demographic segmentation.
7. Product department performance analysis.
8. Household spending gap analysis.
9. Sensitivity analysis excluding fuel purchases.
10. Financial revenue scenario modeling.
11. Strategic recommendations and performance measurement.

Data integration was performed using household and product
identifiers. Transaction counts and total revenue were
validated following the joins to ensure data integrity.

---

## Exploratory Data Analysis & Key Findings

### 1. Revenue by Customer Age Group
<img width="1176" height="526" alt="image" src="https://github.com/user-attachments/assets/a6351fe6-c5ce-46c9-9ff3-190bb3a5c03c" />

Customers aged 45–54 generate the highest total revenue,
at approximately $971,822, followed by customers aged
35–44 at approximately $724,357.

Together, these two segments account for approximately
64.6% of revenue among households with demographic
information.

**Business Insight:** Middle-aged customers represent
the largest existing revenue base. However, total revenue
alone does not necessarily identify the strongest
customer engagement opportunity.

### 2. Average Revenue per Household

<img width="1169" height="537" alt="Average revenue per household by age" src="https://github.com/user-attachments/assets/4fcd781e-d909-440d-8ec3-1dac5009f59a" />


Customers aged 35–44 generate the highest average revenue
per household at approximately $3,734.

| Age Group | Revenue per Household |
|---|---:|
| 35–44 | $3,734 |
| 45–54 | $3,374 |
| 25–34 | $3,193 |
| 55–64 | $2,935 |
| 19–24 | $2,732 |
| 65+ | $2,453 |

**Business Insight:** Customers aged 25–34 already
demonstrate relatively strong household spending,
making them a promising segment for further
customer engagement.

### 3. Purchasing Behavior by Household Income

<img width="1169" height="645" alt="Average basket value by household income" src="https://github.com/user-attachments/assets/c103c420-cd29-46de-ac2c-9d11f1d43c8c" />


Households earning between $150,000 and $174,999
record the highest average basket value at $52.18.

Higher-income households generally demonstrate
greater spending per shopping basket, although the
relationship is not strictly linear.

**Business Insight:** Income-based segmentation may
support differentiated promotional strategies and
personalized product recommendations.

Some higher-income categories contain relatively
small household samples, so these findings should
be interpreted cautiously.

### 4. Customer Spending vs. Shopping Frequency

<img width="1189" height="645" alt="Customer spending vs  Shopping frequency" src="https://github.com/user-attachments/assets/e19916ca-61fe-46ec-b72e-4cc0977c152a" />


The customer segmentation analysis identifies
customers aged 25–34 as a promising growth opportunity.

This segment demonstrates the highest average basket
value while recording relatively low shopping frequency.

| Target Segment Metric | Value |
|---|---:|
| Age Group | 25–34 |
| Observed Households | 142 |
| Total Revenue | $453,372.46 |
| Average Basket Value | $34.65 |
| Baskets per Household | 92.1 |
| Revenue per Household | $3,192.76 |

The visualization compares average basket value
against shopping baskets per household, with bubble
size representing the number of observed households.

**Business Insight:** Encouraging additional purchases
among this segment may provide a revenue growth
opportunity without relying exclusively on increasing
basket size or acquiring new customers.

#### Sensitivity Analysis: Excluding Fuel

To evaluate whether fuel purchases influenced the
customer segmentation results, the analysis was
repeated after excluding fuel transactions.

| Metric | All Departments | Excluding Fuel |
|---|---:|---:|
| Average Basket Value | $34.65 | $35.29 |
| Baskets per Household | 92.1 | 83.0 |
| Total Revenue | $453,372.46 | $415,937.75 |

After excluding fuel, customers aged 25–34 continue
to demonstrate the highest average basket value
and record the lowest shopping frequency among
the evaluated age groups.

This strengthens the rationale for prioritizing
this segment in a controlled marketing pilot.

### 5. Product Department Revenue Performance

<img width="1176" height="580" alt="Top 10 product departments by revenue" src="https://github.com/user-attachments/assets/aea63186-a137-4d23-92ed-6987e01b8ace" />


The Grocery department generates approximately
$2.32 million in revenue, accounting for 50.40%
of total recorded sales.

| Department | Revenue | Revenue Share |
|---|---:|---:|
| Grocery | $2,316,394 | 50.40% |
| Drug GM | $596,827 | 12.99% |
| Fuel | $329,594 | 7.17% |
| Produce | $322,859 | 7.02% |
| Meat | $308,575 | 6.71% |

**Business Insight:** Grocery represents the largest
existing revenue source and provides a logical
starting point for testing targeted customer
engagement strategies.

### 6. Department Spending by Customer Age

<img width="1179" height="530" alt="Average department spending by customer age" src="https://github.com/user-attachments/assets/a93428e9-2e23-4146-bbc8-d182d9831ad4" />


The heatmap evaluates average department spending
per household across customer age groups.

Grocery consistently represents the largest
spending category across the evaluated segments.

Customers aged 35–44 demonstrate particularly
strong spending across Grocery, Drug GM, Produce,
and Meat departments.

**Business Insight:** Department-level purchasing
patterns provide a foundation for identifying
potential cross-selling opportunities and
developing targeted promotional campaigns.

### 7. Department Spending Gap Analysis

<img width="1185" height="542" alt="Department spending gaps ages 25-34 vs 35-44" src="https://github.com/user-attachments/assets/b17cc59b-27b8-4d66-804c-408625199661" />


Customers aged 25–34 were compared against
customers aged 35–44, the highest-revenue
age group on a per-household basis.

| Department | Spending Gap per Household |
|---|---:|
| Grocery | $210.50 |
| Drug GM | $69.25 |
| Meat | $58.33 |
| Produce | $39.81 |
| Deli | $31.58 |
| Packaged Meat | $25.86 |
| Pastry | $9.84 |
| Nutrition | $5.76 |

Customers aged 25–34 spend approximately
$210.50 less per household on groceries
than customers aged 35–44.

This represents approximately 11.4% lower
grocery spending relative to the benchmark group.

**Business Insight:** Grocery represents the
largest spending gap among the evaluated
merchandise departments, supporting its
selection for an initial promotional pilot.

The spending gap identifies a potential
opportunity but does not establish unmet demand.

---

## Financial Growth Opportunity

### 8. Revenue Growth Scenario Modeling

<img width="1186" height="541" alt="Potential revenue from increased shopping frequency" src="https://github.com/user-attachments/assets/74f4bc0a-5d27-4ac6-937c-3424a4ed60a7" />


Financial scenarios were developed to estimate
the potential revenue impact of increased
shopping frequency among customers aged 25–34.

| Frequency Increase | Incremental Revenue | Projected Revenue |
|---|---:|---:|
| 5% | $22,668.62 | $476,041.08 |
| 10% | $45,337.25 | $498,709.71 |
| 15% | $68,005.87 | $521,378.33 |
| 20% | $90,674.49 | $544,046.95 |

### Scenario Assumptions

- Average basket value remains constant.
- The number of observed households remains constant.
- Revenue increases proportionally with shopping frequency.
- Estimates apply to the observed historical period.
- Promotional costs and product margins are not included.

### Grocery-Specific Revenue Opportunity

Customers aged 25–34 currently generate
$231,348.59 in Grocery department revenue.

| Grocery Revenue Growth | Incremental Revenue |
|---|---:|
| 5% | $11,567.43 |
| 10% | $23,134.86 |
| 15% | $34,702.29 |
| 20% | $46,269.72 |

### Comparison of 10% Growth Scenarios

| Scenario | Potential Incremental Revenue |
|---|---:|
| All Departments | $45,337.25 |
| Excluding Fuel | $41,593.78 |
| Grocery Revenue Only | $23,134.86 |

**Business Insight:** A targeted customer engagement
strategy could generate meaningful incremental
revenue if the assumed growth in purchasing
behavior is achieved.

These scenarios are illustrative, overlap,
and should not be added together. They do not
represent guaranteed outcomes or profit forecasts.

---

## Strategic Business Recommendations

### 1. Target High-Value Customer Segments

Prioritize customers aged 25–34 through
personalized marketing campaigns focused
on increasing repeat purchases.

### 2. Implement Grocery-Focused Promotions

Test promotional strategies such as:

- Personalized grocery coupons.
- Repeat-purchase incentives.
- Loyalty reward bonuses.
- Complementary product recommendations.
- Targeted grocery and produce bundles.

### 3. Conduct a Controlled Marketing Pilot

Implement an 8–12 week randomized pilot
using treatment and control groups.

Compare purchasing behavior to determine
whether the proposed strategies generate
incremental business value.

### 4. Evaluate Performance and Profitability

| KPI | Measurement Objective |
|---|---|
| Shopping Frequency | Increase repeat purchases |
| Average Basket Value | Maintain or improve spending |
| Incremental Revenue | Measure additional sales |
| Grocery Revenue | Evaluate department performance |
| Customer Retention | Monitor continued engagement |
| Incremental Profit | Evaluate returns after costs |

Expand the campaign only if the pilot
demonstrates positive incremental profitability.

## Limitations

- Demographic information is available for only
  56.41% of transaction records.
- Customer demographic segments vary in sample size.
- Household income and composition may influence
  purchasing behavior.
- Shopping baskets are used as a proxy for
  shopping frequency, not confirmed physical visits.
- Descriptive analysis cannot establish causality.
- Product costs and profit margins are unavailable.
- Financial scenarios rely on constant spending
  and household population assumptions.
- Historical findings may not generalize to
  the retailer's entire customer population.

## Conclusion

The analysis identifies customers aged 25–34
as a promising customer engagement opportunity
for Regork.

Despite demonstrating the highest average
basket value, this segment shops relatively
infrequently compared with other age groups.

The Grocery department provides a logical
starting point for testing targeted promotions
due to its revenue contribution and observed
household spending gap.

A hypothetical 10% increase in shopping
frequency represents approximately $45,337
in potential incremental revenue across
all departments for the observed target segment.

A controlled marketing pilot is recommended
to validate the opportunity and determine
whether the strategy generates sustainable
and profitable revenue growth.

## Skills Demonstrated

### Technical Skills

- Python Programming
- Pandas and NumPy
- Data Cleaning and Transformation
- Multi-Table Data Integration
- Data Quality Validation
- Exploratory Data Analysis
- Statistical Visualization
- Jupyter Notebook Documentation

### Business and Analytical Skills

- Customer Segmentation
- Retail Analytics
- Financial Scenario Modeling
- Sensitivity Analysis
- Revenue Growth Strategy
- Marketing Analytics
- KPI Development
- Business Intelligence
- Executive Communication
- Data-Driven Decision-Making

## Project Deliverables

| Deliverable | Description |
|---|---|
| [Jupyter Notebook](2026_bana4063_finalproject_jassingh.ipynb) | Complete Python analysis |
| [HTML Report](retail_revenue_analysis.html) | Detailed analytical report |
| [Executive Presentation](presentation/Regork_Executive_Presentation.pdf) | Business findings and recommendations |
| [PowerPoint Presentation](presentation/Regork_Executive_Presentation.pptx) | Executive presentation with speaker notes |
| [Visualizations](visualizations/) | Supporting analytical charts |

## Reproducing the Analysis

Clone the repository and install the
required Python dependencies.

```bash
pip install -r requirements.txt
```

Open the Jupyter Notebook and execute
all cells in sequential order.

The notebook retrieves the required
datasets through the completejourney_py
Python package.

## Data Source

Complete Journey retail transaction,
household demographic, and product datasets
accessed through the completejourney_py package.

This project was developed for academic
and analytical portfolio purposes using
Regork as a fictional business case.

## Author

**Jasdeep Singh**

Master's Student in Business Analytics

University of Cincinnati

Bachelor's Degree in Operations Management

Interests: Business Analytics, Financial Analytics,
Supply Chain Analytics, Business Intelligence,
and Data-Driven Strategy.


