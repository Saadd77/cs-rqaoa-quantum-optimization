# ⚛️ quantum-rqaoa

**An implementation of the Recursive Quantum Approximate Optimization Algorithm (RQAOA) for Combinatorial Optimization.**
*Developed in collaboration with Orange Innovation.*

**Team:** Nicolas Fagot, Georgia Abou Chebel, Saadeddine Dakdouki

---

## 📖 Overview

While the standard **Quantum Approximate Optimization Algorithm (QAOA)** is a leading hybrid quantum-classical algorithm for near-term quantum hardware (NISQ), it can struggle to solve complex combinatorial problems (like Max-Cut or Graph Coloring) at low circuit depths. 

This project explores the recursive variant, **RQAOA**. Instead of measuring the final answer directly from the quantum state, RQAOA uses the quantum circuit to compute correlations between variables. It then systematically collapses the most strongly correlated nodes, reducing the problem size at each step before solving the simplified graph.

This repository provides a complete testing bed, mathematical formulation, and object-oriented implementation of both QAOA and RQAOA using IBM's **Qiskit**.

---

## 🏗️ Tech Stack & Dependencies

* **Language:** Python 3.10+
* **Quantum Framework:** Qiskit (AerSimulator, QAOAAnsatz)
* **Classical Optimizer:** SciPy (`minimize` with COBYLA)
* **Math & Data:** NumPy, Pandas
* **Visualization:** Matplotlib, Jupyter Notebook

---

## 📂 Repository Architecture

The codebase is strictly organized into solvers, data structures, and experimental workflows:

```text
orange-quantum-rqaoa/
├── src/
│   ├── solvers/
│   │   ├── quantum_solver.py            # Standard QAOA implementation 
│   │   ├── recursive_quantum_solver.py  # RQAOA with iterative node-collapsing
│   │   └── classical_solvers.py         # Classical baselines for benchmarking
│   ├── struct/
│   │   ├── graph.py                     # Custom graph representation
│   │   ├── hamiltonian.py               # Bicolor cost Hamiltonian definitions
│   │   └── problem_instance.py          # Benchmark graphs (Star, Butterfly, etc.)
│   └── tools/
│       ├── metrics.py                   # Performance tracking
│       └── visualization.py             # Plotting utility functions
├── litterature/                         # Background research and RQAOA documentation
├── rapport/                             # Final project report and generated figures
└── main_workflow.ipynb                  # The primary experimentation pipeline
