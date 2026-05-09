# 🛍️ Customer Segmentation Analysis
**Marketing Analytics Project — StyleIn**

`Python` `KMeans Clustering` `Tableau` `Pandas` `Scikit-learn`

---

## 📌 Project Overview

StyleIn's marketing campaigns treat 400,000+ customers as one.
This analysis examines 3,900 transactions to find out who those customers actually are — and which two segments have been chronically underserved by a strategy that was never built for them.

The result: a **Rp 2.83 billion campaign gap**, traced directly back to campaign design — not customer behavior.

Two targeted interventions are proposed to close that gap within **3 months**, monitored live via a Tableau dashboard.

---

## ❓ Problem Statement

StyleIn applies identical campaigns across all customer segments — regardless of purchase behavior, spending patterns, or price sensitivity. Two segments are consistently underperforming on revenue as a direct result.

The fix isn't complicated. It requires knowing who those segments are and building programs around how they actually shop.

---

## 🎯 SMART Objective

To fix the campaign gap for **Frugal Retirees** and **Fresh Graduates** by lifting AOV by **Rp 160K** and **Rp 80K** respectively — recovering **Rp 2.83B** in annual revenue within **3 months**, tracked live via Tableau.

| | |
|---|---|
| **S — Specific** | Lift AOV for Frugal Retirees (+Rp 160K) and basket size for Fresh Graduates (+Rp 80K) per purchase |
| **M — Measurable** | Rp 2.83B projected revenue recovery, monitored via Tableau dashboard |
| **A — Achievable** | Two targeted programs rolled out in phases, grounded in actual segment behavior |
| **R — Relevant** | Directly addresses campaign design failure across two underperforming segments |
| **T — Time-bound** | 3 months from implementation |

---

## 🔍 Key Findings

| # | Finding | Impact |
|---|---|---|
| 1 | **Five distinct segments identified via KMeans clustering** — each with a different spending profile, purchase frequency, and response to promotions | Two of them are consistently underperforming on revenue |
| 2 | **Frugal Retirees & Fresh Graduates sit at the bottom of the revenue table** — not because they're low-value customers, but because the campaigns they've been receiving weren't built for them | Rp 2.83B campaign gap confirmed |
| 3 | **57% of StyleIn's revenue comes from transactions without any discount** — the current strategy is spending promotional budget on a tool the data shows isn't necessary for the majority of transactions | Generic discounts are the wrong tool for the wrong segments |
| 4 | **Frugal Retirees: Rp 704K AOV vs Rp 956K segment average** — gap of Rp 252K per purchase, 11,441 purchases/year | +Rp 1.82B annual revenue if gap is closed |
| 5 | **Fresh Graduates: Rp 720K AOV vs Rp 956K segment average** — gap of Rp 236K per purchase, 12,787 purchases/year | +Rp 1.01B annual revenue if gap is closed |

---

## 💡 Recommendations

### 1. Frugal Retirees — Bundle Strategy

Frugal Retirees have been receiving the same broad discount campaigns as every other segment. Discounts don't move them — 57% of StyleIn's revenue comes from transactions without one. What's missing isn't a lower price. It's a structured reason to add more to the basket per visit.

**Rec 1 — Bundle Strategy**
Design curated product bundles specifically for Retirees — *"Complete Outfit Bundle: Top + Bottom + Accessory"* priced at a slight discount vs individual items. The incentive isn't a price cut. It's a structured reason to buy more in one visit.
> Tool: Bundle pricing framework + minimum purchase threshold

**Rec 2 — Spend-Based Rewards**
Replace broad discounts with AOV-triggered incentives: *"Spend Rp 800K, get free shipping + exclusive member gift."* The campaign earns its cost only when the customer crosses the AOV threshold — not before.
> Tool: Tiered loyalty reward system per segment

---

### 2. Fresh Graduates — Loyalty Program

Fresh Graduates are StyleIn's most frequent buyers — yet they've been treated like every other segment. What they need isn't a price cut. It's a program that rewards how often they already show up.

**Rec 1 — Loyalty & Points Program**
Build a points-based loyalty program around how Fresh Graduates already behave — *"Earn 1 point per Rp 10K spent, redeem for exclusive discounts or early access to new arrivals."* The campaign rewards frequency and converts it into higher spend per visit.
> Tool: Gamified loyalty program with milestone rewards

**Rec 2 — Entry-Level Bundle**
Introduce starter bundles designed for their spending range — *"Student Bundle: 2 Tops + 1 Bottom, save 15%."* Low entry price, higher basket size per transaction. The bundle does the AOV work — not the discount.
> Tool: Segment-specific bundle catalog

---

## 💰 Business Impact

| Segment | Customers | Current AOV | Target AOV | Gap/Purchase | Annual Revenue Recovery |
|---|---|---|---|---|---|
| Frugal Retirees | 680 | Rp 704K | Rp 864K | +Rp 160K | **+Rp 1.82B** |
| Fresh Graduates | 673 | Rp 720K | Rp 800K | +Rp 80K | **+Rp 1.01B** |
| **Total** | **1,353** | | | | **+Rp 2.83B/year** |

> Calculated at Rp 16,000/USD. Conservative estimate based on Q4 2024 sample of 3,900 transaction records. Actual gap may be larger across full customer base.

---

## 🛠️ Tools & Methodology

