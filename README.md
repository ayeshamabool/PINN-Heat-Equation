<div align="center">

# 🔥 Comparative Numerical Analysis of the One-Dimensional Heat Equation
### Using Finite Difference Methods and Physics-Informed Neural Networks

**Classical Method vs AI Method — Same Equation, Two Worlds.**

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-ee4c2c?logo=pytorch&logoColor=white)
![FDM](https://img.shields.io/badge/Method-FDM-green)
![PINN](https://img.shields.io/badge/Method-PINN-purple)
![Numerical Analysis](https://img.shields.io/badge/Field-Numerical%20Analysis-orange)
![Status](https://img.shields.io/badge/Status-Research%20Project-success)

</div>

---

<div align="center">

## 📖 Overview

This project solves the **1D Heat Equation** using two fundamentally different approaches — and benchmarks both against the exact analytical solution.

| Approach | Method |
| :--- | :--- |
| **Classical** | Finite Difference Method (FDM) |
| **Modern AI** | Physics-Informed Neural Network (PINN) |

</div>

---

## 🎯 Problem Statement

The 1D Heat Equation describes how temperature evolves over time in a rod:

**PDE:**
`∂u/∂t = α * ∂²u/∂x²`

**Where:**
- `u(x,t)` = Temperature at position `x` and time `t`
- `α = 0.1` = Thermal Diffusivity

**Domain:** `x ∈ [0, 1]`, `t ∈ [0, 1]`

**Initial Condition:** `u(x, 0) = sin(πx)`

**Boundary Conditions:** `u(0, t) = 0` , `u(1, t) = 0`

---


## ⚙️ Method 1: Finite Difference Method (FDM)

The classical numerical method for solving the one-dimensional heat equation.

- Scheme: Explicit Forward-Time Central-Space (FTCS)
- Spatial Grid: 100 points
- Time Grid: 2500 points
- Thermal Diffusivity: α = 0.1
- Stability Parameter: r ≈ 0.392197
- Stability Condition: Satisfied (r ≤ 0.5)

A grid-refinement study was performed using 25, 50, 100, and 200 spatial intervals. The results demonstrate second-order spatial convergence.

---

## 🤖 Method 2: Physics-Informed Neural Network (PINN)

A physics-informed deep learning approach that approximates the solution using the governing PDE and its initial and boundary conditions.

- Architecture: Fully Connected Neural Network (2-50-50-50-1)
- Activation: Tanh
- Optimizer: Adam
- Learning Rate: 0.001
- Training Epochs: 1000
- Training Points: 2000 interior collocation points
- Loss Function: PDE Residual + Initial Condition Loss + Boundary Condition Loss

Automatic differentiation is used to calculate the temporal and spatial derivatives required by the heat equation.

---

## 📐 Analytical Solution

The analytical solution provides an exact benchmark for validating both numerical approaches.

For the one-dimensional heat equation with initial condition
\(u(x,0)=\sin(\pi x)\) and homogeneous Dirichlet boundary conditions:

\[
u(x,t)=e^{-0.1\pi^2t}\sin(\pi x)
\]

This exact solution is used to evaluate the numerical accuracy of both FDM and PINN.

**Validation approach:** Both methods are compared against the same analytical reference solution using the Relative L2 Error.

---

## 🏆 Results and Numerical Validation

Both numerical methods were evaluated against the analytical exact solution using the Relative L2 Error.

| Method | Evaluation Metric | Result |
|---|---|---:|
| FDM | Relative L2 Error | 0.01942% |
| PINN | Relative L2 Error | 0.28849% |
| PINN | Final Training Loss | 0.000074 |
| FDM | Stability Parameter | r ≈ 0.392197 |
| FDM | Stability Condition | Satisfied (r ≤ 0.5) |

### Grid Refinement and Convergence Study

| Spatial Intervals (Nx) | Grid Spacing (dx) | Relative L2 Error |
|---:|---:|---:|
| 25 | 0.040 | 0.18073% |
| 50 | 0.020 | 0.04548% |
| 100 | 0.010 | 0.01137% |
| 200 | 0.005 | 0.00284% |

**Observation:** Halving the spatial grid spacing reduces the error by approximately a factor of four, demonstrating second-order spatial convergence.

### Discussion

- FDM achieved a lower relative error than PINN in this experiment.
- PINN also produced a close approximation to the analytical solution.
- Grid refinement confirmed the expected second-order spatial convergence of the FDM scheme.
- Both approaches were evaluated against the same analytical reference solution.


## 📊 Conclusion

This project compares two approaches for solving the one-dimensional heat equation: the classical Finite Difference Method (FDM) and the Physics-Informed Neural Network (PINN).

FDM achieved a Relative L2 Error of 0.01942% on the common evaluation grid, while PINN achieved 0.28849%. The grid-refinement study also demonstrated the expected second-order spatial convergence of the FDM scheme.

The PINN approximated the solution using the governing heat equation and its initial and boundary conditions, without requiring labeled solution data.

This comparison highlights the strengths of both approaches: FDM provides high numerical accuracy for this problem, while PINNs offer a physics-based machine-learning framework for solving differential equations.
---

## 📊 Results Images

### Figure 1: FDM Temperature Evolution Over Time

The temperature profile gradually decays as heat diffuses from the center toward the boundaries.

![FDM Temperature Evolution](FDM_Result.png)

### Figure 2: FDM vs Analytical Solution

The numerical FDM solution is compared with the analytical exact solution to evaluate its accuracy.

![FDM vs Analytical Solution](FDM%20vs%20Analytical%20Solution.png)

### Figure 3: FDM vs PINN vs Analytical Solution

This visualization compares both numerical methods against the analytical exact solution on a common evaluation grid.

![FDM vs PINN vs Analytical Solution](FDM%20vs%20PINN%20vs%20Analytical%20Solution.png)

### Figure 4: PINN Training Loss Convergence

The PINN training loss decreases throughout training and reaches a final value of `0.000074`, demonstrating successful learning of the underlying physics.

![PINN Training Loss](PINN_Training_Loss.png)

### Figure 5: PINN vs FDM Analytical Comparison

This visualization presents the PINN and FDM predictions alongside the analytical reference solution.

![PINN FDM Analytical Comparison](PINN_FDM_Analytical_Comparison.png)
---

## 📁 Repository Structure

The repository contains the numerical implementations, experimental visualizations, and documentation for the FDM–PINN heat equation study.

| File | Description |
| :--- | :--- |
| `FDM_Heat_Equation_Solver.ipynb` | **Final FDM and PINN implementation, numerical validation, and comparison experiments** |
| `PINN_Heat_Equation (1).ipynb` | Separate PINN implementation |
| `FDM_Result.png` | FDM temperature evolution |
| `FDM vs Analytical Solution.png` | FDM validation against the analytical solution |
| `FDM vs PINN vs Analytical Solution.png` | Three-way numerical comparison |
| `PINN_Training_Loss.png` | PINN training loss convergence |
| `PINN_FDM_Analytical_Comparison.png` | PINN and FDM comparison with the analytical reference |
| `README.md` | Project overview, methodology, results, and documentation |
| `SECURITY.md` | Repository security policy |

---

## 🛠️ Technologies and Tools

The project combines numerical computing, scientific machine learning, and visualization technologies.

| Technology | Application |
| :--- | :--- |
| **Python 3.10+** | Core programming language |
| **PyTorch** | PINN architecture, optimization, and automatic differentiation |
| **NumPy** | Numerical arrays and FDM computations |
| **Matplotlib** | Temperature profiles, convergence plots, and numerical comparisons |
| **Google Colab** | Cloud-based development and experimentation |
| **Jupyter Notebook** | Reproducible computational experiments |

---

## 🚀 Installation and Execution

### Option 1: Google Colab (Recommended)

1. Open the required `.ipynb` notebook in the repository.
2. Select **Open in Colab** or upload the notebook to Google Colab.
3. Select **Runtime → Run all**.
4. Allow the cells to execute to reproduce the numerical results and visualizations.

Google Colab provides a convenient environment for running the experiments without configuring a local Python environment.

### Option 2: Run Locally

Clone the repository:

```bash
git clone https://github.com/ayeshamabool/PINN-Heat-Equation.git
cd PINN-Heat-Equation
```

Install the required dependencies:

```bash
pip install numpy matplotlib torch jupyter notebook
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the desired notebook and execute its cells sequentially.

**Requirements:**
- Python 3.10 or later
- PyTorch
- NumPy
- Matplotlib
- Jupyter Notebook

---

## 🔬 Future Research Directions

This project establishes a computational foundation for extending classical numerical methods and physics-informed learning to more challenging differential equations.

Potential extensions include:

- [ ] **Two-Dimensional Heat Transfer:** Extend the numerical and PINN frameworks to 2D heat equations.
- [ ] **Advanced Numerical Schemes:** Implement and compare implicit methods, including Crank–Nicolson.
- [ ] **Enhanced PINN Architectures:** Investigate deeper networks, adaptive architectures, and alternative activation functions.
- [ ] **Adaptive Collocation Sampling:** Improve PINN accuracy through residual-based adaptive point selection.
- [ ] **Nonlinear Heat Equations:** Investigate nonlinear diffusion and temperature-dependent thermal properties.
- [ ] **Complex Boundary Conditions:** Explore Neumann, Robin, and mixed boundary conditions.
- [ ] **Engineering Applications:** Apply physics-informed learning to practical heat-transfer and engineering problems.

---

## 📚 References

1. Raissi, M., Perdikaris, P., & Karniadakis, G. E. (2019). Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. *Journal of Computational Physics, 378*, 686–707. https://doi.org/10.1016/j.jcp.2018.10.045

2. Burden, R. L., & Faires, J. D. *Numerical Analysis*. Cengage Learning.

3. Fourier's Law of Heat Conduction and the classical theory of transient heat diffusion.

---

## ✍️ Author

### Ayesha Maqbool

**Final-Year BS Mathematics Student**  
Bahauddin Zakariya University, Multan, Pakistan

**Research Interests:** Applied Mathematics · Numerical Analysis · Partial Differential Equations · Scientific Machine Learning · Physics-Informed Neural Networks

*Exploring the intersection of mathematical modeling, numerical computation, and artificial intelligence.*

---

*Classical numerical methods and physics-informed learning — one equation, two computational perspectives.*

**Built with Physics. Solved with AI. Validated with Mathematics.**

If this project helped you, give it a ⭐ Star — it means a lot.

</div>
