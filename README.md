# Part 4: Tableau Executive Dashboard & Data Storytelling

## Business Problem Summary
The retail leadership team requires a consolidated, interactive executive dashboard to transition away from static reporting. The objective is to monitor key performance indicators (Sales, Profitability, and Average Order Value) while simultaneously identifying underlying business risks—such as margin erosion from deep discounts or high product return rates—and discovering growth opportunities across various regions and customer segments.

## Dataset Description
**File:** `data/dashboard_sales_data.xlsx`
The analysis utilizes a comprehensive retail transaction dataset. 
* **Dimensions:** Order Date, Ship Date, Geographic Location (Region, State, City), Product Hierarchy (Category, Sub-Category), Customer Segment, and Ship Mode.
* **Measures:** Sales, Profit, Discount, and Quantity.
* **Flags:** A binary `return_flag` to track successfully completed vs. returned orders.

## Tableau Workbook Description
**File:** `tableau/executive_dashboard.twbx`
This packaged Tableau workbook contains a highly interactive, single-view executive dashboard. It is designed for top-down analysis, allowing leadership to instantly grasp macro-level performance via KPI banners, and then drill down into specific regional or category-level performance using interactive chart elements.

## Calculated Fields Created
To enable deeper analytical insights, the following custom calculated fields were engineered in Tableau:
1. **Profit Margin:** `SUM([Profit]) / SUM([Sales])` 
   * *Purpose:* Normalizes profitability to evaluate efficiency regardless of total sales volume.
2. **Cost:** `SUM([Sales]) - SUM([Profit])` 
   * *Purpose:* Extracts the baseline cost of goods sold (COGS) for margin analysis.
3. **Average Order Value (AOV):** `SUM([Sales]) / COUNTD([Order ID])` 
   * *Purpose:* Measures customer purchasing power and average transaction size.
4. **Return Rate:** `COUNTD(IF [Returned] = 'Yes' THEN [Order ID] END) / COUNTD([Order ID])` 
   * *Purpose:* Identifies the percentage of orders resulting in a return, highlighting quality or logistical risks.
5. **Shipping Delay Bucket:** * *Logic:* `IF DATEDIFF('day', [Order Date], [Ship Date]) <= 2 THEN "0-2 Days" ELSEIF DATEDIFF('day', [Order Date], [Ship Date]) <= 4 THEN "3-4 Days" ELSE "5+ Days" END`
   * *Purpose:* Categorizes fulfillment speed to analyze the correlation between logistics efficiency and profitability.

## Dashboard Components
The executive dashboard is comprised of the following key views:
* **Executive KPIs:** Top-line summary cards displaying Total Sales, Total Profit, and Average Order Value.
* **Sales Trend View (Line Chart):** Tracks monthly revenue to identify seasonality and sales cycles.
* **Regional Performance View (Symbol Map):** Maps geographic sales volume (size) and profitability (color gradient).
* **Category Profitability View (Horizontal Bar Chart):** Compares financial performance across product sub-categories.
* **Customer Segment View (Bar Chart):** Analyzes sales and AOV distribution across B2B and B2C segments.
* **Shipping Performance View (Vertical Bar):** Correlates delivery delay buckets with profit margins.
* **Discount vs. Profit View (Scatter Plot):** Assesses the effectiveness and margin impact of promotional strategies.
* **Return Analysis View (Horizontal Bar):** Highlights operational risk by showing return rates per category.

## Filters and Interactions Used
* **Global Filters:** Interactive dropdowns allow the user to filter the entire dashboard by `Region`, `Category`, `Customer Segment`, `Date Range`, and `Ship Mode`.
* **Dashboard Actions:** The dashboard utilizes action filters for seamless drill-down. 
  * *Map Interaction:* Clicking a specific region on the map automatically filters the Category Profitability and Sales Trend charts to that location.
  * *Category Interaction:* Selecting a category bar updates the segment and discount views to isolate performance for that specific product line.

## Key Business Insights
* **The Profit Engine:** The Technology category (specifically Machines and Copiers) is the primary driver of organizational profitability.
* **The Margin Drain:** While Furniture generates significant top-line revenue, it yields negligible profit and suffers from an alarming return rate exceeding 8%.
* **Logistical Impact:** There is a direct correlation between fast shipping (0-2 days) and high profit margins. Delays beyond 3 days severely degrade profitability.
*(For a full breakdown of insights, see `outputs/business_insights.md`)*

## Dashboard Story Summary
The dashboard narrative guides leadership from a macro view of strong top-line revenue (₹3.19Cr) and seasonal peaks down to micro-level operational risks. It highlights the tension between driving sales volume in the Furniture category and the margin-destroying reality of its high return rates. The story concludes with actionable recommendations to optimize supply chain routing for faster deliveries and to reevaluate discounting strategies that currently do not yield proportionate profit gains.
*(For the complete narrative, see `outputs/dashboard_story.md`)*

## Assumptions and Limitations
* **Assumptions:** We assume the `Order Date` is the point of revenue recognition and that all logged returns are finalized. We also assume discounts are applied linearly across the basket.
* **Limitations:** The dataset lacks granular cost visibility. Because we do not have a breakdown of marketing spend, warehouse overhead, or specific freight costs, the "Profit" metric represents gross margin rather than true net profit. Furthermore, external market context (e.g., competitor pricing) is not captured.

## Screenshots Included
The following visual evidence is located in the `screenshots/` directory:
* `full_dashboard.png`: The complete, fully assembled executive dashboard.
* `sales_trend_view.png`: The time-series analysis of seasonal revenue.
* `regional_performance_view.png`: The geographic distribution of sales and profit.
* `category_profitability_view.png`: The sub-category breakdown highlighting Technology's dominance.
* `filter_interaction_view.png`: Visual proof of cross-filtering functionality in action.