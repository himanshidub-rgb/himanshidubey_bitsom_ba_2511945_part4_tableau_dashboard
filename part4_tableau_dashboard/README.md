Tableau Executive Dashboard - Part 4
Business Problem Summary
The leadership team at our retail company needs a way to monitor how well we are doing. Even though we have good sales, our profits are not always consistent. I built this dashboard to help management figure out where we are losing money, specifically looking at things like product categories, regional performance, shipping delays, and how discounts are eating into our margins.

Dataset Description
The dataset provided is called dashboard_sales_data.xlsx. It contains 4,200 rows of retail orders. The columns include information about the order date, shipping date, customer segments, locations, product details, sales amounts, profit, discounts, and whether the item was returned.

Tableau Workbook Description
The tableau file is an interactive executive dashboard. It includes a high-level summary at the top using KPI cards, and 5 main charts below that break down the business performance. I used a clean layout and consistent colors (blue for good, orange for bad) so that non-technical managers can easily understand it.

Calculated Fields Created
I created the following fields in Tableau for this project:

Profit Margin: SUM(profit) / SUM(sales)

Cost: sales - profit

Average Order Value: SUM(sales) / COUNTD(order_id)

Return Rate: SUM(return_flag) / COUNTD(order_id)

Shipping Delay Bucket: Uses an IF statement to group delivery days into Fast (0 to 2 days), Standard (3 to 5 days), and Delayed (6 plus days).

Dashboard Components
KPI Cards: Shows total Sales, Average Order Value, Profit Margin, and Return Rate at the top.

Sales Trend: A line chart showing revenue over the years.

Regional Performance: A map showing profit by state.

Category Profitability: A sorted bar chart showing which items make the most money.

Discount vs Profit: A scatter plot showing how big discounts lead to negative profits.

Shipping Performance: A chart showing how many standard shipments are delayed.

Filters and Interactions Used
I added global filters for Region, Category, and Date so the user can slice the data however they want. I also added a Dashboard Action Filter. If you click on a specific state on the map, all the other charts update to show only the data for that state.

Key Business Insights
Discounts over 30 percent are causing us to lose money.

Technology items (like Copiers) are our biggest profit drivers.

The South region is our best market, while the West is struggling.

Standard Class shipping has a major delay problem that needs to be fixed.

Dashboard Story Summary
The main takeaway from my analysis is that the company is chasing sales volume at the expense of profit. We are relying too much on deep discounts, which is ruining our profit margins. If we fix our shipping bottlenecks and cap our discounts, the company will be much more profitable.

Assumptions and Limitations
Assumptions: I assumed all the currency is in US Dollars and that the data in the file is clean and accurate.

Limitations: I did not have any data on marketing costs or overhead expenses, so the profit number is only gross profit, not net profit.

Screenshots Included
I have included all required screenshots in the screenshots folder:

full_dashboard.png

sales_trend_view.png

regional_performance_view.png

category_profitability_view.png

filter_interaction_view.png