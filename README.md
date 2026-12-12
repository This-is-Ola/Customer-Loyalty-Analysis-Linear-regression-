# Customer-Loyalty-Analysis-Linear-regression-
This project investigates the factors associated with customer loyalty using statistical analysis and linear regression.

# Customer Loyalty Analysis Using Linear Regression

## 1. Project Overview

The analysis examines three independent variables against Loyalty:

- Product Quality
- Brand Awareness
- Negative Publicity

The objective is to understand how these variables relate to customer loyalty, assess their individual and combined explanatory power, and identify findings that could inform business decisions.

**Dataset size:** 1,711 observed.

## 2. Analytical Approach

The analysis followed these stages:

1. Descriptive Statistics
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Correlation Analysis
5. Individual Simple Linear Regression Models
6. Multiple Linear Regression
7. Model Evaluation
8. Model Experimentation and Comparison
9. Model Selection
10. Business Recommendations

## 3. Correlation Analysis

The correlation analysis provided an initial understanding of the relationships between the independent variables and customer loyalty.

Key observations:

- **Product Quality:** Demonstrated the strongest positive correlation with customer loyalty.
- **Negative Publicity:** Showed a negative relationship with customer loyalty.
- **Brand Awareness:** Demonstrated a relatively weak positive correlation with customer loyalty.

The correlation analysis also indicated no obvious evidence of severe multicollinearity between the independent variables. This supported proceeding with the multiple regression analysis.

## 4. Simple Linear Regression

Individual regression models were developed to examine each independent variable against customer loyalty separately.

### Product Quality

- R-squared: 0.508
- The model explained approximately 50.8% of the variation in customer loyalty.
- Product quality demonstrated a statistically significant positive relationship with customer loyalty (p < 0.001).

### Brand Awareness

- R-squared: 0.033
- The model explained approximately 3.3% of the variation in customer loyalty.
- Brand awareness had a positive and statistically significant relationship with customer loyalty (p < 0.001), despite its relatively low explanatory power.

This demonstrates that statistical significance and explanatory power are not the same.

### Negative Publicity

Negative publicity demonstrated a negative relationship with customer loyalty. This suggests that increases in negative publicity are associated with decreases in customer loyalty.

## 5. Multiple Linear Regression

A multiple linear regression model was developed using all three independent variables to examine their relationships with customer loyalty simultaneously.

### Full Model Results

| Metric | Result |
|---|---:|
| Observations | 1,711 |
| R-squared | 0.598 |
| Adjusted R-squared | 0.597 |
| F-statistic | 846.6 
| prob F- statistics | 0.00

### Regression Coefficients

| Variable | Coefficient | P-value |
|---|---:|---:|
| Intercept | 1.8651 | <0.001 |
| Product Quality | 6.0231 | <0.001 |
| Brand Awareness | 0.4532 | <0.001 |
| Negative Publicity | -1.7301 | <0.001 |

<img width="554" height="454" alt="regression 2" src="https://github.com/user-attachments/assets/a81fa690-84e2-47bc-be67-b67e6d24e17c" />


<img width="554" height="454" alt="regression 1" src="https://github.com/user-attachments/assets/45e2422f-3d54-4b04-913e-dc8d9df0729c" />

<img width="554" height="454" alt="regression 3" src="https://github.com/user-attachments/assets/a9ae445b-342f-4e98-80a6-32300dc889a3" />


### Model Interpretation

The full regression model(R2) explained approximately 59.8% of the variation in customer loyalty.

Product quality had the strongest positive coefficient, while brand awareness had the smallest positive coefficient. Negative publicity had a negative coefficient.

The results suggest that all three variables have statistically significant relationships with customer loyalty when considered together.

## 6. Model Observations

Visual inspection of the relationships between the variables raised the possibility of non-linearity.

In particular:

- Product Quality versus Loyalty showed signs of a non-linear relationship.
- Negative Publicity versus Loyalty also appeared to show non-linear patterns.

These observations suggest that a straight-line model may not fully capture the relationships within the dataset.

Non-linearity is one possible explanation for some of the variation left unexplained by the regression model. However, further investigation would be needed to establish its contribution.

## 7. Model Experimentation and Selection

Different predictor configurations were tested to investigate how removing variables affected the model.

A reduced model was developed by removing Negative Publicity.

| Metric | Full Model | Reduced Model |
|---|---:|---:|
| R-squared | 0.598 | 0.528 |
| Adjusted R-squared | 0.597 | 0.528 |
| RMSE | 0.72 | 0.77 |

The reduced model demonstrated lower explanatory power and a higher RMSE.

This suggests that removing Negative Publicity weakened the model's overall fit.

Based on the results, the full model was retained as the stronger explanatory model among the configurations tested.

## 8. Business Recommendations

The findings suggest that product quality should be a major priority for the company.

Product quality demonstrated the strongest positive relationship with customer loyalty and accounted for a substantial proportion of the variation in loyalty when examined individually.

The company should therefore prioritise maintaining and improving product quality.

Negative publicity should also be monitored and addressed because of its negative relationship with customer loyalty.

Although brand awareness showed a statistically significant positive relationship, its individual explanatory power was relatively low. Therefore, increasing brand awareness alone may not be sufficient to improve customer loyalty.

## 9. Conclusion and Reflection

The analysis progressed from descriptive statistics and exploratory data analysis to correlation analysis, individual regression models and multiple linear regression.

The modelling process provided an opportunity to examine both individual predictor relationships and their combined explanatory power.

The full multiple regression model explained approximately 59.8% of the variation in customer loyalty. Model experimentation also demonstrated that removing Negative Publicity reduced the model's explanatory performance.

Overall, the findings highlight the importance of product quality in understanding customer loyalty while also identifying negative publicity and brand awareness as relevant factors.
