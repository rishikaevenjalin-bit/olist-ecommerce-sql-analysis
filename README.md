# 🛒 Olist E-Commerce Business Analysis (SQL / BigQuery)

![SQL](https://img.shields.io/badge/SQL-Standard%20SQL-336791)
![BigQuery](https://img.shields.io/badge/Google%20BigQuery-669DF6?logo=googlebigquery&logoColor=white)
![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?logo=kaggle&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?logo=googlesheets&logoColor=white)

A SQL-driven analysis of **~100K orders** from **Olist**, a Brazilian e-commerce marketplace, covering revenue trends, product performance, delivery operations, payment behaviour and seller quality. Built to demonstrate real-world data analyst SQL skills on a multi-table relational dataset.

> 💰 All monetary values are in **Brazilian reais (R$)**. Revenue refers to **item revenue** (product price), excluding freight.

---

## 💼 Business Context

Olist connects small and medium sellers across Brazil to major online marketplaces and handles the logistics in between. This analysis treats Olist as a client asking:

> **"How is the business doing, what's driving it, and where should we focus operationally?"**

---

## 📊 Key Findings at a Glance

| # | Area | Finding |
|---|---|---|
| 1 | 📈 Revenue | Steady growth through 2017, peaking at **~R$988K in November 2017** (Black Friday) |
| 2 | 🏷️ Categories | **health_beauty** leads (R$1.23M), but **watches_gifts** earns nearly as much from half the orders |
| 3 | 🚚 Delivery | Late orders (~8%) average **2.57★** vs **4.29★** on time, a **1.7-star gap** |
| 4 | 💳 Payments | Credit card dominates (**73.9%**) with an average of **3.5 instalments** |
| 5 | 🗺️ Geography | **Alagoas** has the highest late rate (**23.9%**); **Rio de Janeiro** has the most late orders (**1,664**) |
| 6 | 🏪 Sellers | One top-10 seller (967 orders) averages just **3.35★** vs 3.8–4.4★ for peers |

---

## 🔍 Findings in Detail

### 1. Revenue Trend
Monthly revenue grew steadily through 2017, peaking sharply in **November 2017 (~R$988K)**, consistent with Black Friday seasonality. 2018 plateaued at around **R$800K–R$980K per month** before the right-censoring cutoff.

### 2. Category Performance: Value vs Volume
**health_beauty** leads total revenue (**R$1.23M**), but category strategies differ sharply. **watches_gifts** earns nearly as much (**R$1.17M**) from **half the order volume** of bed_bath_table, because its average item price is much higher (**~R$199 vs ~R$93**). These two categories call for different inventory and marketing approaches.

### 3. Delivery Performance vs Satisfaction
Late deliveries (**~8% of delivered orders**) average a **2.57-star** review, compared with **4.29 stars** for on-time or early orders, a **1.7-star gap**. Delivery reliability is one of the strongest single levers on customer satisfaction in this dataset.

### 4. Payment Behaviour
Credit card dominates (**73.9% of payments**), with an average of **3.5 instalments** per purchase, which reflects Brazil's common instalment-based retail culture. **Boleto** (a pay-in-full bank slip) is second at **19%**.

### 5. Geographic Delivery Risk
Late-delivery rates vary sharply by state. **Alagoas (AL)** has the highest rate at **23.9%**, nearly **3× the national average**. **Rio de Janeiro (RJ)** has a lower rate (**13.5%**) but produces the **most late orders in absolute terms (1,664)** because of its high order volume, which makes it the highest-impact state for logistics investment.

### 6. Seller Performance
Among the top 10 sellers by revenue (mostly based in São Paulo), one high-volume seller (**967 orders, ~R$186K revenue**) stands out with a low average review score of **3.35**, versus **3.8–4.4** for peers. That makes it a candidate for a fulfilment and quality audit despite strong sales.

---

## 💡 Recommendations

1. **Fix delivery in Rio de Janeiro first** for the largest *absolute* reduction in late orders, and in **Alagoas** for the largest *proportional* improvement.
2. **Audit high-revenue, low-review sellers individually.** Revenue alone is a misleading quality signal.
3. **Run separate category strategies:** premium, low-volume categories (watches_gifts) and high-volume, lower-price categories (bed_bath_table) need different approaches.

---

## 🧰 SQL Techniques Used

| Technique | Where |
|---|---|
| **Reusable view** joining 4 tables | `00_setup_view.sql` (`orders_clean`) |
| **Multi-table JOINs** (INNER and LEFT) | All analysis queries |
| **Date functions** (`EXTRACT`) for time series | `01_revenue_trend.sql` |
| **Aggregation** with `GROUP BY` / `HAVING` | `02`, `05`, `06` |
| **Conditional logic** (`CASE WHEN`) to classify late vs on-time orders | `03`, `05` |
| **Window function** (`SUM(COUNT(*)) OVER ()`) for percentage of total | `04_payment_methods.sql` |
| **Rate vs volume analysis** to separate late *rate* from late *count* | `05_late_delivery_by_state.sql` |

---

## 🗄️ Dataset

**9 relational tables** (~100K orders, 2016–2018): `orders`, `order_items`, `order_payments`, `order_reviews`, `customers`, `sellers`, `products`, `geolocation` and `category_translation`. The `orders` table is the hub connecting customers, items, payments and reviews.

### Data quirks I identified
- **`customer_id` is order-specific, not person-specific.** The true customer count uses `customer_unique_id`: 99,441 order-level IDs map to only **96,096 real people**, and **[X] customers (~[X]%)** placed more than one order.
- **Right-censored final months:** orders from Sep–Oct 2018 hadn't completed delivery when the data was extracted, so that window is incomplete and excluded from trend conclusions.
- **Broken CSV parsing:** `order_reviews.csv` contained free-text reviews with embedded line breaks. I fixed this by enabling *quoted newlines* on ingestion, with **zero data loss** (99,224 reviews loaded, matching the full dataset).

### Data cleaning performed
- Verified **no duplicate orders** (row count = distinct `order_id` count)
- Treated **NULL delivery dates** as expected for cancelled or in-transit orders, not as missing data to "fix"
- Built the `orders_clean` view to avoid repeating 4-table joins in every query

---

## 🚀 How to Reproduce

1. Download the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle
2. Load each CSV into a BigQuery dataset (the free sandbox tier works, no billing needed). Enable **"Allow quoted newlines"** for `order_reviews.csv`
3. Replace `olist-portfolio-project-506116.olist_ecommerce` in the queries with your own `project.dataset`
4. Run `queries/00_setup_view.sql` first, then the remaining queries in order

---

## 📁 Repo Structure

```
├── README.md
└── queries/
    ├── 00_setup_view.sql
    ├── 01_revenue_trend.sql
    ├── 02_category_performance.sql
    ├── 03_delivery_vs_satisfaction.sql
    ├── 04_payment_methods.sql
    ├── 05_late_delivery_by_state.sql
    └── 06_seller_performance.sql
```

---

## ⚠️ Limitations

- Sep–Oct 2018 is excluded because of right-censoring of delivery status
- Revenue reflects item prices only and excludes freight
- In the seller analysis, orders with more than one review can be counted more than once, which slightly inflates revenue for those sellers
- The data reflects a single marketplace in Brazil, so findings may not generalise to other markets

---

## 👩‍💻 Author

**Rishika Evenjalin Silva**, final-year BSc (Hons) Data Science, London Metropolitan University

🌐 [Portfolio](https://rishikasilva.vercel.app) · 💼 [LinkedIn](https://www.linkedin.com/in/rishika-evenjalin-silva-9352ab320/) · 💻 [GitHub](https://github.com/rishikaevenjalin-bit)
