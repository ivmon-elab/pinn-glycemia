# PINN-Glycemia

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Research-orange)

**Open-Core Biophysical Engine for Next-Generation Metabolic AI**

Physics-Informed Neural Networks for Personalized Glucose Dynamics and Metabolic Parameter Estimation

---

PINN-Glycemia is an open-source physics-informed machine learning framework for reconstructing glucose dynamics and learning personalized metabolic parameters from CGM data.

Developed and maintained by **ivmon™**, it provides an interpretable alternative to black-box predictive models by embedding physiological constraints directly into neural network training.

---

## Motivation

Continuous Glucose Monitors (CGMs) measure glucose in interstitial fluid rather than blood, which introduces:

- Physiological time delay (5–15 minutes)
- Sensor noise and artifacts
- Nonlinear absorption effects

Existing approaches:

- Statistical filters → interpretable but biologically incomplete  
- Deep learning models → accurate but not interpretable  

PINN-Glycemia bridges this gap using physics-informed learning.

---

## Scientific Foundation

The system is based on the Bergman Minimal Model:

$$
\frac{dG}{dt} = -(p_1 + X)G + p_1 G_b + R_a
$$

$$
\frac{dX}{dt} = -p_2 X + p_3 (I - I_b)
$$

Where:

- $G$: interstitial glucose concentration (mg/dL)  
- $X$: insulin action state (1/min)  
- $I$: plasma insulin input  
- $R_a$: rate of glucose appearance (mg/dL/min)  
- $G_b$: basal glucose concentration  
- $I_b$: basal insulin level 

---

## Key Features

### Physics-Informed Learning
Neural network is constrained by physiological differential equations using automatic differentiation.

### Personalized Parameter Discovery
The model learns patient-specific parameters:

- $p_1$ = glucose effectiveness  
- $p_2$ = insulin clearance rate  
- $p_3$ = insulin sensitivity  
- $V_g$ = glucose distribution volume  

### Meal Absorption Modeling
Carbohydrate intake is modeled using delayed exponential decay dynamics.

---

## Dataset

This project was developed and tested using publicly available
OhioT1DM-derived preprocessed datasets.

Data files used in our experiments were obtained from:

https://github.com/SopTax/GlucoseProject/tree/main/Ohio%20Data/Ohio2018_processed

The original OhioT1DM dataset was introduced by:

Marling, C. & Bunescu, R. (2020).
The OhioT1DM Dataset for Blood Glucose Level Prediction.

PINN-Glycemia does not redistribute the original dataset.
Users are responsible for obtaining the data from the original sources
and complying with the applicable dataset licenses and terms of use.

---

## Installation

git clone https://github.com/ivmon-elab/pinn-glycemia.git  
cd pinn-glycemia  
pip install -r requirements.txt  

---

## Requirements

torch >= 2.0.0  
numpy  
pandas  
matplotlib  

---

## Quick Start

Run the Jupyter notebook:

jupyter notebook pinn_glycemia_core.ipynb  

Example dataset file:

570-ws-testing_processed.csv  

Run all cells sequentially.

---

## Outputs

The framework generates:

Glucose Dynamics:
- Raw CGM signal
- Smoothed reference curve
- PINN reconstructed glucose trajectory

Physiological Outputs:
- Insulin action $X(t)$
- Learned physiological parameters ($p_1$, $p_2$, $p_3$, $V_g$)
- Meal response dynamics

All outputs are saved to:

PINN_Glycemia_Outputs/

---

## Validation

Evaluated on OhioT1DM benchmark datasets.

Best observed performance:

MARD ≈ 2.53% (observed under specific experimental configurations)

This result is a research metric and should not be interpreted as a clinical performance claim.

---

## Reproducibility

- Fixed random seeds (NumPy, PyTorch, CUDA)
- Deterministic training configuration
- Explicit preprocessing pipeline in notebook

---

## Roadmap

v0.x:
- Single patient PINN reconstruction
- Bergman model integration

v1.x:
- Multi-patient benchmarking
- CLI execution pipeline

v2.x:
- REST API deployment
- FHIR / HL7 integration
- Digital therapeutics support
- Automated insulin delivery simulation

---

## Open Source Model

Open-core architecture:

Core (open source):
- PINN engine
- Physiological modeling
- Documentation

Future extensions:
- Enterprise deployment tools
- Cloud evaluation pipelines
- Clinical integration systems

MIT licensed.

---

## License

MIT License

---

## Disclaimer

This software is for research and educational purposes only.

It is not a medical device and must not be used for clinical diagnosis or treatment decisions.
