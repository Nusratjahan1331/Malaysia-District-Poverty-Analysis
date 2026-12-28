# Malaysia District-Level Poverty Analysis (2022)

## Project Overview

This project explores district-level poverty patterns and socioeconomic factors across Malaysia using data from 160 administrative districts for the year 2022.

The main purpose of this project is to investigate the relationship between poverty rates and key socioeconomic indicators, including household income, household expenditure, and income inequality. It also evaluates how well statistical regression models can explain and predict district-level poverty rates.

The project combines data cleaning, exploratory data analysis (EDA), statistical analysis, regression modelling, and interactive data visualization using SAS Programming, SAS Enterprise Guide, and Microsoft Power BI.

## Research Objective

The primary research question is:

**Which socioeconomic factors are associated with district-level poverty rates in Malaysia, and how well can we predict poverty rates using these factors?**

The specific objectives are:

- To explore the distribution of poverty rates across Malaysian districts.
- To examine differences in household income and expenditure.
- To investigate the relationship between poverty and income inequality.
- To measure the correlations between poverty rates and socioeconomic indicators.
- To develop simple and multiple linear regression models.
- To compare the explanatory performance of the regression models.
- To present the findings through interactive Power BI dashboards.

## Dataset Information

**Data Source:** OpenDOSM – Malaysia's Open Data Portal  
**Publisher:** Department of Statistics Malaysia (DOSM)  
**Dataset:** Household Income and Expenditure: Administrative Districts (HIES 2022)  
**Reference Year:** 2022  
**Geographical Coverage:** 160 administrative districts in Malaysia.

### Dataset Variables

The analysis focuses on the following variables:

| Variable | Description |
|---|---|
| poverty | District-level poverty rate |
| income_mean | Mean household income |
| income_median | Median household income |
| expenditure_mean | Mean household expenditure |
| gini | Gini coefficient measuring income inequality |
| state | Malaysian state |
| district | Administrative district |

**Dataset Source:** https://open.dosm.gov.my/data-catalogue/hies_district

**Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0). Please refer to the original source for attribution and licence details.

## Tools and Technologies

The following tools were used throughout the project:

- **SAS Programming:** Data cleaning, preparation, and statistical analysis.
- **SAS Enterprise Guide:** Exploratory data analysis, correlation analysis, and regression modelling.
- **Microsoft Power BI:** Interactive dashboards, data visualization, and presentation of analytical findings.
- **CSV:** Data storage and exchange between analytical tools.

## Project Workflow

### 1. Data Collection

The original dataset was downloaded from OpenDOSM, Malaysia's official open data portal.

The dataset contains district-level socioeconomic indicators for 2022.

### 2. Data Cleaning and Preparation

SAS Programming was used to prepare the dataset for analysis.

The preparation process included:

- Reviewing the dataset structure and variable types.
- Checking data consistency and completeness.
- Preparing relevant variables for statistical analysis.
- Organizing the cleaned dataset for further analysis.

The cleaned dataset was subsequently exported as a CSV file for use in Power BI.

### 3. Exploratory Data Analysis (EDA)

Exploratory data analysis was performed using SAS Enterprise Guide to understand the distribution and characteristics of the variables.

The analysis focused on:

- Poverty rate distribution.
- Household income patterns.
- Household expenditure patterns.
- Income inequality across districts.
- Descriptive statistical measures.

### 4. Correlation Analysis

Correlation analysis was conducted to examine the direction and strength of the relationships between poverty rates and selected socioeconomic indicators.

The Pearson correlation coefficients were used to summarize these relationships.

### 5. Regression Analysis

Two regression models were developed.

**Simple Linear Regression**

The simple linear regression model examined the relationship between mean household expenditure and district-level poverty rates.

**Multiple Linear Regression**

The multiple regression model examined the combined relationship between mean household income, mean household expenditure, Gini coefficient, and poverty rates.

The coefficient of determination (R²) was used to evaluate the explanatory performance of the models.

### 6. Power BI Dashboard Development

Microsoft Power BI was used to develop interactive dashboards to communicate the analytical results.

The dashboards present poverty patterns, socioeconomic relationships, and regression model performance.

## Key Findings

### 1. Poverty Rate Distribution

- The average district-level poverty rate was **12.11%**.
- The median poverty rate was **9.05%**.
- The standard deviation was **10.03 percentage points**.

These results indicate variation in poverty rates across Malaysian districts.

### 2. Correlation Analysis

The following Pearson correlation coefficients were observed:

