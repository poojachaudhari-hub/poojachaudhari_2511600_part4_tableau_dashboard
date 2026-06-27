# Executive Sales Performance Dashboard

## 1. Business Problem Summary

The objective of this project is to develop an executive sales dashboard that enables retail leadership to monitor business performance and make informed decisions. The dashboard provides insights into sales trends, regional performance, product profitability, customer segments, discount impact, shipping performance, and product returns.

---

## 2. Dataset Description

The dataset contains retail sales transaction data with information including:

- Order ID
- Order Date
- Ship Date
- Customer ID
- Customer Segment
- Region
- State
- City
- Category
- Sub-Category
- Product Name
- Sales
- Profit
- Quantity
- Discount
- Delivery Days
- Return Flag
- Campaign Channel

The dataset includes both categorical and numerical variables suitable for business analysis and dashboard development.

---

## 3. Tableau Workbook Description

The Tableau workbook (`executive_dashboard.twbx`) contains an interactive Executive Sales Performance Dashboard designed for business users. It combines KPI cards, multiple visualizations, and interactive filters to support data-driven decision-making.

---

## 4. Calculated Fields Created

The following calculated fields were created:

- **Profit Margin** = Profit / Sales
- **Cost** = Sales - Profit
- **Average Order Value** = Sales / COUNT(Order ID)
- **Return Rate** = SUM(Return Flag) / COUNT(Order ID)
- **Shipping Delay Bucket** = Categorizes delivery days into business-friendly groups (Fast, Medium, Slow)

---

## 5. Dashboard Components

The dashboard includes:

- KPI – Total Sales
- KPI – Total Profit
- KPI – Profit Margin
- Sales Trend View
- Regional Performance View
- Category Profitability View
- Customer Segment View
- Discount vs Profit View
- Return Analysis View

---

## 6. Filters and Interactions Used

Interactive filters included:

- Region
- Category
- Customer Segment

These filters update all dashboard visualizations, allowing users to analyze specific business segments.

---

## 7. Key Business Insights

- Sales fluctuate throughout the year.
- Regional performance varies significantly.
- Some product categories generate higher profits than others.
- Customer segments contribute differently to sales.
- Higher discounts do not always increase profitability.
- Shipping performance affects customer satisfaction.
- Return rates differ across product categories.
- Interactive filtering helps identify business opportunities quickly.

---

## 8. Dashboard Story Summary

The dashboard provides a complete view of business performance by combining KPIs, sales trends, regional comparisons, customer insights, profitability analysis, and return analysis. It helps leadership identify strengths, weaknesses, risks, and opportunities while supporting informed business decisions.

---

## 9. Assumptions and Limitations

### Assumptions

- The dataset is accurate and complete.
- Sales and profit values are correctly recorded.
- Return Flag correctly identifies returned orders.
- Delivery Days accurately represent shipping performance.

### Limitations

- The dashboard analyzes historical data only.
- External business factors are not included.
- The dashboard identifies trends but does not explain root causes.
- Forecasting and predictive analytics are outside the scope of this project.

---

## 10. Screenshots Included

The project includes the following screenshots:

- full_dashboard.png
- sales_trend_view.png
- regional_performance_view.png
- category_profitability_view.png
- filter_interaction_view.png

---

## Project Structure

```
part4_tableau_dashboard/
│
├── data/
│   └── dashboard_sales_data.xlsx
│
├── tableau/
│   └── executive_dashboard.twbx
│
├── outputs/
│   ├── business_insights.md
│   ├── dashboard_story.md
│   └── chart_selection_justification.md
│
├── screenshots/
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
│
└── README.md
```

## Conclusion

This Executive Sales Performance Dashboard enables leadership to monitor key business metrics, evaluate sales performance, identify profitable business areas, understand customer behavior, and support strategic decision-making through interactive visualizations and filters.