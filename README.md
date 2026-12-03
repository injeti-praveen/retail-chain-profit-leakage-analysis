<div align="center">

# 🛒 Retail Chain Profit Leakage Analysis

**Where does a 50-store retail chain lose money, and how much can be recovered?**

![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)

</div>

---

## 📌 Overview

Sales look healthy, but the chain keeps only **7.4 paise of every rupee of sales as profit**. This project analyses **71,317 delivered orders across 50 stores in 10 cities (1 Jan – 30 Jun 2025)** to find where money leaks through discounts, refunds, cancelled orders and stockouts, and sizes the opportunity from fixing it.

All amounts are in Indian rupees (Rs). Insights come from Power BI and Tableau dashboards built on cleaned data in SQL Server.

## 💰 Headline Numbers

| Net sales | Gross profit | Net profit | Profit leakage | Refunds paid | Orders losing money |
|---|---|---|---|---|---|
| **Rs 22.00M** | **Rs 3.04M** (13.8%) | **Rs 1.64M** (7.4%) | **Rs 6.62M** (30% of sales) | **Rs 1.40M** (46% of gross profit) | **28%** (20,134 order lines) |

Leakage is about **four times** the profit that remains.

## 🕳️ Where the Money Leaks (Rs 6.62M)

| Source | Amount | Share |
|---|---|---|
| Discounts given | Rs 3.52M | 53.2% |
| Cancelled orders (lost sales) | Rs 1.62M | 24.4% |
| Refunds on returns | Rs 1.40M | 21.2% |
| Stockouts (estimated) | Rs 0.08M | 1.2% |

## 🔍 Key Findings

1. **Discounts are the biggest leak.** The 19,681 orders (27.6%) with more than 20% discount lose **Rs 1.08M** of net profit, while orders with 10% discount or less earn Rs 2.27M.
2. **Refunds eat 46% of gross profit.** Rs 1.40M refunded on 3,917 approved returns (5.5% return rate). Quality Issue and Damaged items are 44% of refund value.
3. **Cancellations cost Rs 1.62M** of sales: 5,382 orders (7.0%), an order fill rate of 92.9%.
4. **Margin is weakest in Snacks (6.1%), Hyderabad (6.5%) and three stores:** HYD-04 (3.3%), PUN-05 (4.9%), HYD-03 (5.0%). June margin fell to 6.7% from 7.4–7.8%.
5. **Vendors are late 30% of the time.** Worst: VEND0026 (38.4%), VEND0018 (36.9%), VEND0056 (36.2%).
6. **Promotions add little:** 7.7% margin with a promotion vs 7.3% without (+0.4 points).
7. **Worst products:** the 10 worst lose Rs 62,824 together; the worst is SKU00793 (UrbanLeaf Rice Combo, Rs -10,856).

<!-- Add your screenshots to an /images folder, then these will display -->
![Power BI Overview](images/powerbi_overview.png)
![Tableau Dashboard](images/tableau_dashboard.png)

## ✅ Recommended Actions

| # | Action | Evidence | Est. gain |
|---|---|---|---|
| 1 | Cap discounts at 20%; manager approval above that | 19,681 orders above 20% lose Rs 1.08M | Rs 0.48M |
| 2 | Cut Quality Issue and Damaged returns by 20% | These two reasons cost Rs 0.62M | Rs 0.12M |
| 3 | Re-price or delist the 10 worst products | They lose Rs 62,824 | Rs 0.06M |
| 4 | Fix pricing and costs in HYD-04, PUN-05, HYD-03 | Margins 3.3% to 5.0% vs 7.4% chain | Rs 0.04M |
| 5 | Penalise or replace late vendors; set delivery targets | 30% of deliveries late | Not quantified |
| 6 | Reduce cancellations and review promotions | 7.0% cancelled; promos add 0.4 pt | Not quantified |
| | **Total quantified potential** | About 43% more than current net profit | **Rs 0.70M** |

*Estimates cover the same 6-month period and assume sales volume does not fall. They show the size of the opportunity, not a guaranteed result.*

## 📐 Definitions

- **Net sales** = quantity × selling price − discount
- **Gross profit** = net sales − product cost
- **Net profit** = gross profit − approved refunds
- **Profit leakage** = discounts + approved refunds + sales of cancelled orders + estimated stockout loss (sources of lost money, not a deduction from net profit)

## 🧹 Data Notes

Period 1 Jan – 30 Jun 2025 after cleaning. **1,600 duplicate orders**, invalid dates, negative quantities and unmatched records were removed. Stockout loss is an estimate from sampled inventory records. The promotion effect compares margins only and does not measure extra sales volume.

## 📁 Repository Structure

```
retail-profit-leakage-analysis/
├── sql/                          (cleaning, validation and view scripts)
├── powerbi/                      (.pbix report)
├── tableau/                      (Tableau Public workbook link)
├── images/                       (dashboard screenshots)
├── Executive_Summary.pdf
└── README.md
```

## 👤 Author

**Praveen Kumar Injeti** · [LinkedIn](https://www.linkedin.com/in/injeti-praveen-3731bb2b2) · [GitHub](https://github.com/injeti-praveen) · praveeninjeti927@gmail.com
