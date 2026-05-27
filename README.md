# 📊 Credit Risk Analysis by Loan Grade

Exploratory data analysis on 32,500+ real loan records, examining how loan grade (A–G) relates to borrower profiles, default rates, and financial risk.

---

## Business Context

Banks assign letter grades to loans based on perceived risk — **Grade A** is the safest, **Grade G** the riskiest. This project investigates whether that system is backed by meaningful differences in borrower behavior, and what the data reveals about who actually defaults.

---

## Key Questions

- Do higher-risk grades actually default more often?
- How do interest rates reflect loan grade?
- Do riskier borrowers take on loans too large relative to their income?
- What does the typical borrower look like at each grade?

---

## Findings

| Chart | Finding |
|---|---|
| Default Rate by Grade | Sharp jump at C→D — the real risk boundary |
| Interest Rate by Grade | Clean A→G ramp; lenders price risk correctly |
| Borrower Profile | Grade A borrowers are older with longer credit histories |
| Loan Size vs Income | Grade G borrowers allocate 3x more income to repayments than Grade A |
| Interest Rate Boxplot | Grade G has the widest spread — highly unpredictable borrowers |
| Income vs Loan (Facet) | Grade A clusters at high income; Grade G is scattered everywhere |

---

## Tools

`Python` `pandas` `matplotlib`

---

## Dataset

[Credit Risk Dataset — Kaggle](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) — 32,581 rows, 12 columns.
One record removed where `person_age = 144` (data entry error).

---

## How to Run

```bash
pip install pandas matplotlib numpy
python credit_risk_analysis.py
```

---

*Built as part of my Data Science portfolio — Freshman year, American University of Armenia.*
