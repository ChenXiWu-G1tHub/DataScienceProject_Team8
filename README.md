# DataScienceProject_Team8

[Open the team notebook in Google Colab](https://colab.research.google.com/drive/1IyhmGKqCidd6c7e2hvupGArPMATrFFDw?usp=sharing)

# The Private Rent Gap Across English Local Authorities

A team data science project for the UCL Data Science Society Project Labs finance track.

## Research question

**Did the gap between lower- and higher-rent English local authorities widen or narrow from 2016–17 to 2024–25, and how does the answer change when we measure it in pounds, in inflation-adjusted pounds, or as a rent ratio?**

We compare areas grouped by their starting rents with areas re-ranked each year. We also examine whether rents in the most expensive quarter continued to rise after inflation.

## Datasets

The analysis covers 292 English local authorities over nine financial years. Each financial year runs from April to March.

| Dataset | Required information | Source |
| --- | --- | --- |
| Private rental prices | Average monthly private rent by local authority and date, used to calculate an annual average for each authority | Office for National Statistics (ONS), Price Index of Private Rents |
| Consumer Prices Index (CPI) | Monthly UK all-items index, averaged over each financial year to express rents in 2016–17 pounds | [ONS all-items CPI, series D7BT](https://www.ons.gov.uk/economy/inflationandpriceindices/timeseries/d7bt/mm23) |

## Regression model

We fitted two separate linear regressions with one observation per financial year. Both use the groups defined by 2016–17 rents. Q1 contains the 73 authorities with the lowest starting rents, and Q4 contains the 73 with the highest. One model predicts the monthly cash gap between their median rents. The other predicts the ratio of those medians.

$$
\mathrm{RentGap}_t = \beta_0 + \beta_1 t + \varepsilon_t
$$

| Variable | Role | Definition |
| --- | --- | --- |
| Cash rent gap | Dependent variable in model 1 | Q4 median monthly rent minus Q1 median monthly rent, in pounds |
| Relative rent gap | Dependent variable in model 2 | Q4 median monthly rent divided by Q1 median monthly rent |
| Time | Independent variable in both models | Years since 2016–17, coded from 0 to 8 |

Each model has its own coefficients. The intercept $\beta_0$ is the fitted gap in 2016–17, $\beta_1$ is the estimated yearly change in the gap, and $\varepsilon_t$ is the error for year $t$.

We compared each regression with two baselines: the median gap across the training years and the previous year’s gap. Across five time-ordered validation rounds, the previous year’s gap gave the lowest mean absolute error for both targets. For the cash gap, its average error was **£19.40**, compared with **£28.02** for linear regression and **£31.80** for the historical median. We held out **2024–25** for the final test.

## Proposed analysis

1. **Track the original rent groups.** Rank authorities by their 2016–17 rents, divide them into four groups of 73, and follow the same authorities through 2024–25. Compare each group’s median rent with Q1 in pounds and as a ratio.
2. **Re-rank authorities each year.** Recalculate the four groups independently each year and compare the Q4-to-Q1 ratio with the fixed-group result. Both methods showed the ratio falling from **2.42× to 2.31×**, while the monthly cash gap widened from **£748 to £922**.
3. **Adjust for inflation.** Convert annual group medians to 2016–17 pounds using CPI. For the annually re-ranked groups, the inflation-adjusted monthly gap narrowed from **£748 to about £692**.
4. **Examine the upper quarter’s trajectory.** Plot inflation-adjusted Q1 and Q4 rents and calculate Q4’s annual growth. Q4 real rent rebounded **6.17% in 2024–25**, but ended **4.1% below** its 2016–17 level. Q1 real rent ended **0.6% above** its starting level.
5. **Evaluate one-year-ahead predictions.** Train on earlier years and test on later years. Compare forecast errors for the cash gap and rent ratio, then check how closely each method predicted the held-out 2024–25 values.

The results apply to **2016–17 through 2024–25**. Extending the analysis to the wider 2010–2026 period requires verifying comparable local-authority rent data for the additional years.

## Planned repository structure

```text
data/
  raw/             # Original rent and CPI datasets
  processed/       # Cleaned annual local-authority data
notebooks/         # Cleaning, rent-gap analysis and modelling notebooks
outputs/           # Figures and analysis tables
README.md
requirements.txt
```
