# What Predicts Private Rental Prices in England?

**UCL Data Science Society | Project Labs 2026 | Finance Track | Team 8**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1IyhmGKqCidd6c7e2hvupGArPMATrFFDw?usp=sharing)

## 1. Project Overview

Rental prices vary substantially across England, presenting challenges for individuals planning to relocate and policymakers investigating housing affordability.

This project investigates the relationship between geographical region, median annual earnings, population and private rental prices across 294 English local authorities during the 2024–2025 financial year.

Using exploratory data analysis, feature engineering, multiple linear regression and statistical testing, we evaluate the predictive contribution of each factor and investigate the distinctive characteristics of London's rental market.

## 2. Research Question

> To what extent can geographical region, median annual earnings and population relative to housing capacity explain and predict private rental prices across England?

### Research Objectives

- Investigate geographical differences in private rental prices.
- Examine the relationship between median annual earnings and rental prices.
- Evaluate whether population alone is a meaningful predictor of rent.
- Assess whether accounting for bedroom supply improves predictive performance.
- Quantify the relative importance of each predictor.
- Investigate how London's rental market influences the overall model.

## 3. Datasets

The project combines publicly available datasets from the Office for National Statistics (ONS) and the Valuation Office Agency (VOA).

| Dataset | Source | Information Extracted |
|---------|--------|----------------------|
| Price Index of Private Rents | ONS | Average monthly rental prices |
| Mid-Year Population Estimates | ONS | Resident population and geographical regions |
| Annual Survey of Hours and Earnings (ASHE) | ONS | Median full-time annual workplace earnings |
| Council Tax Property Counts | VOA | Estimated number of bedrooms |

### Data Coverage

- **Study period:** April 2024 – March 2025
- **Geographical coverage:** England
- **Original local authorities:** 296
- **Final local authorities:** 294
- **Regions:** 9
- **Excluded authorities:** City of London and Isles of Scilly due to missing rental prices

## 4. Data Preprocessing

The following steps were performed to prepare the datasets for analysis.

- Standardised local authority codes across datasets.
- Filtered geographical observations to include English local authorities only.
- Converted unavailable observations into missing values.
- Aggregated monthly rental prices into financial-year averages.
- Estimated bedroom supply using council tax property records.
- Merged datasets using unique local authority codes.
- Checked for duplicate records and missing observations.
- Standardised numerical predictors using `StandardScaler`.
- Encoded categorical variables using `OneHotEncoder`.

## 5. Feature Engineering

Initial exploratory analysis indicated that total population had a weak linear relationship with rental prices.

To account for differences in housing capacity, we introduced a new variable called **crowding**, measured as the number of people per estimated bedroom.

$$
\text{Crowding} =
\frac{\text{Total Population}}{\text{Estimated Number of Bedrooms}}
$$

This variable provides an approximate measure of population pressure relative to housing capacity.

| Variable | Description | Type |
|----------|-------------|------|
| Rental Price | Average monthly private rent (£) | Dependent |
| Region | Geographical region of the local authority | Categorical |
| Annual Earnings | Median annual full-time workplace earnings (£) | Numerical |
| Population | Total number of residents | Numerical |
| Crowding | People per estimated bedroom | Numerical |

## 6. Exploratory Data Analysis

### 6.1 Geographical Region

Rental prices exhibit a clear geographical pattern, with southern regions generally experiencing higher rental prices.

- Median monthly rent in the North East is approximately £632.
- Median monthly rent in the South East is approximately £1,260.
- Median monthly rent in London is approximately £1,810.

Considerable variation also exists within individual regions.

### 6.2 Annual Earnings

Higher-paying local authorities generally experience higher rental prices.

The simple linear regression reported in our presentation indicates that an additional £1,000 in median annual earnings is associated with approximately £65 higher monthly rent.

### 6.3 Population and Crowding

Total population demonstrates a weak linear relationship with rental prices. Accounting for estimated bedroom supply reveals a stronger positive relationship.

| Predictor | R² | Variation Explained |
|-----------|----|--------------------|
| Annual Earnings | 0.50 | 50% |
| Total Population | 0.01 | 1% |
| Crowding | 0.32 | 32% |

These exploratory results demonstrate the importance of accounting for housing capacity when examining population-related housing pressure.

## 7. Multiple Linear Regression

A multiple linear regression model was developed to investigate the combined predictive contribution of region, earnings and crowding.

### Model Specification

