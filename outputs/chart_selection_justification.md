# Chart Selection Justification

## Introduction

Each visualization within the Tableau Executive Dashboard was selected to answer a specific business question while following recognized data visualization best practices. The goal is to maximize clarity, support executive decision-making, and avoid misleading visual representations.

---

# 1. Sales Trend View

## Business Question

How are sales changing over time, and is there seasonality?

### Chart Type

Line Chart

### Why This Chart?

Line charts are the standard and most effective visual for displaying continuous data over a period of time. They make it immediately easy to spot peaks, valleys, and overall trajectory.

### Fields Used

- X-Axis: Order Date
- Y-Axis: Sales
- Filter: Region, Category, Date
- Color: Sales Trend

### Design Principle Applied

Removed excessive gridlines to maintain a clean layout. The x-axis is clearly labeled by month, and the y-axis uses clean currency formatting.

### Mistake Avoided

Avoided using a bar chart for time-series data, which can look cluttered and makes trend-spotting slightly harder when dealing with numerous data points.

---

# 2. Regional Performance View

## Business Question

Which regions or states generate performs best?

### Chart Type

Symbol Map

### Why This Chart?

Geographic questions are best answered with maps. A symbol map allows us to encode two distinct metrics (Sales and Profit) onto a single location.

### Fields Used

- Category: Region
- Measure: Sales and Profit
- Color: Profit
- Filter: Customer Segment

### Design Principle Applied

Kept the background map light and muted (minimalist) so the data points stand out.

### Mistake Avoided

Avoided a filled map (choropleth) because large states with low sales can visually overpower small states with high sales. Symbol maps prevent this distortion.

---

# 3. Category Profitability View

## Business Question

Which product categories and sub-categories generate the highest profit?

### Chart Type

Horizontal Bar Chart

### Why This Chart?

Horizontal bars easily accommodate long sub-category names without tilting the text (which reduces readability). 

### Fields Used

- Category: Category
- Measure: Profit
- Color: Profit Margin
- Filter: Region

### Design Principle Applied

Clear hierarchy by grouping sub-categories within their parent Category. Sorted logically to show relative weight.

### Mistake Avoided

Avoided a Pie Chart or Donut Chart. With over 10 sub-categories, a pie chart would be illegible.

---

# 4. Customer Segment View

## Business Question

How do customer segments compare?

### Chart Type

Grouped Bar Chart

### Why This Chart?

Grouped bars allow easy comparison of multiple customer segments.

### Fields Used

- Category: Customer Segment
- Measure: Sales and Profit
- Color: Customer Segment

### Design Principle

Consistent grouping simplifies comparison.

### Mistake Avoided

Avoided multiple pie charts that reduce readability.

---

# 5. Shipping Performance View

## Business Question

How do shipping delays impact profit margins?

### Chart Type

Vertical Bar Chart

### Why This Chart?

Perfect for comparing a single quantitative metric (Profit Margin) across distinct, ordinal categories (Delay Buckets).

### Fields Used

- Category: Ship Mode
- Measure: Average Delivery Days
- Color: Shipping Delay Bucket

### Design Principle Applied

Clear, readable axis labels.

### Mistake Avoided

Avoided complex line charts since the delay buckets are discrete categories, not a continuous timeline.

---

# 6. Discount vs Profit View

## Business Question

How does discount affect profitability?

### Chart Type

Scatter Plot

### Why This Chart?

Scatter plots effectively reveal relationships between two continuous variables.

### Fields Used

- X-Axis: Discount
- Y-Axis: Profit
- Color: Category
- Size: Sales

### Design Principle

Individual points reveal trends and outliers.

### Mistake Avoided

Avoided line charts because discount values are not sequential.

---

# 7. Return Analysis View

## Business Question

Which category has the highest return risk?

### Chart Type

Horizontal Bar Chart

### Why This Chart?

Simple, clear comparison of a ratio (Return Rate) across our top three categories.

### Fields Used

- Category: Product Category or Customer Segment
- Measure: Return Rate
- Color: Returned Orders

### Design Principle Applied

Minimal clutter. Directly answers the question without requiring the user to do mental math.

### Mistake Avoided

Avoided using absolute return volume, which would skew the data toward high-selling categories. Using a *Rate* (percentage) provides a true risk assessment.

---

# Dashboard Design Principles

The Executive Dashboard follows these visualization best practices:

- Appropriate chart selection
- Clear visual hierarchy
- Minimal visual clutter
- Consistent color palette
- Readable labels and titles
- Proper sorting
- Interactive filtering
- Accurate scales
- Business-focused formatting

---

# Conclusion

Each visualization was carefully selected to answer a specific business question while supporting executive decision-making. Together, the charts provide a complete and connected view of sales performance, profitability, customer behavior, shipping efficiency, discount strategy, and return analysis, enabling leadership to make informed, data-driven decisions.
