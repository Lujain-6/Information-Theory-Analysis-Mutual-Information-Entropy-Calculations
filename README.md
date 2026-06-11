# Information Measurement Tool 📊🧠
### Information Theory & Statistical Data Analysis Project

This repository contains a Python-based implementation for measuring and analyzing fundamental metrics in Information Theory. Using a localized matrix configuration (e.g., analyzing the association between Gender and Computer Preference), the pipeline calculates **Joint Entropy**, **Marginal Entropies**, **Conditional Entropies**, and **Mutual Information (MI)**.

---

## 📌 Theoretical Framework & Core Formulas

The project models the information flow and dependency between two discrete random variables, $X$ (e.g., Computer Type) and $Y$ (e.g., Gender), using a contingency matrix:

### 1. Entropy $H(X)$ & $H(Y)$
Measures the individual uncertainty or average information content contained within each separate variable.
$$H(Y) = -\sum P(y) \log_2 P(y)$$

### 2. Joint Entropy $H(X, Y)$
Quantifies the total uncertainty combined across both random variables simultaneously.
$$H(X, Y) = -\sum \sum P(x, y) \log_2 P(x, y)$$

### 3. Conditional Entropy $H(X|Y)$ & $H(Y|X)$
Measures the amount of uncertainty remaining in one variable given that the outcome of the other variable is fully known.
$$H(Y|X) = H(X, Y) - H(X)$$

### 4. Mutual Information $I(X; Y)$
Measures the amount of information that can be obtained about one random variable through observing the other. It acts as a non-linear statistical correlation metric.
$$I(X; Y) = \sum \sum P(x, y) \log_2 \left( \frac{P(x, y)}{P(x)P(y)} \right)$$

---

## 🛠️ Tech Stack & Dependencies
The analytics engine is constructed using fundamental mathematical and statistical computing packages in Python:

* **NumPy:** For high-performance 2D matrix array processing, summation limits, and vectorized statistical indexing.
* **SciPy (`scipy.stats.entropy`):** Used to perform direct baseline verifications of mathematical entropy computations.

---

## 🚀 Execution Pipeline & Calculations
The Jupyter Notebook (`measureTheInformation (1).ipynb`) computes the mathematical properties through these structural milestones:

1. **Matrix Instantiation:** Loads the frequency distribution dataset (e.g., balancing Male vs Female preferences across PC and Mac architectures).
2. **Probability Space Normalization:** Divides each cell frequency by the absolute grand total summation to build the joint probability distribution table $P(X, Y)$.
3. **Marginal Vector Derivations:** Calculates row-wise and column-wise sums to isolate the individual probabilities $P(X)$ and $P(Y)$.
4. **Logarithmic Summation Loops:** * Loops through individual distribution indices to extract joint, conditional, and marginal entropy states.
   * Compares the division of joint factors against individual margins to calculate the final Mutual Information output in **bits**.

---

## 📂 Repository Structure
```text
├── measureTheInformation (1).ipynb  # Main Jupyter Notebook with matrix computations & logic
├── README.md                        # Detailed Project Documentation Guide
