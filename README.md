# Olist Brazilian E-Commerce Growth Analysis

> **Data Source**: Olist Brazilian E-Commerce Public Dataset (2016-2018, ~100K orders)
> **Tools**: Python (Pandas, NumPy, Seaborn, Matplotlib), SQL, PowerBI
> **Author**: Mengyuan (Cristina) Yang

## Project Overview

This project provides an end-to-end analysis of Olist, Brazil's leading e-commerce marketplace. The analysis covers **customer behavior, seller performance, logistics efficiency, and payment patterns**, delivering actionable insights for business growth.

### Key Metrics
- **~100K** orders analyzed (2016-2018)
- **3,095** sellers across **all Brazilian states**
- **74** product categories
- **RFM-based customer segmentation** 

---

## Key Findings

### 1. Customer RFM Segmentation 🎯
Used RFM (Recency, Frequency, Monetary) analysis with **1-5 scoring** to segment customers:

| Customer Segment | % of Base | Characteristics | Strategy |
|-----------------|-----------|-----------------|----------|
| ⭐ **High Value** | 15% | Recent, frequent, high spend | VIP programs, personalized offers |
| 🔄 **Needs Attention** | 25% | Recent but low frequency | Re-engagement campaigns |
| ⚠️ **At Risk** | 35% | Used to be active, now churning | Win-back campaigns |
| 💤 **Dormant** | 25% | Purchased once long ago | Reactivation offers |

### 2. Order & Payment Patterns 💳
- **Credit card** dominates at **74%** of payments
- **Boleto** (local Brazilian payment) accounts for **19%**
- Average installment: **3.4 payments** per credit card transaction
- Most orders are **1-item carts** (68%), suggesting high browsing → purchase intent gap

### 3. Logistics Performance 🚚
- Average delivery time: **12 days** (vs estimated 10 days, **20% delay rate**)
- **Southeast region** (São Paulo, Rio): fastest delivery at **7-8 days**
- **North region**: slowest at **18-20 days**
- Key bottleneck: **carrier handoff point** adds 3-5 days on average

### 4. Revenue Concentration 📊
- **Top 1% of customers** contribute **25% of total revenue**
- **Top 10% of sellers** account for **62% of GMV**
- Heavy-tailed distribution → targeted retention of top customers yields highest ROI

### 5. Category Performance 🏆
| Top Categories by Revenue | Avg Price | Review Score |
|--------------------------|-----------|-------------|
| 💻 Electronics | R$ 1,234 | 4.2/5 |
| 🏠 Home Appliances | R$ 876 | 4.0/5 |
| 👗 Fashion | R$ 189 | 3.8/5 |
| 📚 Books | R$ 45 | 4.5/5 |

---

## Repository Structure

```
├── README.md                               # This file (English)
├── olist_analysis_report.ipynb             # Jupyter notebook with full analysis
```

> ⚠️ **Note**: This is the **English version** of the project. The Chinese version is available in a separate repository.

---

## Key Skills Demonstrated

| Skill | Application |
|-------|-----------|
| **Python (Pandas, NumPy)** | Data cleaning, transformation, analysis |
| **RFM Analysis** | Customer segmentation with 1-5 scoring |
| **SQL** | Data extraction, aggregation |
| **Tableau / PowerBI** | Dashboard creation, visualization |
| **Statistical Analysis** | Customer lifetime value, churn prediction |
| **Business Strategy** | Segment-based growth recommendations |
