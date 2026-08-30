# ECG Distortion Measures and Their Effectiveness

## Overview

This project implements and evaluates different distortion measures for
Electrocardiogram (ECG) signal quality assessment.

The project is based on the research paper:

**"ECG Distortion Measures and Their Effectiveness"**  
M. Sabarimalai Manikandan and S. Dandapat

The main objective is to compare conventional reconstruction-error measures
with diagnostic distortion measures and analyze how effectively they reflect
changes in important ECG features.

## Objectives

- Implement commonly used ECG distortion measures such as RMSE, PRD, SNR,
  MAX, NMAX and NCC.
- Analyze the limitations of conventional global and local error measures.
- Implement wavelet-based diagnostic distortion measures, particularly WWPRD
  and WEDD.
- Compare the measures based on their ability to detect distortion in
  diagnostically important ECG features.

## Methodology

The ECG signal is processed and reconstructed after introducing or simulating
different levels of distortion. The original and reconstructed signals are
then compared using multiple objective quality measures.

The project considers:

- Global Error Measures
  - RMSE
  - PRD
  - SNR
  - NCC
- Local Error Measures
  - MAX
  - NMAX
- Diagnostic Distortion Measures
  - WWPRD
  - WEDD

Wavelet decomposition is used to localize ECG features in different frequency
subbands. The research work uses a five-level biorthogonal 9/7 wavelet
decomposition, where ECG features such as the P-wave and R-wave are associated
with specific subbands.

## Key Findings

The project demonstrates that conventional measures such as PRD and RMSE
mainly quantify overall reconstruction error and may not accurately represent
the distortion of clinically important ECG features.

WEDD provides a more diagnostic-oriented evaluation by emphasizing distortion
in important ECG waveform features while reducing the influence of
insignificant errors caused by low-level background noise.

The research reports a cross-correlation of **0.9197** between WEDD and the
subjective quality measure, compared with **0.6342** for PRD2.

## Results

The experiments can be used to visualize:

- Original vs reconstructed ECG signals
- Reconstruction error
- Effect of distortion on P-wave and R-wave
- Comparison of different distortion measures
- Wavelet subband energy distribution
- WEDD and WWPRD values across ECG subbands

## Dataset

The experiments are based on ECG records from the **MIT-BIH Arrhythmia
Database** and related ECG compression datasets used in the reference paper.

## Technologies Used

- Python
- NumPy
- SciPy
- Matplotlib
- PyWavelets

## Project Structure


├── results/
└── figures/