$$
Y_i = \beta_0 + \beta_1 X_{1i} + \beta_2 X_{2i} + \sum_{j=1}^{8} \gamma_j D_{ji} + \varepsilon_i
$$

Where:

| Symbol | Description |
|--------|-------------|
| $Y_i$ | Average monthly rental price |
| $\beta_0$ | Intercept |
| $X_{1i}$ | Median annual earnings |
| $X_{2i}$ | People per bedroom |
| $D_{ji}$ | Regional indicator variables |
| $\beta_1, \beta_2$ | Numerical regression coefficients |
| $\gamma_j$ | Regional regression coefficients |
| $\varepsilon_i$ | Error term |

The East of England was used as the reference category for regional encoding.

### Model Configuration

| Parameter | Value |
|-----------|-------|
| Algorithm | Multiple Linear Regression |
| Training proportion | 80% |
| Testing proportion | 20% |
| Training observations | 235 |
| Testing observations | 59 |
| Random state | 42 |
| Numerical preprocessing | StandardScaler |
| Categorical preprocessing | OneHotEncoder |

## 8. Model Evaluation

### Evaluation Metrics

#### Mean Absolute Error (MAE)

MAE measures the average absolute difference between actual and predicted rental prices.

$$
MAE = \frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|
$$

#### Coefficient of Determination (R²)

R² measures the proportion of variation in rental prices explained by the model.

$$
R^2 = 1 -
\frac{\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}
{\sum_{i=1}^{n}(y_i-\bar{y})^2}
$$

### Model Performance

| Metric | Result |
|--------|-------:|
| Baseline MAE | £244.47 |
| Multiple Linear Regression MAE | £131.39 |
| Absolute Reduction in MAE | £113.08 |
| Percentage Reduction in MAE | 46.25% |
| Test R² | 0.698 |

The model explained approximately **69.8% of the variation in rental prices** across 59 unseen local authorities and reduced average prediction error by approximately **46%** compared with the baseline model.

## 9. Feature Importance

Feature ablation was performed by removing one predictor at a time, retraining the model and evaluating the resulting change in MAE.

| Predictor Removed | Increase in MAE |
|-------------------|----------------:|
| Region | £56.47 |
| Annual Earnings | £29.63 |
| Crowding | £1.56 |

### Key Findings

1. **Region** provides the largest additional predictive contribution.
2. **Annual earnings** remain an important predictor after controlling for geographical differences.
3. **Crowding** provides limited additional predictive information once region and earnings are included.

### Unadjusted and Adjusted Relationships

| Predictor | Simple Regression | Multiple Regression |
|-----------|------------------:|--------------------:|
| Annual earnings per additional £1,000 | £65.00 | £32.30 |
| Crowding per additional 0.1 people per bedroom | £249.00 | £37.51 |

The reduction in coefficient magnitudes suggests that the predictors contain overlapping information.

## 10. Statistical Validation

### 10.1 Repeated Five-Fold Cross-Validation

Repeated five-fold cross-validation was conducted on the training dataset to evaluate the stability of crowding's predictive contribution.

- Number of folds: 5
- Number of repetitions: 10
- Total validation splits: 50
- Repetitions where crowding improved average MAE: 10/10

| Metric | Result |
|--------|-------:|
| Minimum MAE improvement | £0.01 |
| Maximum MAE improvement | £3.06 |
| Mean MAE improvement | Approximately £2.12 |

Crowding consistently improved average predictive performance across repetitions, although its contribution remained small.

### 10.2 Permutation Test

A permutation test was conducted to assess the statistical evidence for an independent association between crowding and rental prices.

Residuals from the reduced model containing region and earnings were randomly shuffled within each region. The shuffled residuals were added back to the fitted values before refitting the full model.

| Metric | Result |
|--------|-------:|
| Observed rent difference per additional 0.1 people per bedroom | £37.51 |
| Number of permutations | 1,000 |
| Equally or more extreme results | 105 |
| Two-sided p-value | 0.106 |
| Significance level | 0.05 |

$$
p = \frac{105+1}{1000+1} \approx 0.106
$$

Since $p > 0.05$, we fail to reject the null hypothesis at the 5% significance level.

The results provide insufficient statistical evidence to establish an independent association between crowding and rental prices after controlling for region and earnings.

## 11. The London Effect

London demonstrated distinctive rental market characteristics and contributed disproportionately to prediction errors.

### 11.1 London vs Rest of England

