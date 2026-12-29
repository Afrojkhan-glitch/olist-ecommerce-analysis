# Olist Brazilian E-Commerce Analysis & Tableau Dashboards

An end-to-end analysis of **99,441 orders** from Olist, a Brazilian online marketplace (2016–2018). The project cleans and joins 9 tables in Python, then answers business questions about sales, delivery performance and customer reviews in two Tableau dashboards.

**Tools:** Python, Pandas, NumPy, Tableau Public

**Live dashboards:**
- [Dashboard 1: Executive Overview](https://public.tableau.com/app/profile/afroj.khan/viz/OlistE-CommercePerformanceOperationsDashboard/Dashboard1)
- [Dashboard 2: Operations & Category Deep Dive](https://public.tableau.com/app/profile/afroj.khan/viz/OlistE-CommercePerformanceOperationsDashboard/Dashboard2)

![Dashboard 1](assets/Olist-Analysis-Dashboard1.png)
![Dashboard 2](assets/Olist-Analysis-Dashboard2.png)

---

## Business Questions

1. How much does the marketplace sell, and where?
2. How reliable is delivery, and which regions are slow?
3. Does late delivery hurt customer reviews?
4. Which categories earn the most, and which carry high shipping costs?

## Key Findings

All money values are in Brazilian reais (R$).

| # | Finding |
|---|---------|
| 1 | **97% of orders are delivered** (96,478 of 99,441). Only 1.2% are canceled or unavailable (625 + 609). |
| 2 | **Item sales are R$13.6M**, and customers pay another **R$2.25M in freight**, about 17% on top of the item price. |
| 3 | **Sales are concentrated.** São Paulo (SP) brings about 38% of revenue. SP, Rio de Janeiro (RJ) and Minas Gerais (MG) together bring about 63%. |
| 4 | **About 92% of delivered orders arrive on time** (91.89%). 7,827 of 96,476 delivered orders arrive after the estimated date. |
| 5 | **Late delivery hurts reviews badly.** Late orders average **2.57 stars** vs **4.29 stars** for on-time orders. Customers who give 1 star waited about 21 days on average, vs about 11 days for 5 stars. |
| 6 | **Delivery quality depends on region.** SP is fast (8.8 days, 94.1% on time). Alagoas (AL) takes 24.5 days with 76.1% on time, and Maranhão (MA) 21.6 days with 80.3%. RJ, the second-largest market, is only 86.5% on time. |
| 7 | **Top categories by revenue:** health_beauty (R$1.26M), watches_gifts (R$1.21M), bed_bath_table (R$1.04M). watches_gifts earns almost as much as health_beauty with 38% fewer items sold, because its average price is higher (R$201 vs R$130). |
| 8 | **Freight is a heavy burden for bulky goods.** Freight is 19% of the price for furniture_decor and housewares, but only 8% for watches_gifts. |
| 9 | **Reviews are mostly positive.** 58% of reviews are 5 stars, and 11.5% are 1 star. |

## Dataset

Source: *Brazilian E-Commerce Public Dataset by Olist* (Kaggle). The data covers September 2016 to October 2018, and the first and last months have very few orders.

| File (`dataset/`) | Contents |
|------|----------|
| `olist_orders_dataset.csv` | Order status and delivery timestamps |
| `olist_order_items_dataset.csv` | Products, sellers, price and freight per item |
| `olist_order_payments_dataset.csv` | Payment type and value |
| `olist_order_reviews_dataset.csv` | Review scores and comments |
| `olist_customers_dataset.csv` | Customer city and state |
| `olist_sellers_dataset.csv` | Seller city and state |
| `olist_products_dataset.csv` | Category, size and weight |
| `olist_geolocation_dataset.csv` | Zip code coordinates (58 MB) |
| `product_category_name_translation.csv` | Portuguese to English category names |

## Method

1. **Checked each table:** row counts, data types, missing values and duplicates.
2. **Cleaned the data:** filled missing categories with "Unknown", filled missing product sizes with the median, turned timestamps into dates, and averaged the 1,000,163 geolocation rows into one point per zip code.
3. **Created delivery features:** `delivery_days` and `is_on_time` (delivered on or before the estimated date).
4. **Kept the latest review** for each order, and added total payment value and payment methods per order.
5. **Joined everything** into one table with one row per order item (113,425 rows).
6. **Analyzed at order level.** Delivery and review metrics use one row per order, so orders with many items are not counted many times.
7. **Built two Tableau dashboards** on the cleaned table.

## Limitations

- **Late means after the estimated date**, not after a fixed number of days.
- **Not causal.** Late orders have lower reviews, but other problems can also cause low scores.
- **Small seller groups.** The states AM, MA and PA each have only 1 seller. Their high delay rates in Dashboard 2 (for example AM at 67%) show one seller, not a whole state.
- **Thin data at the edges.** September and October 2018 have only 20 orders.
- **Revenue is item price** and does not include freight.

## Repository Structure

```text
olist-ecommerce-analysis/
├── assets/                                    # Dashboard screenshots
├── dataset/                                   # 9 source CSV files
├── tableau/
│   └── Olist E-Commerce Performance & Operations Dashboard.twbx
├── olist_ecommerce_analysis.ipynb             # Cleaning and analysis
├── .gitignore
├── LICENSE
└── README.md
```

## How to Run

```bash
pip install pandas numpy jupyter
jupyter notebook olist_ecommerce_analysis.ipynb
```

Start Jupyter from the main repository folder. The notebook reads the files in `dataset/` and creates `olist_merged_clean.csv`, the cleaned table used for the Tableau dashboards.

## Author

**Afroj Ahmad Khan**, aspiring Data Analyst
GitHub: [Afrojkhan-glitch](https://github.com/Afrojkhan-glitch) · Email: afrojah00@gmail.com
