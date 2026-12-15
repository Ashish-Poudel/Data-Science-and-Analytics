# Linear Regression Using R² Score

## 1. Introduction

Linear Regression is a supervised machine learning and statistical technique used to find the relationship between independent and dependent variables.

It is mainly used to predict continuous numerical values, such as house prices, student marks, sales, and salaries.

- **Independent Variable (X):** The variable used to make predictions.
- **Dependent Variable (Y):** The variable whose value we want to predict.

## 2. Types of Linear Regression

### 1. Simple Linear Regression
Uses one independent variable to predict one dependent variable.

### 2. Multiple Linear Regression
Uses two or more independent variables to predict one dependent variable.

## 3. Linear Regression Formula

The equation of a simple linear regression line is:

\[
\hat{Y} = a + bX
\]

Where:

- **Ŷ:** Predicted value of Y
- **a:** Intercept
- **b:** Slope (regression coefficient)
- **X:** Independent variable

### Formula for Slope (b)

\[
b = \frac{n\sum XY-\sum X\sum Y}
{n\sum X^2-(\sum X)^2}
\]

### Formula for Intercept (a)

\[
a = \frac{\sum Y-b\sum X}{n}
\]

## 4. R² Score (Coefficient of Determination)

R² score is used to measure how well a linear regression model fits the given data.

It tells us how much of the variation in the dependent variable is explained by the independent variable.

### R² Formula

\[
R^2 = 1-\frac{SS_{res}}{SS_{tot}}
\]

Where:

- **SSres:** Sum of Squared Residuals
- **SStot:** Total Sum of Squares

\[
SS_{res} = \sum(Y-\hat{Y})^2
\]

\[
SS_{tot} = \sum(Y-\bar{Y})^2
\]

Where:

- **Y:** Actual value
- **Ŷ:** Predicted value
- **Ȳ:** Mean of actual values

### Interpretation of R² Score

- **R² = 1:** Perfect fit.
- **R² = 0:** Model explains no variation beyond predicting the mean.
- **R² close to 1:** Strong explanatory power.
- **R² close to 0:** Weak explanatory power.
- **R² < 0:** Model performs worse than predicting the mean on the evaluated dataset.

## 5. Numerical Example

Consider the following actual and predicted marks:

| Actual (Y) | Predicted (Ŷ) |
|---:|---:|
| 50 | 52 |
| 55 | 56 |
| 65 | 63 |
| 70 | 72 |
| 80 | 77 |

### Step 1: Calculate Mean of Actual Values

\[
\bar{Y} = \frac{50+55+65+70+80}{5}
\]

\[
\bar{Y} = \frac{320}{5}=64
\]

### Step 2: Calculate SSres

\[
SS_{res} = \sum(Y-\hat{Y})^2
\]

\[
=(50-52)^2+(55-56)^2
\]

\[
+(65-63)^2+(70-72)^2+(80-77)^2
\]

\[
=4+1+4+4+9
\]

\[
SS_{res}=22
\]

### Step 3: Calculate SStot

\[
SS_{tot} = \sum(Y-\bar{Y})^2
\]

\[
=(50-64)^2+(55-64)^2
\]

\[
+(65-64)^2+(70-64)^2+(80-64)^2
\]

\[
=196+81+1+36+256
\]

\[
SS_{tot}=570
\]

### Step 4: Calculate R² Score

\[
R^2=1-\frac{SS_{res}}{SS_{tot}}
\]

\[
=1-\frac{22}{570}
\]

\[
=1-0.0386
\]

\[
\boxed{R^2=0.9614}
\]

### Result

\[
R^2=96.14\%
\]

The model explains approximately **96.14% of the variation in the actual marks**.

This indicates a strong fit for the given example dataset.

## 5. Applications of Linear Regression

1. Predicting student examination marks.
2. Predicting house prices.
3. Forecasting sales and business revenue.
4. Predicting employee salaries.
5. Studying relationships between variables.
6. Analyzing business and economic trends.

## 6. Advantages of Linear Regression

- Simple and easy to understand.
- Easy to implement.
- Helps identify relationships between variables.
- Useful for predicting continuous numerical values.
- R² score helps evaluate model fit.

## 7. Limitations of Linear Regression

- Assumes a linear relationship between variables.
- Sensitive to outliers.
- May perform poorly when relationships are nonlinear.
- Results can be affected by multicollinearity in multiple regression.

## 8. Conclusion

Linear Regression is an important statistical and machine learning technique used to predict continuous numerical values.

R² score (Coefficient of Determination) helps evaluate how well the regression model explains the variation in the dependent variable.

A higher R² score generally indicates a better model fit, but it does not guarantee good performance on unseen data.

**Key Point:** Linear Regression predicts numerical values using a best-fitting straight line, while R² score measures how much variation in the target variable is explained by the model.
