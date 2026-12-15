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

## 5. Numerical Example

**Question:** Calculate the point biserial correlation between study group (Studied/Not Studied) and examination marks of 10 students.

| Student | Study Group | Code ($X$) | Marks ($Y$) |
| :-: | --- | :-: | :-: |
| 1 | Studied | 1 | 80 |
| 2 | Studied | 1 | 75 |
| 3 | Studied | 1 | 85 |
| 4 | Studied | 1 | 70 |
| 5 | Studied | 1 | 90 |
| 6 | Not Studied | 0 | 50 |
| 7 | Not Studied | 0 | 55 |
| 8 | Not Studied | 0 | 45 |
| 9 | Not Studied | 0 | 60 |
| 10 | Not Studied | 0 | 40 |

### Step 1: Calculate the group means

Mean of Group 1 (Studied):

$$
M_1 = \frac{80 + 75 + 85 + 70 + 90}{5} = \frac{400}{5} = 80
$$

Mean of Group 0 (Not Studied):

$$
M_0 = \frac{50 + 55 + 45 + 60 + 40}{5} = \frac{250}{5} = 50
$$

### Step 2: Calculate $p$ and $q$

$$
p = \frac{n_1}{n} = \frac{5}{10} = 0.5
$$

$$
q = \frac{n_0}{n} = \frac{5}{10} = 0.5
$$

### Step 3: Calculate the standard deviation

Overall mean of marks:

$$
\bar{Y} = \frac{400 + 250}{10} = 65
$$

| Marks ($Y$) | $Y - \bar{Y}$ | $(Y - \bar{Y})^2$ |
| :-: | :-: | :-: |
| 80 | 15 | 225 |
| 75 | 10 | 100 |
| 85 | 20 | 400 |
| 70 | 5 | 25 |
| 90 | 25 | 625 |
| 50 | -15 | 225 |
| 55 | -10 | 100 |
| 45 | -20 | 400 |
| 60 | -5 | 25 |
| 40 | -25 | 625 |
| **Total** | **0** | **2750** |

$$
S_y = \sqrt{\frac{\sum (Y - \bar{Y})^2}{n}} = \sqrt{\frac{2750}{10}} = \sqrt{275} = 16.583
$$

### Step 4: Apply the formula

$$
r_{pb} = \frac{M_1 - M_0}{S_y}\sqrt{pq}
$$

$$
r_{pb} = \frac{80 - 50}{16.583}\sqrt{0.5 \times 0.5}
$$

$$
r_{pb} = \frac{30}{16.583} \times 0.5 = 1.809 \times 0.5
$$

$$
r_{pb} = 0.9045
$$

> **Final Answer:** $r_{pb} \approx +0.905$

### Step 5: Check using the alternative form

$$
s_y = \sqrt{\frac{2750}{9}} = 17.480
$$

$$
r_{pb} = \frac{30}{17.480}\sqrt{\frac{5 \times 5}{10 \times 9}} = 1.716 \times 0.527 = 0.9045
$$

The same value is obtained, so the answer is correct.

---

## 6. Interpretation

### Meaning of the sign

| Value | Meaning |
| --- | --- |
| Positive $r_{pb}$ | Group 1 has a **higher** mean than group 0 |
| Negative $r_{pb}$ | Group 1 has a **lower** mean than group 0 |
| $r_{pb} = 0$ | Both groups have the **same** mean |

> **Note:** The sign depends on which group is coded as 1. Swapping the codes changes only the sign, not the strength.

### Strength of the relationship

| Value of $\lvert r_{pb} \rvert$ | Strength |
| :-: | --- |
| 0.00 – 0.09 | Negligible |
| 0.10 – 0.29 | Weak |
| 0.30 – 0.49 | Moderate |
| 0.50 – 1.00 | Strong |

### Result of the example

- $r_{pb} = +0.905$ shows a **strong positive** relationship between studying and examination marks.
- Students who studied scored **higher marks on average** (80) than students who did not study (50).
- **Coefficient of determination:** $r_{pb}^2 = 0.818$, so about **81.8%** of the variation in marks is explained by whether a student studied or not.

---

## 7. Testing Significance

To check whether the correlation is statistically significant, a **t-test** is used:

$$
t = r_{pb}\sqrt{\frac{n - 2}{1 - r_{pb}^2}}
$$

with degrees of freedom $df = n - 2$.

**For the example:**

$$
t = 0.9045\sqrt{\frac{10 - 2}{1 - 0.818}} = 0.9045 \times \sqrt{44} = 6.00
$$

- Degrees of freedom $= 10 - 2 = 8$
- Critical value at the 5% level (two-tailed) $= 2.306$
- Since $6.00 > 2.306$, the correlation is **statistically significant**.
