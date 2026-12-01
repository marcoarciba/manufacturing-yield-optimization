# Scrap_Characterization - **Better algorithms cannot compensate for poor data quality.**
Statistical modeling project for steel scrap yield analysis using Multiple Linear Regression, PCA, PLS, Ridge, and Lasso. Focused on model diagnostics, data quality assessment, simulation, and predictive analytics within a real manufacturing environment.

# Manufacturing Yield Optimization & Process Analytics

# Executive Summary

This project investigates the relationship between raw material composition and production yield in a steel manufacturing environment.

Using statistical modeling, dimensionality reduction, and simulation-based validation, the analysis explores whether production outcomes can be explained and predicted from scrap composition while identifying the operational and data-quality factors that influence model performance.

Although predictive performance remained limited on real-world production data, the project revealed critical process and data-quality insights that support future optimization initiatives and improve confidence in manufacturing decision-making.


## Overview

This project focused on understanding and estimating the yield contribution of different scrap materials used in steel manufacturing. The objective was to determine whether production outcomes could be explained and predicted from the composition and characteristics of the scrap blend used in different steel formulations.

Beyond predictive performance, the project served as an opportunity to apply statistical modeling, dimensionality reduction, and data validation techniques in a real industrial environment.

---

## Business Problem

Steel production processes use different combinations of scrap materials as raw inputs. The goal of this project was to understand how variations in scrap composition affected the final production yield and to identify the variables that had the greatest impact on process performance.

A secondary objective was to evaluate whether predictive models could be used to estimate yield and support operational decision-making.

---

# Business Value

Understanding yield variability can have significant operational and financial implications in manufacturing environments.

Potential business benefits include:

- Improved raw material utilization.
- Improved production planning.
- Identification of high-variability material sources.
- Better understanding of process drivers.
- Support for yield optimization initiatives.
- Earlier identification of data quality issues affecting operational decisions.

---

# Operational Context

Yield performance directly impacts manufacturing efficiency, material utilization, production costs, and process stability.

The project was designed not only as a predictive exercise but also as an investigative framework to understand which process variables contribute most significantly to yield variation and where operational uncertainty originates.

---

## Methodology

The project followed a structured analytical workflow:

### 1. Data Understanding and Exploration

- Exploratory Data Analysis (EDA)
- Distribution analysis
- Variable profiling
- Missing value assessment
- Outlier identification

### 2. Feature Analysis

- Correlation analysis
- Multicollinearity assessment
- Variable reduction
- Feature selection

The original dataset contained approximately 25–26 variables. Multiple approaches were used to reduce complexity while preserving explanatory power.

### 3. Statistical Modeling

The following techniques were evaluated:

- Multiple Linear Regression (OLS)
- Principal Component Analysis (PCA)
- Partial Least Squares (PLS)
- Ridge Regression
- Lasso Regression

Models were developed using Python and Statsmodels, with a strong emphasis on interpretability and statistical validation.

---

## Model Evaluation

Several statistical diagnostics and performance indicators were analyzed throughout the project:

- R²
- Adjusted R²
- p-values
- Residual analysis
- Kurtosis
- Variable significance
- Multicollinearity indicators
- Model assumptions validation

Different model configurations were compared to identify the best balance between predictive performance and interpretability.

---

## Tools and Technologies

### Programming & Analytics

- Python
- Pandas
- NumPy
- Statsmodels
- Scikit-Learn
- Matplotlib

### Techniques

- Multiple Linear Regression
- PCA
- Partial Least Squares (PLS)
- Ridge
- Lasso
- Simulation-Based Validation

---

# Results

The analysis successfully identified meaningful relationships within the manufacturing process and generated valuable operational insights.

However, predictive performance remained limited when applied to real production data, with the best-performing models achieving R² values near 0.25.

Controlled simulation environments produced significantly stronger results, suggesting that the primary limitations were not algorithmic but instead related to:

- Data quality issues.
- Sampling inconsistencies.
- Measurement variability.
- Unobserved process factors.

These findings shifted the focus from model complexity toward process understanding and data quality improvement.

---

# Business Impact

The project demonstrated that improving manufacturing outcomes does not always require more complex models.

Key outcomes included:

✅ Identification of critical process variables.

✅ Detection of data quality limitations affecting model performance.

✅ Validation of statistical modeling assumptions.

✅ Improved understanding of yield variability.

✅ Support for future process optimization initiatives.

✅ Evidence that data quality improvement should precede model complexity increases.

The analysis provided a clearer understanding of where future investments in process monitoring, data collection, and operational controls could generate the greatest value.

---

## Key Learnings

One of the most valuable outcomes of this project was recognizing that model performance is often constrained more by data quality than by algorithm selection.

Key lessons included:

- The importance of validating statistical assumptions.
- Understanding the impact of multicollinearity.
- Balancing model complexity and interpretability.
- Using simulations to investigate unexplained behavior.
- Recognizing when business and operational processes become the primary source of uncertainty.

---

# Skills Demonstrated

## Manufacturing Analytics

- Yield Analysis
- Process Analytics
- Manufacturing Intelligence
- Operational Data Analysis

## Statistical Modeling

- Multiple Linear Regression
- PCA
- Partial Least Squares (PLS)
- Ridge Regression
- Lasso Regression

## Data Quality & Validation

- Model Diagnostics
- Data Quality Assessment
- Residual Analysis
- Statistical Assumption Testing

## Decision Support

- Root Cause Investigation
- Process Understanding
- Yield Optimization Analysis
- Data-Driven Recommendations
  
---

## Final Reflection

Although the final model was not suitable for deployment due to limitations in the underlying data, the project provided valuable insights into industrial statistical modeling and reinforced a fundamental principle of analytics:

**Better algorithms cannot compensate for poor data quality.**

Understanding the process, validating assumptions, and questioning the data proved to be just as important as building the model itself.

## Future Improvements

Potential next steps for this project include:

- Improved sampling strategies
- Enhanced data quality controls
- Additional process variables
- Non-linear modeling approaches
- Ensemble methods for comparison

---

## Author

Marco Arciba

**Senior Data Scientist | Forecasting, Decision Science, Industrial AI & Optimization**

*Turning Data into Business Decisions*