| Socioeconomic Factor | Correlation (r) |
|---|---:|
| Mean Household Income | -0.557 |
| Median Household Income | -0.600 |
| Mean Household Expenditure | -0.621 |
| Gini Coefficient | +0.363 |

**Interpretation:**

- Mean household expenditure had the strongest negative correlation with poverty rates among the four examined indicators.
- Mean and median household income also showed negative relationships with poverty.
- The Gini coefficient showed a positive relationship with poverty rates.

These findings describe associations and do not establish causation.

### 3. Simple Linear Regression

A simple linear regression model was developed using mean household expenditure as the predictor variable.

**Regression Equation:**

Predicted Poverty Rate (%) = 32.741 − (0.00540 × Mean Household Expenditure)

**Model Performance:**

- R² = 0.3858
- Adjusted R² = 0.3819
- F-statistic = 99.23
- p-value < 0.0001

**Interpretation:**

The model explained approximately **38.58% of the variation** in district-level poverty rates.

At a hypothetical mean monthly household expenditure of RM 4,000, the model predicted a poverty rate of approximately **11.14%**.

### 4. Multiple Linear Regression

A multiple linear regression model was developed using mean household income, mean household expenditure, and the Gini coefficient as explanatory variables.

**Regression Equation:**

Predicted Poverty Rate (%) = 2.196 − (0.000102 × Mean Income) − (0.00513 × Mean Expenditure) + (87.687 × Gini)

**Model Performance:**

- R² = 0.5041
- Adjusted R² = 0.4946
- F-statistic = 52.87
- p-value < 0.0001

**Interpretation:**

The multiple regression model explained approximately **50.41% of the variation** in district-level poverty rates.

The model demonstrated greater explanatory power than the simple linear regression model.

Mean household expenditure and the Gini coefficient were statistically significant predictors in the fitted model, while mean household income was not statistically significant at the 5% level.

**Statistical Note:** The regression diagnostics indicated potential issues with residual normality, non-linearity, and heteroscedasticity. Therefore, the model results should be interpreted with appropriate caution.

## Power BI Dashboards

### Dashboard 1: District-Level View of Poverty in Malaysia

This dashboard provides an overview of district-level poverty and socioeconomic indicators.

It focuses on:

- Poverty rate distribution.
- Household income.
- Household expenditure.
- Income inequality.
- District and state-level comparisons.

**[View Dashboard 1 – Overview](https://github.com/Nusratjahan1331/Malaysia-District-Poverty-Analysis/blob/main/Overview_dashboard.png)**

### Dashboard 2: Poverty Relationships & Prediction Dashboard

This dashboard focuses on the statistical relationships and regression model results.

It presents:

- Relationship between poverty rates and mean household expenditure.
- Correlation of socioeconomic factors with poverty rates.
- Comparison of simple and multiple regression model performance.
- Annual Expenditure Based Prediction of Poverty Parameter.

**[View Dashboard 2 – Prediction & Relationship](https://github.com/Nusratjahan1331/Malaysia-District-Poverty-Analysis/blob/main/Prediction%26%20Relationship_dashboard.png)**

## Project Limitations

Although the analysis provides useful insights into district-level socioeconomic patterns, several limitations should be considered:

- The analysis uses cross-sectional data from 2022.
- Correlation does not establish causation.
- Regression models explain only part of the variation in poverty rates.
- Regression diagnostics indicate that some model assumptions may not be fully satisfied.
- The predicted poverty rate is a model-based estimate, not an observed poverty rate or an official forecast.

Further analysis using additional years and socioeconomic variables could provide a more comprehensive understanding of poverty patterns.

## Conclusion

This project demonstrates how statistical programming, exploratory data analysis, regression modelling, and business intelligence tools can be combined to investigate socioeconomic issues.

By analysing district-level data from OpenDOSM, the project identifies important associations between poverty rates, household income, expenditure, and income inequality across Malaysia.

The integration of SAS and Power BI provides both statistical evidence and interactive visualizations, demonstrating a practical application of data analytics in understanding real-world socioeconomic challenges.

## Author

**Nusrat Jahan**

MSc in Data Analysis  
Universiti Utara Malaysia (UUM)

**Project Area:** Data Analytics | Statistical Analysis | Regression Modelling | Data Visualization

## Acknowledgement

Special acknowledgement to the Department of Statistics Malaysia (DOSM) for providing publicly accessible socioeconomic data through OpenDOSM, which made this analysis possible.
