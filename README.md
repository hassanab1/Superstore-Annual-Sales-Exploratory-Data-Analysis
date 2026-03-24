# 🛒 Superstore Annual Sales — Exploratory Data Analysis

An end-to-end EDA project analyzing annual sales data from a fictional superstore to uncover trends in sales performance, profitability, and regional behavior.

---

## 📁 Project Structure

```
├── superstore_eda.ipynb       # Main Jupyter Notebook
├── dataset/
│   └── superstore.csv         # Superstore dataset
└── README.md
```

---

## 🛠️ Tools & Libraries

| Library | Purpose |
|--------|---------|
| `pandas` | Data loading, cleaning & manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Base plotting & visualizations |
| `seaborn` | Statistical plots & heatmaps |

---

## 📊 Project Overview

This project performs a structured exploratory data analysis on the Superstore annual dataset. The analysis focuses on three core areas:

### 📈 Sales Trends
Examined how sales fluctuate across months and years, identifying peak seasons and slow periods throughout the annual cycle.

### 💰 Profit Analysis
Investigated which product categories, sub-categories, and individual items are driving profit — and which ones are operating at a loss despite high sales volume.

### 🗺️ Regional Performance
Compared sales and profit metrics across different regions to identify the strongest and weakest performing markets.

---

## 🔍 Key Insights

### 1. 🏷️ Does Discount Drive Volume — or Just Kill Profit?
- Discounts have **almost zero impact on quantity sold** — the correlation is only **0.0086**, effectively negligible.
- However, discounts have a **significant negative relationship with profit**, meaning higher discounts are directly hurting margins without bringing in more sales volume.
- **Conclusion:** Discounting is not a useful lever for boosting quantity — it only erodes profit.

### 2. 🐂 Workhorses vs. 🐄 Cash Cows
- **Technology** items are the **Cash Cows** — they generate higher profit with relatively fewer units sold.
- **Office Supplies & Furniture** are the **Workhorses** — they move the highest quantities but generate almost zero profit in return.
- **Conclusion:** Volume alone is misleading; category-level profit margins tell the real story.

### 3. 🗺️ High Sales, Low Profit Regions
- The **South and West regions** sell a large number of units but generate very little profit.
- The **Central region** stands out as a balanced performer — selling high quantities while also generating a meaningful sum of profit.
- **Conclusion:** Regional strategy needs rethinking, especially for South and West where effort isn't translating into returns.

---

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/hassanab1/superstore-annual-eda.git
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook superstore_eda.ipynb
   ```

---

## 📦 Dataset

- **Source:** [Github - yajasarora/Superstore Annual Sales Dataset] (https://github.com/yajasarora/Superstore-Sales-Analysis-with-Tableau/blob/5f70a9c5a7911250f855b5cc0ea79141e674a98d/Superstore%20sales%20dataset.csv)
- Contains order-level data with fields like order date, region, category, sales, profit, and discount.

---

## 👤 Author

**Hassan Abdurehman**
- GitHub: [@hassanab1](https://github.com/hassanab1)

---

*This project is part of my data science practice portfolio.*
