# Randomized Algorithms in Numerical Linear Algebra (RandNLA)

## Project Overview

This project implements and analyzes **Randomized Algorithms** for solving large-scale **Least Squares** problems. As modern datasets grow exponentially in size ($m \gg n$), deterministic matrix factorization methods (like QR or SVD) with time complexity $\mathcal{O}(mn^2)$ become computationally prohibitive.

This repository explores **Row-Sampling techniques based on Importance Sampling**. By selecting a small subset of rows from the original matrix $A$ proportional to their squared Euclidean norms, we construct a smaller subspace that preserves the geometric structure of the original problem, allowing us to approximate the solution $x$ significantly faster with a bounded relative error.

### Problem Formulation
Given an overconstrained system where $A \in \mathbb{R}^{m \times n}$ and $b \in \mathbb{R}^{m}$ (with $m \gg n$), we seek to find:

$$ x_{opt} = \arg\min_{x} \|Ax - b\|_2 $$

The randomized approach approximates this by solving a reduced problem on a sub-sampled matrix $S$:

$$ \tilde{x} = \arg\min_{x} \|(SA)x - (Sb)\|_2 $$

Where $S$ is a scaling and sampling matrix constructed based on probabilities $p_i = \frac{\|A_{(i)}\|^2_2}{\|A\|^2_F}$.

## Project Structure

The project is organized as follows:
```text
randomized-linear-algebra-project/
├── doc/                    # Documentation files
│   └── report.pdf          # Final project report (Persian)
├── src/                    # Source code
│   └── randomized_nla.ipynb # Main Jupyter Notebook containing implementation & analysis
├── README.md               # Project overview and instructions
└── requirements.txt        # Python dependencies

## Key Features & Implementation

The implementation in `src/randomized_nla.ipynb` covers:

1.  **Synthetic Data Generation:**
-   Creates large, noisy, overdetermined linear systems to simulate real-world scenarios.
2.  **Exact Solver (Baseline):**
-   Uses `numpy.linalg.lstsq` (SVD-based) to find the ground truth solution.
3.  **Randomized Solver:**
-   **Norm Computation:** Calculates row norms efficiently.
-   **Probability Distribution:** Computes importance sampling probabilities $p_k$.
-   **Sampling & Rescaling:** Selects indices and rescales rows by $1/\sqrt{r p_k}$ to ensure the estimator is unbiased.
4.  **Experimental Analysis:**
-   **Accuracy:** Measures Relative Error $\frac{\|x_{opt} - x_{rand}\|}{\|x_{opt}\|}$.
-   **Scalability:** Benchmarks runtime against matrix size ($m$).
-   **Convergence:** Analyzes the effect of sample size ($r$) on error reduction.

## Installation & Usage

### Prerequisites
Ensure you have Python 3.8+ installed.

### Setup
1.  **Clone the repository:**

```bash
    git clone https://github.com/yourusername/randomized-nla-project.git
    cd randomized-nla-project
