# Computational Statistics Algorithms

This repository contains comprehensive implementations and solutions for computational statistics problems, focusing on advanced sampling methods, statistical algorithms, and Monte Carlo techniques.

## 📋 Overview

This project demonstrates various computational statistics algorithms implemented in Python, covering:

- **Inverse Transform Methods** - Generating random samples from continuous and discrete distributions
- **Acceptance-Rejection Sampling** - Efficient sampling from complex distributions
- **Composition Methods** - Sampling from mixture and piecewise distributions
- **EM Algorithm** - Parameter estimation for mixture models
- **Box-Muller Transformation** - Generating normal random variables
- **Monte Carlo Integration** - Numerical integration using random sampling

## 🗂️ Repository Structure

```
├── computational_statistics_assignments.ipynb    # Main assignment notebook (Problems 1-10)
├── notebooks/
│   └── computational_statistics_assignment02.ipynb  # Assignment 2 with detailed solutions
├── statistical_distributions.ipynb              # Statistical distribution examples
├── artifacts/
│   ├── figures/                                # Generated plots and visualizations
│   └── question_snipped/                       # Question images (10 problem statements)
├── hand_written_notes/
│   └── Computational_Statistics_Assignment02.pdf  # Handwritten notes
├── computational_statistics_assignment02.html   # HTML export of assignment
└── README.md                                    # This file
```

## 📚 Problem Set

### Problem 1: Inverse CDF and Inverse Transform Method
- **Objective**: Implement inverse transform method for F_X(x) = 1 - e^(-√x)
- **Methods**: 
  - Derive inverse CDF: F_X^(-1)(u) = [ln(1-u)]²
  - Generate 10,000 samples
  - Statistical verification (KS test, Chi-square test)
  - Visualization with histogram and Q-Q plots

### Problem 2: Two-Step Inverse Transform Method
- **Objective**: Generate dependent random variables X ~ Uniform(0,1), Y|X=x ~ Exponential(x+1)
- **Methods**:
  - Two-step sampling algorithm
  - Analyze sum Z = X + Y
  - Compare theoretical E[Z] = 0.5 + ln(2) with empirical results
  - Scatter plots and distribution analysis

### Problem 3: Discrete Random Variable Sampling
- **Objective**: Generate samples from P(X=k) = 2^(-k) / (1 - 2^(-5)), k = 1,2,3,4,5
- **Methods**:
  - Compute PMF and CDF
  - Implement discrete inverse transform sampling
  - Compare theoretical vs. empirical frequencies
  - Computational complexity analysis

### Problem 4: Acceptance-Rejection Method
- **Objective**: Sample from f(x) = (3x²/2) * e^(-x³), x ≥ 0
- **Methods**:
  - Verify PDF validity
  - Use Gamma(3,1) as proposal distribution
  - Find optimal constant c
  - Calculate acceptance rate
  - Statistical verification

### Problem 5: Composition Method (Piecewise Density)
- **Objective**: Sample from piecewise density: f(x) = (1/3)(2x) for 0≤x<1, (2/3)e^(-(x-1)) for x≥1
- **Methods**:
  - Decompose into mixture components
  - Implement composition sampling
  - Verify component proportions
  - Theoretical mean calculation

### Problem 6: Mixture Distribution
- **Objective**: Generate from mixture: 0.2×Uniform(0,1) + 0.5×Exponential(2) + 0.3×Normal(3,1)
- **Methods**:
  - Component selection algorithm
  - Theoretical moment calculations
  - Compare sample vs. theoretical statistics
  - Component separation visualization

### Problem 7: EM Algorithm (Exponential Mixture)
- **Objective**: Estimate parameters for exponential mixture model
- **Methods**:
  - Formulate complete-data log-likelihood
  - E-step: Compute posterior probabilities
  - M-step: Update π, λ₁, λ₂
  - Convergence analysis
  - Component separation

