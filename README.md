# DataScienceProject_Team8

[Open the team notebook in Google Colab](https://colab.research.google.com/drive/1IyhmGKqCidd6c7e2hvupGArPMATrFFDw?usp=sharing)

# The Private Rent Gap Across English Local Authorities

A team data science project for the UCL Data Science Society Project Labs finance track.

## Research question

**Did the gap between lower- and higher-rent areas in England widen or narrow between 2016–17 and 2024–25?**

We studied 292 English local authorities over nine financial years. We compared the gap in pounds, as a rent ratio and after adjusting for inflation. We also tested how accurately past gaps could predict the following year’s gap.

## Datasets

| Dataset | Information used | Source |
| --- | --- | --- |
| Private rental prices | Average monthly private rent for each local authority, averaged over each April–March financial year | Office for National Statistics (ONS), Price Index of Private Rents |
| Consumer Prices Index (CPI) | Monthly UK all-items CPI, averaged over the same financial years to express rents in 2016–17 pounds | [ONS all-items CPI, series D7BT](https://www.ons.gov.uk/economy/inflationandpriceindices/timeseries/d7bt/mm23) |

## Regression model

We used financial year to predict two measures of the gap between the lowest- and highest-rent groups defined in 2016–17: the difference in median monthly rent (£) and the ratio of those medians. We fitted a separate linear regression for each measure.

We compared each regression with two baselines: the median gap across the training years and the previous year’s gap. Across five rounds of predicting the next year from earlier years, the previous year’s gap gave the lowest average error for both measures. For the cash gap, its average error was **£19.40 per month**, compared with **£28.02** for linear regression and **£31.80** for the historical median.

We held out **2024–25** for the final test. The previous-year method predicted a cash gap of **£851**, and linear regression predicted **£826.39**. The observed gap was **£922**.

## Analysis and findings

### 1. Tracking the same areas over time

We ranked the 292 authorities by their 2016–17 rents and divided them into four equal groups of 73. Q1 contained the cheapest quarter and Q4 the most expensive. We kept membership fixed and tracked each group’s median monthly rent through 2024–25.

The cash gaps between Q1 and each of the other three groups widened. In relative terms, Q4 moved closer to Q1, while Q2 and Q3 ended slightly further from Q1.

### 2. Re-ranking areas each year

We repeated the ranking independently each year so authorities could move between groups. For each year, we calculated the median rent among the cheapest 73 authorities and the most expensive 73.

| Measure for annually re-ranked groups | 2016–17 | 2024–25 |
| --- | ---: | ---: |
| Q1 median monthly rent | £527 | £706 |
| Q4 median monthly rent | £1,275 | £1,628 |
| Monthly cash gap (Q4 minus Q1) | £748 | £922 |
| Rent ratio (Q4 divided by Q1) | 2.42× | 2.31× |
| Monthly gap in 2016–17 pounds | £748 | £692 |

Re-ranking gave the same overall finding as tracking the original groups. **The cash gap widened because Q4 rent rose by more pounds** (£353 versus £179). **The ratio narrowed because Q1 rent grew faster in percentage terms** (34.0% versus 27.7%).

### 3. Adjusting rents for inflation

We used CPI to express each year’s median rents in 2016–17 pounds. This allowed us to compare how far rents rose relative to everyday prices.

- **Cheapest quarter:** A monthly rent of £527 in 2016–17 would have reached about £702 in 2024–25 if it had risen in line with inflation. The observed median was £706, so rents in the cheapest quarter broadly kept pace with everyday prices.
- **Most expensive quarter:** The final monthly rent of £1,628 was worth about £1,222 in 2016–17 money. Real rent rebounded by **6.17% in 2024–25** after two years of decline, but ended **4.1% below** its 2016–17 level.
- **Overall gap:** The monthly gap widened by **£174 in cash terms**. Measured in pounds with the same buying power, it **narrowed by about £56**, from £748 to £692.

These results cover 2016–17 to 2024–25. Comparable local-authority rent data for the wider 2010–2026 period remain to be verified.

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
