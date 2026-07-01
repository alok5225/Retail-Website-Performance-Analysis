# 🛒 Retail Website Performance Analysis

## 📌 Project Overview

This project simulates a real-world business case where a digital agency has redesigned a retail client's website and optimized its checkout funnel. The objective is to analyze transactional data and provide data-driven insights that demonstrate the effectiveness of the website improvements.

The analysis focuses on revenue performance, product category contribution, payment method usage, and customer satisfaction using Python and data visualization techniques.

---

## 📊 Business Scenario

A retail client requested evidence that the newly redesigned website and optimized checkout process are improving customer experience and business performance.

Using an e-commerce transaction dataset, the analysis identifies:

- Product categories generating the highest revenue.
- Customer preference for different payment methods.
- Potential checkout bottlenecks based on payment usage and customer review scores.

---

## 📂 Dataset

**Dataset:** Online Retail & E-Commerce Dataset

**Source:** Kaggle

https://www.kaggle.com/datasets/ertugrulesol/online-retail-data

### Features Used

- Order Date
- Category Name
- Product Name
- Quantity
- Price
- Payment Method
- Review Score

---

# 🎯 Business Objectives

## Task 1 – Revenue & Category Performance

### Objective

Identify the highest revenue-generating product categories to support homepage product placement decisions.

### Revenue Formula

```
Revenue = Price × Quantity
```

### Analysis Performed

- Created a Revenue column.
- Calculated total revenue for each product category.
- Generated an executive-ready bar chart using Seaborn.

---

## Task 2 – Payment Method Analysis

### Objective

Evaluate payment gateway performance by analyzing:

- Total order volume
- Average customer review score

This helps identify whether any payment method requires UX improvements.

### Analysis Performed

- Grouped transactions by payment method.
- Calculated:
  - Total Product Volume
  - Average Review Score
- Visualized the results using Matplotlib.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / VS Code

---

# 📈 Key Insights

### Revenue Performance

- **Electronics** generated the highest total revenue.

**Total Revenue Generated**

> **₹166,510.34**

---

### Payment Method Usage

The distribution of product volume across payment methods is:

| Payment Method | Total Volume |
|---------------|-------------:|
| Cash on Delivery | 1100 |
| Bank Transfer | 945 |
| Credit Card | 902 |

**Observation**

Cash on Delivery is the most preferred payment option among customers.

---

### Customer Satisfaction

Average customer review scores across all payment methods range between:

**⭐ 3.9 – 4.0 / 5**

**Observation**

Customer satisfaction remains consistent across payment methods, indicating there are no major checkout issues associated with any specific payment gateway.

---

# 📊 Visualizations

The project includes Python-generated charts for:

- Revenue by Product Category
- Product Volume by Payment Method
- Average Review Score by Payment Method

These visualizations provide business-friendly insights suitable for stakeholder presentations.

---

# 📁 Project Structure

```
Retail-Website-Performance-Analysis/
│
├── README.md
├── notebook.ipynb
├── dataset.csv
└── images/
    ├── revenue_by_category.png
    ├── payment_volume.png
    └── review_score.png
```

---

# 📌 Business Conclusion

The analysis indicates that:

- Electronics is the highest revenue-generating product category and should receive prominent placement on the website.
- Cash on Delivery is the most frequently used payment method, suggesting strong customer preference.
- Customer review scores remain consistently high across all payment methods, indicating that the checkout experience is functioning effectively with no significant payment-related friction.

Overall, the findings support the conclusion that the redesigned website and checkout process are performing well while providing clear insights for future optimization.

---

# 🚀 Future Improvements

Potential future analyses include:

- Monthly revenue trend analysis
- Customer segmentation by demographics
- Product recommendation analysis
- Customer lifetime value estimation
- Predictive sales forecasting
- Checkout conversion rate analysis (if session-level data becomes available)

---

## 👤 Author

**Alok Jain**

Python | Data Analytics | Machine Learning | Data Science