| Stage | Tool | Activity |
|---|---|---|
| Data Preparation | Python (pandas, numpy) | Cleaning, standardization, feature engineering |
| Clustering | Python (scikit-learn) | KMeans clustering, Elbow Method for K selection |
| Analysis | Python (matplotlib, seaborn) | EDA, spending behavior, discount sensitivity |
| Dashboard | Tableau Public | Live AOV monitoring dashboard for target segments |

---

## 📊 Analysis Deep Dive

### Segment Profiles

| Segment | Customers | AOV | Revenue Share | Campaign Fit |
|---|---|---|---|---|
| Frugal Millennials | 870 | Rp 1,351K | 31.51% | ✅ Adequate |
| Wealthy Executives | 852 | Rp 943K | 21.55% | ✅ Adequate |
| Affluent Seniors | 825 | Rp 954K | 21.10% | ✅ Adequate |
| Frugal Retirees | 680 | Rp 704K | 12.85% | ❌ Mismatched |
| Fresh Graduates | 673 | Rp 720K | 12.99% | ❌ Mismatched |

### Discount Sensitivity Insight

57% of StyleIn's revenue — **Rp 2.14B** — comes from transactions with **no discount applied**.

The current campaign strategy is spending promotional budget on a tool that the data shows isn't necessary for the majority of transactions. For Frugal Retirees and Fresh Graduates specifically, the problem isn't that they need a bigger discount. It's that they've never been given a campaign designed around what they actually respond to.

> Same tool. Wrong segments. That's the campaign gap.

### KMeans Clustering — Technical Notes

- **Features used:** Age, Purchase Amount (USD), Previous Purchases, Discount Applied
- **Preprocessing:** StandardScaler applied to normalize feature ranges
- **K selection:** Elbow Method — inertia flattens at K=5, confirming optimal cluster count
- **Segment labeling:** Based on behavioral profile interpretation post-clustering

```python
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

features = ['Age', 'Purchase Amount (USD)', 'Previous Purchases', 'Discount Applied']
X = df[features]
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

kmeans = KMeans(n_clusters=5, random_state=42, n_init=10)
df['Cluster'] = kmeans.fit_predict(X_scaled)
```

---

## 📊 Dashboard

**StyleIn Customer Segmentation — Monitoring Dashboard**
*Tracking AOV recovery for underperforming segments | Frugal Retirees & Fresh Graduates*

🔗 [View Live Dashboard on Tableau Public](https://public.tableau.com/views/StyleInCustomerSegmentationMonitoringDashboard/StyleInMonitoringDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

**Dashboard Features:**
- 4 KPI Cards: Total Revenue (Rp 3.73B), Campaign Gap (Rp 2.83B), Avg AOV (Rp 956K), Total Customers (3,900)
- AOV Current vs Target — bar chart with target dots for Frugal Retirees & Fresh Graduates
- Revenue Distribution per Segment — showing underperformance of target segments
- Purchase Frequency per Segment — context for why AOV uplift has outsized impact
- Revenue Opportunity Summary Table — segment-level breakdown of campaign gap
- Interactive filters: Customer Segment + Gender

> Dashboard goal: monitor AOV progress for Frugal Retirees and Fresh Graduates toward Rp 2.83B revenue recovery — not a general overview, but a targeted instrument for measuring whether the campaign fix is working.

---

## 🎯 3-Month Implementation Roadmap

### Month 1 — Implement
- Launch bundle strategy for Frugal Retirees
- Roll out points-based loyalty program for Fresh Graduates
- Activate segment-specific campaign targeting — replacing broad discount campaigns for both segments

### Month 2 — Monitor
- Track AOV progress for both segments via Tableau dashboard
- Run A/B tests on campaign variants to optimize conversion
- Identify early signals of whether the campaign fix is producing the expected behavioral shift

### Month 3 — Evaluate & Report
- Measure AOV uplift vs target — Retirees Rp 864K, Fresh Graduates Rp 800K
- Adjust campaign mechanics if progress is below trajectory
- Report revenue recovery to stakeholders with data from the monitoring dashboard

---

## 📁 Dataset

- **Source:** [Kaggle — Customer Shopping Trends Dataset](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset)
- **Records:** 3,900 transactions
- **Key Variables:** Age, Gender, Purchase Amount (USD), Item Purchased, Category, Season, Subscription Status, Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases

> Used as a representative sample of StyleIn's Q4 2024 customer transaction data for portfolio purposes.

---

## 🔗 Resources

| Resource | Link |
|---|---|
| 📓 Google Colab Notebook | [View Analysis](https://colab.research.google.com/drive/1D5RzbUxHE_myJUwfd6HyMYY3-1n-91Ph?usp=sharing) |
| 📊 Tableau Dashboard | [View Dashboard](https://public.tableau.com/views/StyleInCustomerSegmentationMonitoringDashboard/StyleInMonitoringDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) |
| 📁 Dataset | [Kaggle](https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset) |

---

## 🔗 Connect

**Deleonard Simanjorang**
Data Analyst | People & Marketing Analytics

📧 deleonard20@gmail.com
💼 [LinkedIn](https://www.linkedin.com/in/deleonard-simanjorang)
📱 WhatsApp: +62 812 4154 4992

---

> ⭐ If you found this analysis helpful, please consider starring this repository!
