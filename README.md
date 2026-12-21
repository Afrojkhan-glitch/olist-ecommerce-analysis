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

## 📂 Dataset & Repository Setup
- **Source:** Brazilian E-Commerce Public Dataset by Olist (Kaggle).
- **Included Files (`dataset/`):**
  - `olist_customers_dataset.csv`
  - `olist_geolocation_dataset.csv` (58.44 MB — explicitly force-tracked via `git add -f`)
  - `olist_order_items_dataset.csv`
  - `olist_order_payments_dataset.csv`
  - `olist_order_reviews_dataset.csv`
  - `olist_orders_dataset.csv`
  - `olist_products_dataset.csv`
  - `olist_sellers_dataset.csv`
  - `product_category_name_translation.csv`
- **GitHub Size Note:** `dataset/olist_geolocation_dataset.csv` exceeds GitHub's 50 MB soft warning but stays under the 100 MB hard limit.
- **`.gitignore` Rules:** Ignores `.ipynb_checkpoints/`, `*.csv` (outside force-tracked files), `*.xlsx`, `__pycache__/`, and `.DS_Store`.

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
