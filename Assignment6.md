
## Probability Density Function (PDF)

A Probability Density Function (PDF) is a mathematical function used to describe the distribution of a continuous random variable. It shows how the values of a variable are spread over a particular range and indicates where values are more or less likely to occur. In a PDF, the height of the curve represents probability density, not the probability itself. The probability of a variable falling within a specific interval is calculated by finding the area under the curve between two values. The total area under the entire curve is always equal to 1, which represents 100% probability. A PDF is commonly used in statistics, probability theory, and machine learning to understand continuous data distributions.

### Key Properties of PDF

1. **Non-negative:** The PDF value can never be negative.
2. **Total Area:** The total area under the curve is always equal to 1.
3. **Continuous Data:** It is used for continuous random variables such as height, weight, and temperature.
4. **Probability:** The area under the curve between two points represents the probability of a value falling within that interval.
5. **Single Point Probability:** The probability of a continuous variable having one exact value is always zero.

### Formula

For a continuous random variable X:

$$
P(a \leq X \leq b)=\int_a^b f(x)\,dx
$$

Where:
- `f(x)` = Probability Density Function
- `a` = Lower limit
- `b` = Upper limit
- `P` = Probability

### Example

Suppose we want to find the probability that a student's height is between 160 cm and 170 cm. A PDF can help calculate this probability by finding the area under the distribution curve between 160 cm and 170 cm.

**In simple words:** PDF describes how continuous data is distributed, and the area under its curve tells us the probability of values falling within a particular range.
