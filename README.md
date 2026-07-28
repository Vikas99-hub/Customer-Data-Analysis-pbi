
# Customer Data Analysis — Shopping Mall Dataset (Istanbul, 2021–2023)

A Power BI analysis of customer shopping behavior across 10 shopping malls in Istanbul, examining how gender, age, and payment method relate to purchasing patterns, and identifying revenue drivers by product category and mall location.

## Dataset

- **Source:** Shopping mall transaction records, Istanbul
- **Period:** January 2021 – March 8, 2023 (final month is partial)
- **Size:** 99,457 transactions
- **Fields:** `invoice_no`, `customer_id`, `gender`, `age`, `category`, `quantity`, `price`, `payment_method`, `invoice_date`, `shopping_mall`

## Repository Contents

| File | Description |
|---|---|
| `customer_data.csv` | Raw transaction dataset |
| `customer_data_analysis.pbix` | Power BI report (4 pages: Gender, Age, Payment Method, Overview) |
| `Customer_Data_Analysis_Report.docx` | Written insights report with charts and recommendations |
| `Customer_Data_Analysis_Presentation.pptx` | Summary slide deck |
| `README.md` | This file |

## Methodology

1. **Data preparation (Power Query):** converted `invoice_date` to a proper date type, added a calculated `Revenue` column (`quantity × price`), and bucketed customers into 5 age groups (18-25, 26-35, 36-45, 46-55, 56+).
2. **DAX measures:** `Total Revenue`, `Total Quantity`, `Total Transactions`.
3. **Visualization:** built 4 report pages in Power BI covering gender, age, payment method, and an executive overview (category mix, mall performance, monthly revenue trend).
4. **Insight derivation:** interpreted each visual to surface business-relevant findings, documented in the Word report and condensed into the slide deck.

## Key Findings

- **Gender:** No meaningful difference in behavior. Female and Male customers split ~60/40 across transactions, units sold, and revenue, with near-identical basket size (~2,500 per transaction) and a flat category mix.
- **Age:** The 56+ group is the most valuable segment — highest transaction count, units sold, and revenue — while 18-25 is the smallest. Basket size is flat across all age groups. Technology purchases mildly over-index with the 26-35 group.
- **Payment method:** Cash leads overall (44.7%), followed by Credit Card (35.1%) and Debit Card (20.2%). This split is stable across every age group, gender, and category.
- **Category:** Revenue is concentrated — Clothing (45.3%), Shoes (26.5%), and Technology (23.0%) together account for ~95% of total revenue.
- **Shopping mall:** Real variation exists — Mall of Istanbul and Kanyon lead (51M each), while the bottom tier of malls sits around 12–13M.
- **Trend:** Monthly revenue is stable (~8.3M–10.3M) from January 2021 through February 2023, with no clear growth, decline, or seasonality. The apparent drop in the final period reflects incomplete data (dataset ends March 8, 2023), not an actual business decline.

## Recommendations

- Demographic segmentation (gender, age, payment method) adds little value for marketing/category strategy — apply broad, non-segmented approaches.
- Prioritize retention in the 56+ segment; consider targeted acquisition campaigns for the smaller 18-25 segment.
- Keep Clothing, Shoes, and Technology as the core focus of inventory and promotions.
- Investigate what differentiates top-performing malls (Mall of Istanbul, Kanyon) from lower performers to inform expansion or improvement strategy.
- Maintain uniform POS and cash-handling infrastructure across malls, given the consistent payment method split.

## Tools Used

- **Power BI Desktop** — data modeling, DAX, visualization
- **Power Query** — data cleaning and transformation
- **Microsoft Word** — insights report
- **Microsoft PowerPoint** — summary presentation