| Metric | London | Rest of England |
|--------|-------:|----------------:|
| Local authorities | 32 | 262 |
| Median monthly rent | £1,810 | £922 |
| Rent difference per additional 0.1 people per bedroom | −£143 | +£161 |
| Cross-validation MAE reported in presentation | £345 | £132 |

London represents approximately 11% of the observations but accounts for approximately 24% of total absolute prediction error according to the presentation's cross-validation analysis.

### 11.2 Largest Prediction Errors

| Local Authority | Actual Rent | Predicted Rent | Absolute Error |
|-----------------|------------:|---------------:|---------------:|
| Barking and Dagenham | £1,483 | £2,057.46 | £574.46 |
| Havering | £1,423 | £1,933.50 | £510.50 |
| Newham | £1,730 | £2,163.12 | £433.12 |
| Manchester | £1,264 | £956.13 | £307.87 |
| Leeds | £1,100 | £806.10 | £293.90 |

### 11.3 Sensitivity Analysis

The regression was repeated after excluding London's 32 boroughs.

| Metric | With London | Without London |
|--------|------------:|---------------:|
| Total observations | 294 | 262 |
| Training observations | 235 | 209 |
| Testing observations | 59 | 53 |
| Test R² | 0.698 | 0.718 |

### Feature Importance Comparison

| Predictor Removed | With London | Without London |
|-------------------|------------:|---------------:|
| Region | +£56.47 | +£44.39 |
| Annual Earnings | +£29.63 | +£31.53 |
| Crowding | +£1.56 | +£7.70 |

The measured predictive contribution of crowding increased approximately fivefold after excluding London.

One possible explanation is that the opposing relationships between crowding and rental prices inside and outside London partially offset one another in the combined model.

The two models use different test samples and random seeds. Their performance comparison should therefore be interpreted cautiously.

## 12. Key Findings

- Region was the strongest predictor among the three factors examined.
- Median annual earnings demonstrated a positive association with rental prices.
- Total population alone explained approximately 1% of rental price variation.
- Accounting for bedroom supply increased the standalone R² to 0.32.
- Crowding contributed limited additional predictive information after controlling for region and earnings.
- The full regression model explained approximately 70% of rental price variation across unseen authorities.
- London exhibited a different relationship between crowding and rental prices from the rest of England.

## 13. Real-World Applications

### Housing Market Benchmarking

The model provides a benchmark for comparing observed rental prices against expected rental prices based on regional and socioeconomic characteristics.

### Housing Affordability Research

The findings help researchers investigate associations between local earnings, housing capacity and rental affordability.

### Urban Planning and Policymaking

The analysis can help identify areas requiring further investigation into housing availability, infrastructure and regional economic conditions.

### Relocation and Financial Planning

The model can provide preliminary area-level rental estimates when reliable rental information is unavailable.

Current property listings remain necessary for individual accommodation decisions.

## 14. Limitations

- **Cross-sectional data:** The analysis covers one financial year, limiting conclusions about changes over time.
- **Aggregated observations:** Local authority averages may conceal differences between neighbourhoods and individual properties.
- **Bedroom estimation:** Properties with unknown bedroom counts were excluded from estimated housing capacity.
- **Workplace-based earnings:** Individuals may work and reside in different local authorities.
- **Omitted variables:** Transport accessibility, property characteristics, vacancy rates and local amenities were not included.
- **Regional heterogeneity:** A common regression coefficient may inadequately capture differences between regional housing markets.
- **Causality:** Observational associations cannot establish causal relationships.

## 15. Future Improvements

- Introduce interaction terms between region and crowding.
- Develop and evaluate a separate London-specific model.
- Incorporate residential earnings and household income.
- Include transport accessibility and proximity to employment centres.
- Investigate housing vacancy rates and rental property availability.
- Compare linear regression with Random Forest and gradient boosting models.
- Conduct spatial cross-validation using geographically grouped observations.
- Extend the analysis across multiple financial years.
- Develop prediction intervals to quantify uncertainty.

## 16. Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical computation |
| Matplotlib | Data visualisation |
| Scikit-learn | Regression modelling and validation |
| OpenPyXL | Excel file processing |
| ODFPy | OpenDocument spreadsheet processing |
| Jupyter Notebook | Interactive development |
| Google Colab | Collaborative notebook execution |
| GitHub | Version control and collaboration |

## 17. Getting Started

### Clone the Repository

```bash
git clone https://github.com/ChenXiWu-G1tHub/DataScienceProject_Team8.git
cd DataScienceProject_Team8
