# Super Store Profitability Analysis

An Excel analysis of Super Store order data. The project covers data cleaning, pivot tables, an interactive dashboard and a short list of findings on profit, discounts and shipping.

![Dashboard](images/dashboard.png)

## Dataset
- Raw data: 15,000 rows and 25 columns
- Cleaned data: 15,000 rows and 28 columns

## Tools
Microsoft Excel: Power Query, PivotTables, PivotCharts and slicers.

## Workbook structure
| Sheet | Content |
|---|---|
| Dataset | Raw data |
| After Cleaning | Cleaned dataset (Excel table) |
| Pivot table | Pivot tables behind the charts |
| dashboard | 7 charts with slicers (Order year, Category, Market, Ship mode) |
| insights | Findings and recommendations |

## Key insights

**Overview**
- Total profit is $498K, but shipping costs of $386K (77% of profit) leave a net profit of only $112K.
- 24% of order lines are loss-making.

**Discounts**
- Lines with no discount average +$66 profit and are never loss-making, while lines discounted above 30% lose money on average, and 86-99% of them are loss-making.

**Categories and products**
- Technology is the most profitable category ($75.6K net profit), followed by Office Supplies ($49.5K).
- Furniture loses $13K after shipping, because its shipping cost ($123K) exceeds its profit ($110K).
- Tables is the weakest sub-category (-$9K profit, 54% of lines at a loss).
- 652 products (20%) are loss-making, costing $103K in total, and the worst is Hoover Stove, White (-$6.1K).

**Markets and countries**
- EU ($40.7K), APAC ($36.4K) and the US ($32.0K) lead on net profit, while EMEA is negative (-$10.4K) because shipping exceeds profit.
- Turkey and Nigeria lose $29K and $22K in profit, with about 99% of lines at a loss and average discounts of 60-70%.

**Customers**
- The US has the most customers (681), followed by France (349) and Mexico (314).
- The top 10% of customers (146) generate 54% of total profit, while 324 customers (22%) are loss-making, costing $94.7K.
- 248 customers (17%) ordered only once, and the average customer places 5.2 orders.

**Shipping and priority**
- First Class and Same Day have negative net profit (-$15.8K and -$6.7K), and so do High and Critical priority orders (-$9.1K and -$15.8K).

## Recommendations
- Cap discounts at 20-30%.
- Review pricing and shipping for Tables and Furniture.
- Reassess expensive shipping modes and the Turkey and Nigeria markets.
- Protect top customers and run retention campaigns for one-time buyers.

## Data note
Sales was excluded from the analysis due to placeholder values (1,000,000) in the dataset, so profit-based metrics were used. Negative Sales and Quantity values were treated as sign errors (assumption).

## Files
- `superstore_analysis.xlsx` - the full workbook. Download it and open it in Excel to use the slicers (GitHub does not render Excel dashboards).
