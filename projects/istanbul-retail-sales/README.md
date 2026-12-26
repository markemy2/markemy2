# Istanbul Retail Sales | Power BI

An academic portfolio project by Mark Emmanuel. I cleaned and summarised retail shopping records in Excel, then built an interactive Power BI report to compare activity across 10 Istanbul malls, eight product categories and three payment methods.

## Dashboard preview

![Corrected Istanbul retail dashboard preview showing 99,457 transaction records, 298,712 units, 10 malls and comparable year-to-date counts](dashboard-preview.svg)

*Static portfolio preview rebuilt from verified aggregates from my Power BI project. For a like-for-like comparison, the year chart uses 1 January to 8 March for each year. Revenue is omitted pending validation.*

## What I found

- **99,457 transaction records** contain **298,712 units sold**. The cleaned file has no customer ID, so the record count is not a count of unique shoppers.
- **Clothing accounted for 103,558 units**, or **34.7%** of total volume, the largest share of any category.
- **Mall of Istanbul and Kanyon accounted for 39,766 records combined**, or **40.0%** of the records in the dataset. That shows where activity in this dataset is concentrated, not which malls were most profitable.
- **The 2023 data ends on 8 March.** For a fair comparison, use the same 1 January to 8 March window in each year rather than comparing partial-year totals with full years.

## What the dashboard lets you do

Filter by year, mall, product category or gender to compare a segment against the overall mix. For example, select one mall and compare its most-purchased categories with the results across all 10 malls.

## Data quality checks

I verified the record count and quantity totals against the cleaned CSV. The original report's revenue measure is not used as a headline finding: the column labelled `Unit Price` appears to scale with quantity already, so multiplying it by quantity again can overstate revenue. The dataset has no cost field, so the report does not estimate profit margins.

## Data source

[Customer Shopping Dataset – Retail Sales Data](https://www.kaggle.com/datasets/mehmettahiraslan/customer-shopping-dataset), published on Kaggle by Mehmet Tahir Aslan. Coverage in the cleaned file: 1 January 2021 to 8 March 2023. This is an academic analysis of a public dataset, not a client engagement. The project write-up does not redistribute the raw data.
