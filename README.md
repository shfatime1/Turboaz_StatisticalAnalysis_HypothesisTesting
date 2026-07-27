# Turbo.az Price Hypothesis Testing
Original data (Kaggle): The file is not stored in the repo due to its size. 👉 Kaggle — TurboAz Cars Project

Cleaned datasets I prepared (in this repo)

A statistical analysis and hypothesis testing project on **228,236 car listings** scraped from Turbo.az, built to answer two real business questions with rigorous, defensible statistics.

## 📊 Dataset

`turboaz_cars_cleaned_iqr.csv` — 33 variables (price, brand, year, fuel type, transmission, accident history, seller type, etc.). The price column (`price_azn`) has been converted to a single currency (AZN) and cleaned of outliers using the IQR method.

## 🎯 Business Questions

1. **Does transmission type have a statistically significant effect on a car's selling price?**
2. **Does accident history (Qəzalı) affect price, and is it associated with the sales channel (dealership vs. private seller)?**

## 🔬 Methodology

| Step | What was done |
|---|---|
| Descriptive statistics | Mean, median, std, skewness, kurtosis — by group |
| Assumption checks | Normality (D'Agostino-Pearson) and homogeneity of variance (Levene) — checked **before** running any parametric test |
| Test selection | Since assumptions were violated: ANOVA → **Kruskal-Wallis**, Student's t-test → **Welch's t-test**; for the categorical-categorical relationship, **Chi-square** |
| Multiple comparisons | 10 pairwise comparisons across 5 transmission groups → **Dunn's post-hoc test with Bonferroni correction** |
| Effect size | eta²/epsilon², Cohen's d, Cramér's V — to assess practical significance rather than relying on p-values alone |
| Correlation vs. Causation | Dedicated discussion of confounders (age, mileage, self-selection bias) |

## 🧠 Key Findings

- **Transmission → price:** a strong effect, both statistically and practically significant (epsilon² ≈ 0.25) — should be a core feature in any pricing model.
- **Accident history → price:** a large effect (Cohen's d ≈ -0.83, 95% CI [-17,851; -16,861] AZN) — cars with accident history are, on average, substantially cheaper.
- **Accident history ↔ sales channel:** statistically significant (p≈0), but the effect size is negligible (Cramér's V ≈ 0.029) — a clear example of **statistical significance ≠ practical significance**.

## 📁 Files

- `turboaz_statisticalanalysis_hypothesistesting.ipynb` — full analysis (code + results)
- `turboaz_cars_cleaned_iqr.csv` — dataset

## 🛠 Tools Used

`pandas`, `numpy`, `scipy.stats`, `scikit-posthocs`, `matplotlib`, `seaborn`

## ▶️ How to Run

```bash
pip install pandas numpy scipy scikit-posthocs matplotlib seaborn
jupyter notebook turboaz_statisticalanalysis_hypothesistesting.ipynb
```
