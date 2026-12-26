# 🛒 Pune Grocery Price Comparison

### Kirana vs DMart vs Blinkit

**B.Sc. Statistics Practical Project 2025-26 | Pune, Maharashtra**

This project compares the prices of common grocery items across three popular shopping options in Pune. It also uses descriptive statistics and One-Way ANOVA to understand whether the observed price differences are statistically significant.

---

## 📊 Project at a Glance

| Detail | Information |
|---|---|
| Course | B.Sc. Statistics |
| Location | Pune, Maharashtra |
| Items Compared | 15 |
| Price Points | 45 |
| Data Collection Date | 22 September 2026 |
| Analysis Method | Descriptive statistics and One-Way ANOVA |

---

## 🏆 Main Results

| Shopping Channel | Average Price |
|---|---:|
| 🥇 DMart | ₹59.06 |
| 🥈 Kirana Store | ₹63.26 |
| 🥉 Blinkit | ₹70.40 |

- **DMart was the cheapest** across the sampled items.
- **Blinkit was the most expensive** on average.
- DMart was approximately **₹4.20 cheaper per item** than Kirana.
- Blinkit was approximately **₹7.14 more expensive per item** than Kirana.
- A monthly grocery spend of about **₹3,000** could potentially save around **₹330** by choosing DMart instead of Blinkit.

---

## 📈 Statistical Analysis

### One-Way ANOVA

| Result | Value |
|---|---:|
| F-statistic | 0.32 |
| p-value | 0.7304 |

Because the p-value is greater than **0.05**, the difference in mean prices is **not statistically significant at the 5% significance level**.

This means the numerical differences are useful for practical shopping decisions, but the small sample does not provide strong statistical evidence that all three channel means differ.

---

## 📉 Visual Comparison

### Price Comparison

![Price comparison across Kirana, DMart and Blinkit](price%20comparsion.jpeg)

### Price Distribution

![Price distribution across Kirana, DMart and Blinkit](price%20distribution.jpeg)

---

## 🧾 Grocery Items Compared

Milk, bread, eggs, Maggi, Coke, Lays, rice, dal, cooking oil, sugar, tea, biscuits, curd, paneer, and drinking water.

Prices were collected from:

- A local Kirana store
- DMart Aundh
- Blinkit

---

## 📂 Project Files

| File | Description |
|---|---|
| [`price_comparison.csv`](price_comparison.csv) | Raw price data |
| [`analysis.py`](analysis.py) | Python analysis and chart generation |
| [`requirements.txt`](requirements.txt) | Required Python packages |
| [`price comparsion.jpeg`](price%20comparsion.jpeg) | Grouped price comparison chart |
| [`price distribution.jpeg`](price%20distribution.jpeg) | Price distribution boxplot |
| [`project report.txt`](project%20report.txt) | Complete written project report |

---

## 🚀 Run the Analysis

### 1. Install Python

Use Python 3.9 or newer.

### 2. Install the Required Packages

```bash
pip install -r requirements.txt
```

### 3. Run the Analysis

```bash
python analysis.py
```

The script prints the average prices and ANOVA result, then displays and saves comparison charts.

---

## 🧰 Tools Used

- **Python**
- **Pandas**
- **Matplotlib**
- **SciPy**

---

## ⚠️ Study Limitations

- Only 15 grocery items were studied.
- Prices were collected on a single date.
- Prices may vary by store location.
- Discounts and offers were not included.
- The sample is not large enough to represent every shopper or location in Pune.

---

## 💡 Conclusion

DMart was the most economical option in this comparison, while Blinkit was the most expensive. The practical savings are meaningful for a regular shopper, although the ANOVA result indicates that the price differences are not statistically significant in this small sample.

---

## 👩‍🎓 Author

**Disha Sherigar**

[GitHub Profile](https://github.com/dishasherigar1605)
