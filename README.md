# Phone Use Before Bed and Sleep Quality: EDA

Exploratory analysis of how bedtime phone habits relate to sleep duration, next-day fatigue and sleep debt, using pandas and matplotlib.

**Dataset:** *Bedtime Screentime & Sleep Debt* (Kaggle): 8,500 users and 18 variables covering bedtime phone use (minutes in bed, app, screen brightness, blue-light filter), lifestyle (caffeine, physical activity, occupation, chronotype) and sleep outcomes (latency, total sleep, deep/REM share, alarm snoozes, fatigue, sleep-debt category). No missing values or duplicates.

## What's inside

1. **Initial exploration:** shape, types, nulls, duplicates, descriptive statistics, and a check of how `sleep_debt_category` is built.
2. **Cleaning:** `dropna`, `fillna` and `replace`, applied defensively so the workflow also works on messier data.
3. **Selection and filtering:** relevant columns and a subset of high phone-use users.
4. **New variables:** age groups, phone hours, a high-fatigue flag.
5. **`groupby` summaries:** sleep by chronotype, fatigue by occupation, phone time by app, latency by blue-light filter, sleep-debt distribution by occupation.
6. **Five analysis questions**, each with a chart and an interpretation.
7. **Conclusions and limitations.**

## Key results

| Question | Finding |
|---|---|
| Chronotype and sleep | Night Owls sleep **5.0 h** vs **7.4 h** for Morning Larks (6.4 h Intermediate). |
| Bedtime phone time and fatigue | **r = 0.71** with next-day fatigue and **r = −0.55** with total sleep. |
| Occupation and sleep debt | Healthcare / Shift Workers: **18.3%** in Severe Sleep Debt and **1.6%** in Optimal Recovery, vs ≈ 6% and 16–19% for other occupations. |
| Blue-light filter | 39.6 vs 41.6 min of sleep latency (~2 min, d ≈ −0.11): a small effect. |
| Main bedtime app | Only 57 to 61 min of phone time across apps: the app matters little. |

**Limitations:** observational data, so these are associations and not causes; `sleep_debt_category` largely restates total sleep hours (the notebook shows this), so it is not independent evidence; the analysis is descriptive (no significance tests or multivariable models).

## How to run

```bash
pip install -r requirements.txt
jupyter notebook phone_use_sleep_quality_eda.ipynb
```

Or open the notebook in VS Code and select a Python kernel. The data file must stay at `data/bedtime_screentime_sleep_debt.csv`.

> The notebook is already executed, so GitHub shows all outputs and charts without running anything.

**Tools:** Python, pandas, NumPy, matplotlib.
