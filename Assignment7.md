## Point-Biserial Correlation

Point-Biserial Correlation is a statistical method used to measure the strength and direction of the relationship between one **continuous variable** and one **dichotomous variable** (a variable with only two categories, such as yes/no, pass/fail, or male/female). It is a special form of Pearson correlation used when one variable has two possible values and the other is numerical. The correlation coefficient ranges from -1 to +1, indicating the direction and strength of the relationship.

### Key Properties

1. **Two Types of Variables:** It is used when one variable is continuous and the other has exactly two categories.
2. **Range:** Its value lies between -1 and +1.
3. **Positive Correlation:** A positive value indicates that one category tends to have higher numerical values than the other.
4. **Negative Correlation:** A negative value indicates that one category tends to have lower numerical values than the other.
5. **No Correlation:** A value close to 0 indicates little or no linear relationship.
6. **Special Case of Pearson Correlation:** It is mathematically equivalent to Pearson correlation when the two-category variable is coded as 0 and 1.

### Formula

$$
r_{pb}=\frac{M_1-M_0}{s_y}\sqrt{pq}
$$

Where:
- `r_pb` = Point-Biserial Correlation Coefficient
- `M₁` = Mean of the continuous variable for category 1
- `M₀` = Mean of the continuous variable for category 0
- `sᵧ` = Standard deviation of the continuous variable
- `p` = Proportion of observations in category 1
- `q` = Proportion of observations in category 0

### Example

Suppose we want to examine the relationship between **exam results (pass/fail)** and **students' study hours**. Exam results have two categories (pass and fail), while study hours are numerical. Point-Biserial Correlation can measure whether students who pass tend to study more hours than students who fail.

**In simple words:** Point-Biserial Correlation measures the relationship between a numerical variable and a variable that has only two categories.
