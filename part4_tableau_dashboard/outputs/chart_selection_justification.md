# Chart Selection Justification

## Visualization Design Principles

The dashboard was designed using business intelligence and data visualization best practices to help leadership quickly understand sales performance and make informed decisions.

### 1. Correct Chart Selection

* **Sales Trend View (Line Chart):**
  A line chart was selected because it clearly shows how sales change over time and helps identify trends, seasonality, and fluctuations.

* **Regional Performance View (Horizontal Bar Chart):**
  A horizontal bar chart was used to compare total sales across regions, making it easy to identify the highest and lowest performing regions.

* **Category Profitability View (Bar Chart):**
  A bar chart was chosen to compare sales and profitability across product categories and sub-categories.

* **Discount vs Profit View (Scatter Plot):**
  A scatter plot was selected to analyze the relationship between discount percentage and profit, helping identify whether higher discounts reduce profitability.

* **Customer Segment View (Bar Chart):**
  A bar chart was used to compare sales across customer segments for easy performance comparison.

* **Return Analysis View (Bar Chart):**
  A bar chart was selected to compare return counts across categories and identify products with higher return rates.

---

## 2. Clear Visual Hierarchy

* KPI cards are placed at the top to display key business metrics.
* Trend and regional performance charts are positioned next because they represent overall business performance.
* Supporting analytical charts are displayed below to provide detailed insights.

---

## 3. Minimal Clutter

* Only essential charts were included.
* Unnecessary labels and decorative elements were avoided.
* The dashboard uses a clean layout to improve readability.

---

## 4. Consistent Color Usage

* A consistent blue color palette is used throughout the dashboard.
* Similar chart types use the same color to maintain visual consistency.

---

## 5. Proper Labels

* Every chart includes descriptive titles.
* Axes are clearly labeled.
* KPI cards clearly indicate the metric being displayed.

---

## 6. Readable Titles

Each visualization has a business-friendly title, including:

* Executive Sales Performance Dashboard
* Sales Trend View
* Regional Performance View
* Category Profitability View
* Discount vs Profit View
* Customer Segment View
* Return Analysis View

---

## 7. Appropriate Sorting

* Regional performance is sorted by sales.
* Category charts are sorted to highlight the highest-performing categories.
* Customer segments are displayed for easy comparison.

---

## 8. Useful Filters

Interactive dashboard filters include:

* Region
* Category
* Customer Segment

These filters allow users to explore data for specific business segments and improve decision-making.

---

## 9. Avoidance of Misleading Scales

* Charts use appropriate axis scales.
* No truncated axes were used to exaggerate differences.
* Values are displayed proportionally to represent the data accurately.

---

## 10. Focus on Business Interpretation

The dashboard enables leadership to:

* Monitor overall sales performance.
* Compare regional performance.
* Identify profitable product categories.
* Evaluate the impact of discounts on profit.
* Compare customer segment performance.
* Analyze return patterns.
* Filter the dashboard to investigate specific business areas.

Overall, the dashboard follows visualization best practices by using appropriate chart types, consistent formatting, clear labels, interactive filters, and a logical layout to support executive decision-making.

---

# Detailed Chart Selection Explanation

## 1. Sales Trend View

**Business Question:**  
How are sales changing over time?

**Why this chart type?**  
A line chart is the most suitable visualization for showing monthly sales trends and identifying seasonal patterns.

**Fields Used**
- Columns: Order Date (Month)
- Rows: Sales
- Filter: Region
- Label: Sales values

**Design Principle Applied**
- Clear trend visualization
- Minimal clutter
- Readable axis labels

**Mistake Avoided**
- Did not use a bar chart because a line chart better represents trends over time.

---

## 2. Regional Performance View

**Business Question:**  
Which region generates the highest sales?

**Why this chart type?**  
A horizontal bar chart makes it easy to compare sales across multiple regions.

**Fields Used**
- Rows: Region
- Columns: Sales
- Filter: Region

**Design Principle Applied**
- Easy comparison
- Consistent color scheme
- Clear labels

**Mistake Avoided**
- Avoided pie charts because they make comparisons more difficult.

---

## 3. Category Profitability View

**Business Question:**  
Which product categories and sub-categories contribute the most to business performance?

**Why this chart type?**  
A bar chart allows quick comparison between categories and sub-categories.

**Fields Used**
- Category
- Sub-Category
- Sales / Profit

**Design Principle Applied**
- Proper sorting
- Readable labels
- Clear comparison

**Mistake Avoided**
- Avoided overcrowded visualizations that would reduce readability.

---

## 4. Customer Segment View

**Business Question:**  
Which customer segment contributes the highest sales?

**Why this chart type?**  
A horizontal bar chart clearly compares sales across customer segments.

**Fields Used**
- Customer Segment
- Sales

**Design Principle Applied**
- Consistent formatting
- Simple comparison

**Mistake Avoided**
- Avoided unnecessary colors and visual distractions.

---

## 5. Discount vs Profit View

**Business Question:**  
How does discount affect profitability?

**Why this chart type?**  
A scatter plot is appropriate for analyzing the relationship between two numerical variables.

**Fields Used**
- X-Axis: Discount
- Y-Axis: Profit

**Design Principle Applied**
- Shows correlation
- Simple layout
- Accurate scaling

**Mistake Avoided**
- Avoided misleading scales that could exaggerate relationships.

---

## 6. Return Analysis View

**Business Question:**  
Which categories experience higher product returns?

**Why this chart type?**  
A bar chart effectively compares return counts across categories.

**Fields Used**
- Category
- Return Flag

**Design Principle Applied**
- Easy comparison
- Clear labels
- Consistent color usage

**Mistake Avoided**
- Avoided overly complex charts for simple comparisons.

---

## Dashboard Filters

The dashboard includes interactive filters for:

- Region
- Category
- Customer Segment

These filters allow leadership to quickly analyze specific business segments without modifying the dashboard structure.

---

## Overall Design Justification

The dashboard follows business intelligence best practices by using appropriate chart types, maintaining a consistent layout, minimizing clutter, applying clear labels, and providing interactive filters. The visualizations are designed to help leadership quickly understand business performance and support data-driven decision-making.