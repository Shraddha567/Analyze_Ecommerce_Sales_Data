# 🛒 Ecommerce Sales Analysis Dashboard
An end-to-end sales analysis project exploring ecommerce order data to uncover revenue trends, customer behavior, product performance, and regional insights — visualized through an interactive dashboard.

---

## 🖼️ Dashboard Preview

![Ecommerce Sales Dashboard](dashboard_preview.png)

---

## 📌 Project Overview

This project analyzes ecommerce sales data across two datasets to answer critical business questions:

- Which products and categories drive the most profit?
- Which months are profitable vs. loss-making — and why?
- Where are the biggest geographic revenue opportunities?
- What payment behaviors signal risk or growth?
- Which customers contribute disproportionately to revenue?

---

## 📂 Dataset

| File | Description |
|---|---|
| `Orders.csv` | Order-level data — Order ID, date, customer name, region, total amount |
| `Details.csv` | Item-level data — product, category, sub-category, quantity, price, profit |

---

## 📊 Key Metrics

| Metric | Value |
|---|---|
| 💰 Total Revenue | ~₹192K |
| 📈 Total Profit | ₹17.37K |
| 📦 Total Quantity Sold | 2,396 units |
| 🧾 Average Order Value | ₹54K |

---

## 🔍 Key Insights

### 1. 💳 Payment Mode — COD Dominates
- **COD (46%)** is the most preferred payment method — a risk signal, as cash-heavy businesses face higher return rates and collection challenges
- **Credit Card (42%)** is a close second — these customers tend to be more reliable and higher-value
- **UPI & Debit Card** usage is surprisingly low — a growth opportunity to incentivize digital payments

### 2. 🗺️ Geography — Maharashtra & Delhi Drive Revenue
- **Maharashtra leads profit by state**, followed by Delhi
- **Madhya Pradesh & Uttar Pradesh** contribute very little — untapped markets worth targeting with regional campaigns

### 3. 📅 Profit by Month — Volatile & Inconsistent
- **February and May show negative profit** — likely due to heavy discounting or high return rates
- **August spikes highest (~₹4K profit)** — possibly a seasonal sale event
- Overall trend is volatile, suggesting no stable demand pattern established yet

### 4. 🛍️ Category — Balanced but Furniture Lags
- **Electronics (36%), Clothing (33%), Furniture (31%)** are nearly equal in profit share
- Furniture being lowest despite being a high-ticket item suggests high costs or thin margins

### 5. 🔩 Sub-Category — Printers are the Star
- **Printers dominate profit** by sub-category by a significant margin — the hero product
- **Tables** come second, confirming furniture has at least one strong performer
- **Accessories contribute the least** — consider bundling with printers to upsell

### 6. 👤 Customer Concentration Risk
- **Harivansh alone (~₹10K)** contributes nearly 2x the revenue of the next top customers (Madhav, Vrinda, Abhijeet at ~₹5K each)
- High dependency risk — losing one customer significantly impacts total revenue

---

## 🎯 Business Impact & Recommendations

- **Reduce COD dependency** — offer discounts on prepaid orders to improve cash flow and reduce return rates
- **Investigate Feb & May losses** — audit returns, discount strategies, and logistics costs in those months
- **Diversify customer base** — reduce over-reliance on top customer by acquiring more mid-tier buyers
- **Target untapped regions** — run regional campaigns in MP & UP to grow geographic revenue spread
- **Bundle low-margin accessories** with best-selling printers to increase average order value

---

## 🗂️ Project Structure

```
Ecommerce-Sales-Analysis/
│
├── Orders.csv                # Order-level dataset
├── Details.csv               # Item-level dataset
├── Ecommerce Dashboard.pbix  # Power BI report file
├── dashboard_preview.png     # Dashboard screenshot
└── README.md                 # Project documentation
```

---

## 🚀 How to Run

1. **Download** Power BI Desktop (free) from [microsoft.com/powerbi](https://powerbi.microsoft.com/desktop/)
2. **Clone this repository:**
   ```bash
   git clone https://github.com/Shraddha567/Ecommerce-Sales-Analysis
   ```
3. **Open** the `.pbix` file in Power BI Desktop
4. Re-link data sources to `Orders.csv` and `Details.csv` if prompted
5. **Explore** the dashboard using slicers and filters

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Interactive dashboard & visualizations |
| DAX | Calculated measures (Total Profit, AOV, etc.) |
| Power Query | Data cleaning & joining Orders + Details |
| CSV / Excel | Source data format |

---

## 📜 License

This project is for educational and portfolio purposes only.

---

## 🙋‍♀️ About Me

**Shraddha Maheshwari** — Aspiring Data Analyst passionate about turning raw data into actionable business insights.

