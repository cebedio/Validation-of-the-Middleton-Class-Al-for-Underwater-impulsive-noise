# Middleton Class A Underwater Noise Generators
This repository contains the code used in **Cebedio et al., "Validation of the Middleton Class A Model for Underwater Impulsive Noise"**.
Although the use of Middleton Class A to model impulsive underwater noise has been suggested in the literature, no systematic validation against real recordings has been found. To address this gap, this repository implements physically based time-domain noise generators, enabling reproducible experiments to assess the applicability of the model in realistic underwater scenarios.

## Overview
The generators simulate underwater impulsive events, additive background noise, and channel effects, following the assumptions of Middleton’s Class A model:
- **Generator 1:** Identical impulsive sources (Ricker pulses) without reverberation.
- **Generator 2:** Impulsive sources with global reverberation effects.
- **Generator 3:** Multiple types of impulsive sources (e.g., Ricker pulses, propeller noise, dolphin clicks) with reverberation.
- **Generator 4:** Real recordings of impulsive underwater noise.
The simulations allow estimation of model parameters (\(A\), \(\sigma_G^2\), \(\Gamma\)) and statistical evaluation of the fit between empirical probability density functions (PDFs) and the theoretical Class A distribution.

## Key Features
- Physically based, time-domain noise generation
- Inclusion of additive background noise (white Gaussian + 1/f noise)
- Channel effects: attenuation, reverberation, and multipath emulation
- Parameter estimation using Middleton noise estimator
- Monte Carlo simulations for statistical robustness
- Validation against both synthetic and real underwater recordings

## Dependencies
- Python 3.x
- NumPy
- SciPy
- Matplotlib
- [Optional] Any package used for PDF estimation or statistical comparison
