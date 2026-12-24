# 📊 GST Revenue Reconciliation Analysis

**MBA Finance | Financial Data Analysis Project**

| 👤 Student | 🆔 Roll No. | 👩‍🏫 Submitted to | 📅 Date |
|---|---|---|---|
| [Your name] | [Roll number] | [Professor's name] | [Submission date] |

## 📝 Abstract

This project analyses 105 monthly records of India's GST collections (July 2017 to March 2026) to study trends, compare domestic and import collections and test whether the reported figures reconcile.

## 🎯 Objectives

**Problem:** analyse monthly GST collections and compare domestic and import components.
**Decision owner:** Finance Manager.

## 🗂️ Dataset

105 rows × 18 columns, one row per month, values in ₹ crore. Source: GSTN statistical report on nine years of GST. File: `GST_Monthly_Collections_105_Rows_GSTN_Report.csv`.

## 🔬 Methodology

1. Define the business problem and questions.
2. Record the data source, grain and unit.
3. Load and understand the data.
4. Check missing values, duplicates, types, dates and zeros.
5. Prepare a working copy, keeping the raw data unchanged.
6. Aggregate by financial year and component.
7. Visualise with Matplotlib and Seaborn.
8. Verify and reconcile totals.
9. Interpret, build the dashboard and export the results.

## ❓ Answers to the Analysis Questions

**1. How have monthly collections changed?** They rose over the period, with a sharp fall in early 2020-21. The highest month was April 2025 (₹2,36,716 crore) and the lowest July 2017 (₹21,572 crore), the first month in the data.

**2. Which financial year was highest?** 2025-26, with ₹23,31,818 crore.

**3. Domestic vs imports?** Domestic: ₹1,05,84,015 crore (74.9%). Imports: ₹35,47,756 crore (25.1%).

**4. Which tax components contribute?**

| Component | ₹ crore (approx.) | Share |
|---|---|---|
| IGST | 72,30,977 | 51.2% |
| SGST | 33,28,056 | 23.6% |
| CGST | 25,87,100 | 18.3% |
| Compensation cess | 9,85,640 | 7.0% |

**5. What limitations apply?** See Limitations below.

## 📆 Financial-Year Performance

| Financial Year | Months | Gross GST (₹ crore) | Monthly Average (₹ crore) |
|---|---|---|---|
| 2017-18* | 9 | 7,40,650 | 82,294 |
| 2018-19 | 12 | 11,77,370 | 98,114 |
| 2019-20 | 12 | 12,22,118 | 1,01,843 |
| 2020-21 | 12 | 11,36,800 | 94,733 |
| 2021-22 | 12 | 14,88,227 | 1,24,019 |
| 2022-23 | 12 | 18,07,679 | 1,50,640 |
| 2023-24 | 12 | 20,18,249 | 1,68,187 |
| 2024-25 | 12 | 22,08,860 | 1,84,072 |
| 2025-26 | 12 | 23,31,818 | 1,94,318 |

\*Partial year starting July 2017, so it is not directly comparable with full years.

📌 Annual collections grew at a compound rate of about **10.3%** from 2018-19 to 2025-26, with a decline in 2020-21.

## ✅ Data Quality & Reconciliation

- **Completeness:** no missing values across 18 columns.
- **Uniqueness:** no duplicate rows or repeated months.
- **Zero values:** one genuine zero in `Cess_Domestic`, retained as recorded.
- **Outliers:** no month above the upper IQR boundary of ₹2,85,392 crore.
- **Roll-up check:** financial-year totals match the monthly data.
- **Component check:** ⚠️ domestic plus imports differs from reported gross in some months, by up to **₹4 crore**. Verify against the source before treating it as fully reconciled.

## 📉 Visualisations

Built with both Matplotlib and Seaborn:

- 📊 Bar charts: financial-year and domestic vs import totals
- 📈 Line chart: monthly collection trend
- 🧮 Histogram: distribution of monthly collections
- 📦 Box plot: spread and outlier screening
- 🖥️ Four-panel summary dashboard

## 🛠️ Tech Stack

**Python** · **pandas** · **NumPy** · **Matplotlib** · **Seaborn** · **Google Colab**

## 🚀 How to Run

### Google Colab (recommended)

1. Open `GST_Revenue_Reconciliation.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Run the cells in order.
3. When prompted, upload `GST_Monthly_Collections_105_Rows_GSTN_Report.csv`.

### Local Jupyter

```bash
pip install pandas numpy matplotlib seaborn notebook
jupyter notebook GST_Revenue_Reconciliation.ipynb
```

The upload cell uses `google.colab`, so replace it with:

```python
file_name = "GST_Monthly_Collections_105_Rows_GSTN_Report.csv"
df_raw = pd.read_csv(file_name)
```

## 📤 Outputs

| File | Description |
|---|---|
| `GST_Analysis_Prepared.csv` | Cleaned monthly dataset |
| `GST_Financial_Year_Summary.csv` | Financial-year totals and averages |
| `GST_Revenue_Dashboard.png` | Four-chart dashboard |

## ⚠️ Limitations

- Domestic plus imports differs from reported gross by up to ₹4 crore in a month; the cause has not been verified.
- 2017-18 has only nine months and is not comparable with full years.
- Figures are nominal and not adjusted for inflation or tax-rate changes.
- The analysis is descriptive: it does not forecast or establish causes.
- "Reconciliation" here means internal consistency checks, not matching against GST returns or government accounts.

## 🏁 Conclusion

Gross collections roughly doubled between 2018-19 (₹11,77,370 crore) and 2025-26 (₹23,31,818 crore), a compound growth of about 10.3% a year. Year-on-year growth slowed from 21.5% in 2022-23 to 5.6% in 2025-26. Domestic sources contributed about three quarters of the total. The component differences should be checked against the source before formal reporting.

