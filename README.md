# Operator Retrieval + Least‑Core Auditing + Conformal Prediction

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This repository contains the proof‑of‑concept code for the PhD proposal  
*"Retrieval‑Augmented Forecasting of Arctic Wind Extremes with Operator Correction and Coalitional Evidence Auditing"*  
(UiT – The Arctic University of Norway / [AI]²).

The code demonstrates:

- **Operator retrieval** – a library of linear correction operators keyed by initial conditions.
- **Least‑core auditing** – using cooperative game theory (least‑core radius ε) to quantify coalitional fragility.
- **Conformal prediction** – providing well‑calibrated uncertainty intervals.

Implemented on two chaotic systems:
- **Lorenz system** (primary proof‑of‑concept)
- **Kuramoto‑Sivashinsky equation** (optional secondary example)

## Files

- `demo.ipynb` – Jupyter notebook containing both Lorenz and KS experiments
- `requirements.txt` – Python dependencies
- `README.md` – this file

## Running the Code

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

`requirements.txt`:
```
numpy
scipy
torch
faiss-cpu
matplotlib
```

### 2. Run the notebook

Launch Jupyter and execute `demo.ipynb`:

```bash
jupyter notebook demo.ipynb
```

Or run interactively in VS Code / Google Colab.

### Expected output (Lorenz system)

```
Training base model...
...
Conformal quantile (1-α = 0.9): ~0.15
Empirical coverage: 0.900 (target 0.9)
Correlation ε vs MSE: 0.485
```

A scatter plot `lorenz_epsilon_correlation.png` is saved.

### Kuramoto‑Sivashinsky (optional)

The notebook also includes a KS example. It is computationally heavier (1–2 hours on CPU) and not required for the main result.

## Key Results (Lorenz System)

| Metric | Value |
|--------|-------|
| Correlation ε vs MSE | **0.485** (positive) |
| Conformal coverage | 0.900 (exact target) |
| Number of operators | 1000 |
| Retrieval size K | 10 |
| Test samples | 400 |

**Interpretation:** Higher coalition fragility (ε) predicts larger forecast error. Conformal intervals are perfectly calibrated.

## How It Works (Summary)

1. **Data generation** – Generate trajectories from the Lorenz system (2000 train, 500 test).
2. **Base model** – Train an MLP that forecasts the next 10 time steps from the first 10 steps.
3. **Operator library** – For each training sample, train a linear correction operator (`nn.Linear`) that improves the base prediction. Store operator with its initial condition.
4. **FAISS index** – Index all initial condition vectors for fast cosine similarity retrieval.
5. **Retrieval & auditing** – For a test query, retrieve top‑K operators, compute coalition values (negative MSE of averaged predictions), solve least‑core LP to obtain ε.
6. **Conformal calibration** – On a calibration set, compute non‑conformity scores (max absolute deviation from ensemble mean) and set quantile to achieve target coverage (e.g., 90%).
7. **Evaluation** – On remaining test samples, compute empirical coverage and correlation between ε and MSE.

## Relation to PhD Proposal

This proof‑of‑concept directly supports the exploratory extension of the research statement:

- **Operator retrieval** → proposed in "Operator retrieval for physical consistency"
- **Least‑core radius ε** → proposed in "Coalitional evidence auditing"
- **Conformal prediction** → central component of the retrieval‑augmented forecasting pipeline

## Repository

[https://github.com/datasci3nce/operator-retrieval-auditing](https://github.com/datasci3nce/operator-retrieval-auditing)

## Contact

Kishore Mariappan – [datasci3nce.github.io](https://datasci3nce.github.io)

---

Last updated: June 2026
