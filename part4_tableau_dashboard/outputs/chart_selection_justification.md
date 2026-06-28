Chart Selection Justification
Sales Trend View
Question answered: How are our sales changing over time?
Chart type used: Continuous Line Chart
Field used for color, size, label, or filter: Order Date on the columns, Sales on the rows. I used the continuous month setting.
Design principle applied: I kept it clean and removed the background grid lines so the trend is easy to see without distraction.
Mistake avoided: I did not use a bar chart for this. Bar charts look too messy when trying to show changes over a long continuous period of time.

Regional Performance View
Question answered: Which region performs best and worst?
Chart type used: Filled Map
Field used for color, size, label, or filter: State for the geographic detail, and Profit for the color.
Design principle applied: I used a diverging color palette (orange and blue). This makes it instantly clear which states are losing money (orange) and which are making money (blue).
Mistake avoided: I avoided using a pie chart to show regions because it is too hard for the human eye to compare the sizes of pie slices accurately.

Category Profitability View
Question answered: Which categories and sub-categories drive profit or losses?
Chart type used: Horizontal Bar Chart
Field used for color, size, label, or filter: Sub-category on the rows, Profit on the columns, and Profit on the color mark.
Design principle applied: I sorted the bars in descending order. This creates a clear hierarchy so leadership can see the best items at the top and the worst at the bottom.
Mistake avoided: I avoided using vertical bars because the names of the sub-categories would have been cut off or forced to be written sideways, which is hard to read.

Discount vs Profit View
Question answered: How does discount relate to profit?
Chart type used: Scatter Plot
Field used for color, size, label, or filter: Average Discount on columns, Profit Margin on rows, and Order ID on the detail mark so every order is a dot.
Design principle applied: I used minimal clutter and added a zero line so the user can easily see when the dots fall below zero into negative profit territory.
Mistake avoided: I made sure to change the discount measure to Average instead of Sum. Sum of discount would have given a completely wrong and confusing number.

Shipping Performance View
Question answered: Which shipping mode causes delays?
Chart type used: Highlight Table / Bar Chart
Field used for color, size, label, or filter: My custom Shipping Delay Bucket calculated field on the columns, and Ship Mode on the color.
Design principle applied: I grouped the delivery days into logical buckets (Fast, Standard, Delayed) instead of showing every single day count, which makes it much more business friendly.
Mistake avoided: I avoided showing a massive text table with numbers that would require the user to do the math in their head. Grouping them visually makes the bottleneck obvious.