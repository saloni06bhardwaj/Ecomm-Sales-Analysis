# E-Commerce Sales & Customer Segmentation Analysis

An end-to-end data analysis project exploring online retail transaction data to uncover sales trends, product performance, geographical distribution, and customer purchasing behaviors using Python, Pandas, and RFM Segmentation.

---

## 📌 Project Overview
This project analyzes retail transaction records to help e-commerce businesses optimize their marketing strategies, manage inventory effectively, and improve customer retention through data-driven decisions.

### Key Objectives:
- Clean and preprocess raw transactional data by handling cancellations, missing records, and anomalies.
- Conduct **Exploratory Data Analysis (EDA)** to identify top-selling products, peak sales periods, and prime international markets.
- Implement **RFM (Recency, Frequency, Monetary) Analysis** to segment the customer base for targeted marketing.

---

## 🛠️ Tech Stack & Libraries
- **Language:** Python
- **Environment:** Jupyter Notebook (VS Code)
- **Data Manipulation:** `pandas`, `numpy`
- **Data Visualization:** `matplotlib`, `seaborn`
- **File Parsing:** `openpyxl`

---

## 🔍 Workflow & Methodology

1. **Data Cleaning & Preprocessing:**
   - Removed duplicate transaction entries and dropped records with missing `Customer ID`.
   - Filtered out canceled transactions (invoices starting with `'C'`) and non-positive quantity/price entries.
   - Converted date-time fields and structured transactional features.

2. **Feature Engineering:**
   - Computed `Total_Amount` (`Quantity` × `Price`).
   - Extracted temporal variables: `Month_Year`, `Month`, `Year`, and `Hour`.

3. **Exploratory Data Analysis (EDA):**
   - Identified the top 10 revenue-generating products.
   - Evaluated sales seasonality across different months.
   - Mapped order distribution across 24-hour daily windows.
   - Evaluated top international markets (excluding primary domestic traffic).

4. **Customer Segmentation (RFM Analysis):**
   - **Recency (R):** Days since the customer's last purchase.
   - **Frequency (F):** Total number of distinct purchases made.
   - **Monetary (M):** Total monetary value contributed by the customer.
   - Grouped customers into actionable tiers: *Champions (VIP)*, *Loyal Customers*, *Potential Customers*, *At Risk*, and *Lost Customers*.

---

## 📊 Key Business Insights

- **Seasonality:** Sales experience significant surges in Q4 (October to December), driven by festive and holiday shopping.
- **Peak Operational Hours:** Order volumes peak between **12:00 PM and 3:00 PM**, highlighting the ideal window for promotional push notifications and server scalability.
- **Geographic Markets:** Aside from the United Kingdom, countries like Germany, France, and EIRE generate the highest international sales volume.
- **Customer Base:** RFM segmentation identified distinct customer tiers, enabling targeted retention campaigns for *At Risk* segments and loyalty rewards for *Champions*.

---

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<repo-name>.git
   cd <repo-name>