# Analysis of Variance (ANOVA)

## 1. Introduction
ANOVA stands for **Analysis of Variance**. It is a statistical technique used to compare the means of three or more groups to determine whether there is a significant difference between them.

It helps identify whether the differences between group averages are statistically significant or occur due to random variation.

## 2. Types of ANOVA

### 1. One-Way ANOVA
One-way ANOVA is used when there is only one independent variable (factor) with three or more groups.

**Example:** Comparing students' marks using three different teaching methods.

### 2. Two-Way ANOVA
Two-way ANOVA is used when there are two independent variables (factors) that may affect a dependent variable.

**Example:** Studying the effect of teaching methods and study hours on students' marks.

## 3. Hypotheses of ANOVA

ANOVA uses two hypotheses:

- **Null Hypothesis (H₀):** All group means are equal.
- **Alternative Hypothesis (H₁):** At least one group mean is significantly different.

Mathematically,

H₀: μ₁ = μ₂ = μ₃

H₁: At least one mean is different.

## 4. ANOVA Formula

The main test statistic used in ANOVA is:

**F = MSB / MSW**

Where:

- **MSB:** Mean Square Between Groups
- **MSW:** Mean Square Within Groups
- **F:** F-statistic

The F-ratio measures the variation between groups relative to the variation within groups.

## 5. ANOVA Table

| Source of Variation | Sum of Squares | Degrees of Freedom | Mean Square | F-value |
|---|---|---|---|---|
| Between Groups | SSB | k - 1 | SSB / (k - 1) | MSB / MSW |
| Within Groups | SSW | N - k | SSW / (N - k) | - |
| Total | SST | N - 1 | - | - |

Where:

- **SSB:** Sum of Squares Between Groups
- **SSW:** Sum of Squares Within Groups
- **SST:** Total Sum of Squares
- **k:** Number of groups
- **N:** Total number of observations

## 6. Decision Rule

The decision is made by comparing the calculated F-value with the critical F-value.

- If F calculated > F critical, reject the null hypothesis (H₀).
- If F calculated ≤ F critical, fail to reject the null hypothesis (H₀).

Using the p-value approach:

- If p-value < 0.05, reject H₀.
- If p-value ≥ 0.05, fail to reject H₀.

## 7. Assumptions of ANOVA

1. Observations should be independent.
2. Data should be approximately normally distributed within each group.
3. Variances should be approximately equal across groups.

## 8. Applications of ANOVA

ANOVA is commonly used in:

- Education: Comparing students' examination results.
- Healthcare: Comparing the effectiveness of different medicines.
- Business: Comparing sales performance.
- Manufacturing: Comparing the performance of different machines.
- Agriculture: Comparing crop yields using different fertilizers.

## 9. Conclusion

ANOVA is an important statistical technique used to determine whether there are significant differences between the means of three or more groups. It uses the F-test to compare between-group variation and within-group variation.

**Key Point:** ANOVA compares group means using variance, and its main test statistic is the F-ratio.
