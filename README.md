# 🛒 Olist Brazilian E-Commerce Analysis & Tableau Dashboards

An end-to-end data analysis and business intelligence project on the **Olist Brazilian E-Commerce** dataset, combining exploratory Python analysis (`olist_ecommerce_analysis.ipynb`) with two interactive **Tableau Public** dashboards covering performance and operations.

### Interactive Tableau Public Dashboards
- **Dashboard 1 (Performance Overview):** [View Dashboard 1 on Tableau Public](https://public.tableau.com/app/profile/afroj.khan/viz/OlistE-CommercePerformanceOperationsDashboard/Dashboard1)
- **Dashboard 2 (Operations Deep Dive):** [View Dashboard 2 on Tableau Public](https://public.tableau.com/app/profile/afroj.khan/viz/OlistE-CommercePerformanceOperationsDashboard/Dashboard2)

---

## 📸 Dashboard Previews

### Dashboard 1 — Performance Overview
![Olist Analysis Dashboard 1](assets/Olist-Analysis-Dashboard1.png)

### Dashboard 2 — Operations Deep Dive
![Olist Analysis Dashboard 2](assets/Olist-Analysis-Dashboard2.png)

---

## 📂 Dataset Overview (9 CSV Files · 52 Total Columns)
- **Source:** Brazilian E-Commerce Public Dataset by Olist (Kaggle, ~100k orders across 2016–2018).
- **Versioned Geolocation File:** `dataset/olist_geolocation_dataset.csv` (**58.44 MB**) — explicitly force-tracked via `git add -f` (above GitHub's 50 MB soft warning, within the 100 MB hard limit).

| # | Dataset File (`dataset/`) | Columns | Primary Keys / Key Attributes |
|---:|---|---:|---|
| 1 | `olist_orders_dataset.csv` | 8 | `order_id`, `customer_id`, `order_status`, purchase/approval/carrier/delivery/estimated timestamps |
| 2 | `olist_order_items_dataset.csv` | 7 | `order_id`, `order_item_id`, `product_id`, `seller_id`, `shipping_limit_date`, `price`, `freight_value` |
| 3 | `olist_order_payments_dataset.csv` | 5 | `order_id`, `payment_sequential`, `payment_type`, `payment_installments`, `payment_value` |
| 4 | `olist_order_reviews_dataset.csv` | 7 | `review_id`, `order_id`, `review_score`, comment title/message, creation & answer timestamps |
| 5 | `olist_customers_dataset.csv` | 5 | `customer_id`, `customer_unique_id`, zip prefix, city, state |
| 6 | `olist_sellers_dataset.csv` | 4 | `seller_id`, zip prefix, city, state |
| 7 | `olist_products_dataset.csv` | 9 | `product_id`, category name, name/description lengths, photo count, weight & dimensions |
| 8 | `olist_geolocation_dataset.csv` | 5 | zip prefix, latitude, longitude, city, state |
| 9 | `product_category_name_translation.csv` | 2 | Portuguese category name, English category translation |

- **`.gitignore` Rules:** Ignores `.ipynb_checkpoints/`, `*.csv` (outside force-tracked files), `*.xlsx`, `__pycache__/`, and `.DS_Store`.

---

## 🔍 Exploratory Data Analysis (EDA) Performed
- **Schema, Grain & Integrity Checks:** Audited row/column counts, data types, missing values, duplicate keys, and multi-item/multi-payment order relationships (`order_id` vs. `order_item_id` and `payment_sequential`).
- **Revenue & Order Funnel EDA:** Tracked order volume over time, `order_status` breakdown (delivered, shipped, canceled, unavailable), item price vs. freight share, and AOV trends.
- **Fulfillment & Delivery SLA EDA:** Measured seller-to-carrier handoff times, actual vs. estimated delivery dates, late-delivery rates, and regional transit bottlenecks.
- **Customer Retention & Geography EDA:** Separated `customer_id` (per order) from `customer_unique_id` (repeat buyers), mapped customer/seller states, and joined zip prefixes with geolocation coordinates.
- **Payments & Review Sentiment EDA:** Analyzed payment method mix (credit card, boleto, voucher, debit), installment distributions, review score distributions (1–5), and correlation between delivery delays and lower ratings.
- **Catalog & Category EDA:** Mapped Portuguese categories to English translations and inspected listing attributes (weight, dimensions, photo counts) against sales and freight costs.

---

## 🗂️ Repository Structure
```text
olist-ecommerce-analysis/
├── assets/
│   ├── Olist-Analysis-Dashboard1.png
│   ├── Olist-Analysis-Dashboard2.png
│   ├── background image1.png
│   └── background image2.png
├── dataset/
│   ├── olist_customers_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_orders_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_sellers_dataset.csv
│   └── product_category_name_translation.csv
├── tableau/
│   └── Olist E-Commerce Performance Operations Dashboard.twbx
├── .gitignore
├── LICENSE
├── olist_ecommerce_analysis.ipynb
└── README.md
```
## About Me

Hi, I'm **Afroj Ahmad Khan**, an aspiring Data Analyst who enjoys building data pipelines, writing performant SQL, and turning data into business insights.
