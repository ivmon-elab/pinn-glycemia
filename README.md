# PINN-Glycemia

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Research-orange)

**Physics-Informed Neural Networks for Personalized Glucose Dynamics and Metabolic Parameter Estimation**

PINN-Glycemia is an open-source scientific machine learning toolkit that integrates deep learning with physiological constraints derived from the Bergman Minimal Model to reconstruct glucose dynamics, estimate latent insulin action, and infer personalized metabolic parameters from Continuous Glucose Monitoring (CGM) data.

Developed and maintained by **ivmon™**, the project provides an interpretable alternative to purely data-driven glucose prediction models by embedding mechanistic biological laws directly into neural network training.

---

## Motivation

Continuous Glucose Monitors (CGMs) measure glucose in interstitial fluid rather than directly in blood, introducing:

- Physiological time delays (approximately 5–15 minutes)
- Sensor noise and artifacts
- Nonlinear glucose absorption dynamics

Existing approaches typically fall into two categories:

- Statistical filtering methods that reduce noise but ignore physiological mechanisms
- Deep learning models that improve predictive performance but lack interpretability

PINN-Glycemia bridges this gap by embedding physiological differential equations into a neural network learning framework.

---

## Key Features

### Physics-Informed Learning

The model enforces the Bergman Minimal Model using automatic differentiation, ensuring predictions remain consistent with known glucose-insulin physiology.

### Personalized Parameter Estimation

The framework treats physiological parameters as learnable variables and estimates:

- Glucose effectiveness (p1)
- Insulin clearance rate (p2)
- Insulin sensitivity (p3)
- Glucose distribution volume (Vg)

via inverse modeling.

### Meal Absorption Modeling

A delayed carbohydrate absorption process is implemented to approximate digestion kinetics and glucose appearance dynamics.

### Reproducible Research

Deterministic execution is enforced through fixed random seeds across:

- NumPy
- PyTorch
- CUDA (when applicable)

---

## Scientific Foundation

PINN-Glycemia is based on the Bergman Minimal Model:

```math
\frac{dG}{dt} = -(p_1 + X)G + p_1 G_b + R_a
dt
dX
	​

=−p
2
	​

X+p
3
	​

(I−I
b
	​

)

Where:

G: glucose concentration
X: insulin action
I: insulin input
Rₐ: glucose appearance rate from meals
G_b: basal glucose
I_b: basal insulin

The neural network learns glucose and insulin-action trajectories while minimizing violations of these physiological constraints via physics-informed loss functions.

Dataset

This project uses publicly available, preprocessed CGM data derived from the OhioT1DM benchmark dataset.

The data is obtained from:

https://github.com/SopTax/GlucoseProject/tree/main/Ohio%20Data/Ohio2018_processed

The original OhioT1DM dataset was introduced by Marling et al. and is widely used in glucose prediction and diabetes research.

No proprietary or private clinical data was used in this project.

Installation
git clone https://github.com/ivmon-elab/pinn-glycemia.git
cd pinn-glycemia
pip install -r requirements.txt
Requirements
torch>=2.0.0
numpy
pandas
matplotlib
Quick Start

Open the Jupyter notebook:

jupyter notebook pinn_glycemia_core.ipynb

Then run all cells sequentially.

Ensure that a compatible dataset file is available in the working directory, for example:

570-ws-testing_processed.csv
Outputs

The framework generates:

Glucose Dynamics
Raw CGM measurements
Smoothed reference trajectory
PINN-reconstructed glucose curve
Physiological State Estimation
Latent insulin action (X)
Personalized physiological parameters (p1, p2, p3, Vg)
Meal response dynamics
Visualization

All outputs are automatically saved to:

PINN_Glycemia_Outputs/
Validation

The framework has been evaluated using retrospective reconstruction experiments on OhioT1DM dataset segments.

Representative results show Mean Absolute Relative Difference (MARD) values as low as approximately 2.53%, depending on dataset selection and preprocessing configuration.

These results should be interpreted as research findings rather than clinical performance claims.

Reproducibility

To ensure reproducibility:

Random seeds are fixed (NumPy, PyTorch, CUDA when applicable)
Deterministic training settings are enabled
Data preprocessing steps are explicitly defined in the notebook
Roadmap
Version 0.x (Current)
Single-patient PINN reconstruction
Bergman ODE integration
Parameter estimation pipeline
Version 1.x
Multi-patient benchmarking suite
Standardized evaluation pipeline
CLI-based execution mode
Version 2.x
REST API interface
FHIR/HL7 interoperability
Digital therapeutics integration
Automated insulin delivery simulation support
Open Source Model

PINN-Glycemia follows an Open-Core development model.

Open-source components:
Core PINN engine
Physiological modeling framework
Documentation
Benchmark utilities
Future extensions (optional):
Enterprise deployment tools
Cloud-based evaluation pipelines
Healthcare interoperability modules

The core scientific engine remains fully open-source under the MIT License.

Citation

If you use this project in academic work, please cite:

Jung, Y. (2026).
PINN-Glycemia: Physics-Informed Neural Networks for Personalized Glucose Dynamics and Metabolic Parameter Estimation.
https://github.com/ivmon-elab/pinn-glycemia

License

MIT License

Disclaimer

This project is intended for research and educational purposes only.

It is not a medical device and must not be used for clinical diagnosis, treatment decisions, or automated insulin delivery without appropriate regulatory approval and clinical validation.
