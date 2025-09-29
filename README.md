# Billing and Margin Analysis

## 📌 Project Overview

Telecom service providers rely on accurate billing and vendor cost reconciliation to maintain profitability. This project analyzes **VOXI billing data** across multiple months to calculate revenues, vendor costs, and gross margins while identifying optimization opportunities.

---

## 🎯 Business Problem

* Clients are billed per minute, while vendors charge in increments (e.g., 30s/60s).
* Misaligned billing models and complex rate structures make it difficult to accurately track **gross margin %**.
* Leadership requires insights into **profitability by client, country, carrier, and number type**.

---

## 🛠️ Methodology

* **Data Preparation:**
  Consolidated billing data from multiple tabs (Jan–Mar billing, Client Rates, Vendor Rates).
* **Data Cleaning & Transformation:**
  Used **Excel Power Query** for ETL. Faced memory issues (freezes, full local memory), which required persistence and step-by-step optimization.
* **Metrics Calculated:**

  * Total Billing (Revenue)
  * Vendor Cost
  * Gross Margin ($ and %)
  * Profitability by Client, Country, Carrier, and Number Type

---

## 🔑 Key Insights

* The **highest client gross margin** reached **98.25%**.
* Scenario modeling showed that achieving a **45% gross margin target** requires:

  * Decreasing **mobile rates** by 11.5%.
  * Decreasing **landline rates** by 5.2%.
* Margin distribution varied significantly by **client, country, and vendor**.
* Large datasets caused **Power Query performance bottlenecks**, highlighting the need for efficient ETL pipelines.

---

## 📊 Conclusion & Recommendations

* Portfolio profitability is strong, but optimization is possible through **rate adjustments**.
* Recommendations:

  * Review **vendor contracts** to align increments and reduce cost leakages.
  * Simulate **client rate changes** to meet gross margin targets.
  * Invest in **scalable ETL tools (SQL/Python)** for faster processing of high-volume billing data.
* Key takeaway: **Patience and persistence are critical** in solving complex data problems.

---

## 📂 Project Structure

```
Billing-Margin-Analysis/
│
├── data/                   # Raw billing, client, and vendor data
├── transformations/        # Power Query ETL and Excel models
├── analysis/               # KPI calculations, scenario modeling
├── reports/                # Final dashboards and insights
├── README.md               # Project documentation (this file)
```

---

## 🚀 Impact

This project demonstrates how billing reconciliation and margin optimization can:

* Improve **gross margin visibility**.
* Support **strategic rate adjustments**.
* Strengthen **decision-making** for telecom profitability.

---

## 👨‍💻 Author

**Bernard Kamau**
*Data Analyst*
📧 [bkamau89@gmail.com](mailto:bkamau89@gmail.com)

