# Analyze Ecommerce Sales Data Report

## Overview

This project analyzes ecommerce sales data to uncover trends, patterns, and actionable insights. The analysis is based on the provided CSV files:

- `Orders.csv`
- `Details.csv`

## Data Sources

- **Orders.csv**: Contains order-level information such as order ID, date, customer, and total amount.
- **Details.csv**: Contains item-level details for each order, including product, quantity, and price.

### Key Insights (Placeholder)

- Top-selling products and categories
- Sales trends over time (monthly/quarterly/yearly)
- Customer purchasing behavior and segmentation
- Revenue contribution by product, region, or channel
- Identification of peak sales periods and slow seasons
- Average order value and repeat purchase rates

# Insights from Analyze Ecommerce Sales Dashboard

## 📊 Key Metrics Overview

| Metric              | Value       |
| ------------------- | ----------- |
| Total Amount        | ~192K       |
| Total Profit        | 17.37K      |
| Total Quantity      | 2,396 units |
| Average Order Value | 54K         |

---

## 🔍 Deep Insights

### 1. 💳 Payment Mode — COD Dominates

- **COD (46%)** is the most preferred payment method, which is a **risk signal** — cash-heavy businesses face higher return rates and collection challenges.
- Credit Card (42%) is a close second — these customers are likely more reliable and higher-value.
- UPI & Debit Card usage is surprisingly low for an Indian ecommerce brand — there's a **growth opportunity** to incentivize digital payments.

---

### 2. 🗺️ Geography — Maharashtra & Delhi Drive Revenue

- **Maharashtra** leads profit by state, followed by **Delhi**.
- **Madhya Pradesh & Uttar Pradesh** contribute very little — these are **untapped markets** worth targeting with regional campaigns.

---

### 3. 📅 Profit by Month — Inconsistent & Concerning

- **February and May show negative profit** — likely due to heavy discounting or high return rates.
- **August spikes the highest (~4K profit)** — possibly a seasonal sale event.
- Overall profit trend is **very volatile**, suggesting no stable demand pattern yet.

---

### 4. 🛍️ Category — Balanced but Furniture Lags

- Electronics (36%), Clothing (33%), and Furniture (31%) are nearly equal in profit share.
- Furniture being the lowest despite being a high-ticket item suggests **high costs or low margins**.

---

### 5. 🔩 Sub-Category — Printers are the Star

- **Printers dominate** profit by sub-category by a huge margin — this is the **hero product**.
- **Tables** come second, confirming furniture has at least one strong performer.
- **Accessories** contribute the least — consider bundling them with printers to upsell.

---

### 6. 👤 Customer Concentration Risk

- **Harivansh alone (~10K)** contributes nearly **2x** the amount of the next top customers (Madhav, Vrinda, Abhijeet at ~5K each).
- This is a **high dependency risk** — losing one customer significantly impacts revenue.

---

## ✅ Top 3 Recommendations

1. **Reduce COD dependency** — offer discounts on prepaid orders to improve cash flow.
2. **Investigate Feb & May losses** — audit returns, discounts, and logistics costs in those months.
3. **Diversify customer base** — reduce over-reliance on Harivansh by acquiring more mid-tier customers.

## How to Use

1. Open the CSV files in your preferred data analysis tool (Excel, Power BI, Python, etc.).
2. Use the provided data to create visualizations and perform further analysis.
3. Update this README with your findings and insights.

## Next Steps

- Perform exploratory data analysis (EDA) on the datasets.
- Visualize key metrics and trends.
- Document actionable insights in this README.