### Problem 8: EM Algorithm (Normal Mixture)
- **Objective**: Classify student scores using normal mixture model
- **Data**: X = {55, 60, 62, 65, 70, 72, 75, 80, 85}
- **Methods**:
  - Initialize parameters: π=0.5, μ₁=60, μ₂=80, σ²=25
  - Perform one EM iteration
  - Full convergence analysis
  - Class assignment interpretation

### Problem 9: Box-Muller Transformation
- **Objective**: Generate samples from N(5, 2²)
- **Methods**:
  - Implement Box-Muller algorithm
  - Compare with numpy's random.normal
  - Statistical tests (KS test)
  - Q-Q plots and correlation analysis

### Problem 10: Monte Carlo Integration
- **Objective**: Evaluate I = ∫₂⁵ (e^(-x²/2)) / √(2π) dx
- **Methods**:
  - Implement Monte Carlo estimator
  - Convergence analysis (n = 1,000 to 1,000,000)
  - Standard error estimation
  - 95% confidence intervals
  - Compare with exact value (Φ(5) - Φ(2))

## 🛠️ Technologies & Libraries

- **Python 3.x**
- **NumPy** - Numerical computing and random sampling
- **SciPy** - Statistical functions and integration
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical graphics
- **Pandas** - Data manipulation (penguins dataset example)

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy scipy matplotlib seaborn pandas
```

### Running the Notebooks

1. Open Jupyter Notebook or VS Code with Python extension
2. Navigate to the repository directory
3. Open `computational_statistics_assignments.ipynb` or `notebooks/computational_statistics_assignment02.ipynb`
4. Run cells sequentially to see implementations and visualizations

### Quick Example

```python
import numpy as np

# Inverse transform method example
def inverse_cdf(u):
    return (np.log(1 - u))**2

# Generate 1000 samples
samples = inverse_cdf(np.random.uniform(0, 1, 1000))
print(f"Mean: {np.mean(samples):.4f}")
```

## 📊 Key Features

### Statistical Verification
- **Kolmogorov-Smirnov Test** - Distribution goodness-of-fit
- **Chi-square Test** - Frequency analysis
- **Q-Q Plots** - Visual distribution comparison
- **Convergence Analysis** - EM algorithm monitoring

### Visualizations
- Histogram overlays with theoretical PDFs
- Scatter plots for bivariate distributions
- Convergence plots for iterative algorithms
- Component separation in mixture models
- Monte Carlo error analysis

### Statistical Distributions Example
The `statistical_distributions.ipynb` includes:
- Uniform distribution visualization
- Exponential distribution plots
- Penguin dataset analysis with pairplots
- Parallel coordinates for multivariate data

## 📈 Results & Findings

### Sampling Efficiency
- **Inverse Transform**: O(k) for discrete distributions
- **Acceptance-Rejection**: Acceptance rate ~0.75 for Problem 4
- **Box-Muller**: Generates 2 normals per iteration

### EM Algorithm Convergence
- **Exponential Mixture**: Converges in ~50 iterations
- **Normal Mixture**: Converges in ~20 iterations for student scores
- **Parameter Recovery**: Accurate estimation within 1% for large samples

### Monte Carlo Integration
- **n=1,000**: Error ~10^-3
- **n=100,000**: Error ~10^-4
- **Convergence Rate**: O(1/√n) as expected

## 📝 Assignment Details

The problems are based on Assignment 02 of a Computational Statistics course, covering:
- Theoretical derivations
- Algorithm implementations
- Statistical validation
- Interpretation of results

## 🤝 Contributing

This is an educational project. Feel free to:
- Fork the repository
- Experiment with different parameters
- Add new sampling methods
- Improve visualizations

## 📄 License

This project is for educational purposes. Please cite appropriately if using for academic work.

## 📧 Contact

For questions or discussions about computational statistics implementations, please open an issue in the repository.

---

**Note**: All implementations include comprehensive comments, theoretical explanations, and visualization code to facilitate learning and understanding of computational statistics algorithms.
