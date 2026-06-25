# Sleep, Physical Activity & Stress: A Statistical Analysis

An end-to-end statistical analysis investigating whether sleep duration and physical activity level are significant predictors of stress among adults — combining descriptive, inferential, and predictive analytics in Python.

## Analytical Statement

*"Physical activity levels and sleep duration are significant predictors of stress levels among adults."*

## Dataset

[Sleep Health and Lifestyle Dataset](https://www.kaggle.com/datasets/uom190346a/sleep-health-and-lifestyle-dataset) (Kaggle) — 374 records, 13 variables including sleep duration, physical activity level, stress level, occupation, and BMI category.

## Methods

- **Data Cleaning:** Missing value imputation, duplicate and outlier checks
- **Feature Engineering:** Binned categorical variables (Low/Moderate/High) for group-based testing
- **Descriptive Analytics:** Summary statistics, skewness/kurtosis, distribution visualization, grouped means by occupation
- **Inferential Analytics:** Pearson correlation, one-way ANOVA, hypothesis testing
- **Predictive Analytics:** OLS regression with multicollinearity diagnostics (VIF), Linear Regression vs. Random Forest comparison, 5-fold cross-validation, feature importance analysis

## Key Findings

- **Sleep duration** showed a strong, statistically significant negative correlation with stress (r = -0.811, p < 0.001), confirmed across every method tested.
- **Physical activity** showed no significant *linear* correlation with stress (r = -0.034, p = 0.51) — but ANOVA revealed a statistically significant **non-linear, U-shaped relationship** (p < 0.001): stress was lowest at moderate activity levels and higher at both extremes. This pattern was invisible to correlation analysis alone.
- A **suppression effect** emerged in regression: physical activity became a significant positive predictor only after controlling for sleep duration.
- **Random Forest substantially outperformed Linear Regression** on held-out test data (R² = 0.893 vs. 0.708; MAE = 0.295 vs. 0.789), attributable to its ability to model the non-linear activity-stress relationship.
- Feature importance confirmed sleep duration as the dominant predictor (**91.7%**) versus physical activity (8.3%).
- **Limitation identified:** Cross-validation revealed high variance (R² std. dev. of ±0.43–0.47), traced to severe occupation group imbalance in the dataset (1 to 73 observations per group) — a finding that nuances the apparent strength of the single train/test split result.

## Conclusion

The analytical statement is **partially supported**. Sleep duration is a robust, consistent predictor of stress across all methods. Physical activity's relationship with stress is real but non-linear and comparatively minor — a relationship that would have been missed entirely if only one statistical method (e.g., correlation) had been used. This project demonstrates the value of triangulating multiple complementary techniques rather than relying on a single test.

## Tools

Python · pandas · NumPy · SciPy · statsmodels · scikit-learn · matplotlib · seaborn

## Repository Structure

```
├── analysis.ipynb    # Full analysis notebook
├── data/
│   └── Sleep_health_and_lifestyle_dataset.csv
└── README.md
```
