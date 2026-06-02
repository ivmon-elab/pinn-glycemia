# PINN-Glycemia

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Research-orange)

Physics-Informed Neural Networks for Personalized Glucose Dynamics and Metabolic Parameter Estimation

---

PINN-Glycemia is an open-source scientific machine learning toolkit that integrates deep learning with physiological constraints from the Bergman Minimal Model to reconstruct glucose dynamics, estimate latent insulin action, and infer personalized metabolic parameters from Continuous Glucose Monitoring (CGM) data.

Developed and maintained by ivmon™, the project provides an interpretable alternative to black-box glucose prediction models by embedding biological laws directly into neural network training.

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

dG/dt = -(p1 + X) * G + p1 * Gb + Ra

dX/dt = -p2 * X + p3 * (I - Ib)

Where:

G  = glucose concentration  
X  = insulin action  
I  = insulin input  
Ra = glucose appearance from meals  
Gb = basal glucose  
Ib = basal insulin  

---

## Key Features

### Physics-Informed Learning
Neural network is constrained by physiological differential equations using automatic differentiation.

### Personalized Parameter Discovery
The model learns patient-specific parameters:

- p1 = glucose effectiveness  
- p2 = insulin clearance rate  
- p3 = insulin sensitivity  
- Vg = glucose distribution volume  

### Meal Absorption Modeling
Carbohydrate intake is modeled using delayed exponential decay dynamics.

---

## Dataset

This project uses publicly available preprocessed CGM data derived from OhioT1DM:

https://github.com/SopTax/GlucoseProject/tree/main/Ohio%20Data/Ohio2018_processed

The original OhioT1DM dataset is a standard benchmark in diabetes research.

No private or proprietary clinical data is included.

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
- Insulin action X(t)
- Learned physiological parameters (p1, p2, p3, Vg)
- Meal response dynamics

All outputs are saved to:

PINN_Glycemia_Outputs/

---

## Validation

Evaluated on OhioT1DM benchmark datasets.

Best observed performance:

MARD ~ 2.53% (under specific experimental settings)

This result is a research metric, not a clinical claim.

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

## Citation

Jung, Y. (2026)  
PINN-Glycemia: Physics-Informed Neural Networks for Personalized Glucose Dynamics and Metabolic Parameter Estimation  
https://github.com/ivmon-elab/pinn-glycemia  

---

## License

MIT License

---

## Disclaimer

This software is for research and educational purposes only.

It is not a medical device and must not be used for clinical diagnosis or treatment decisions.
