# MACHINE NOT LEARNING — NSSC 2026 Data Analytics

## Unsupervised Anomaly Detection in Mars HiRISE Orbital Imagery

**National Students' Space Challenge (NSSC) 2026 — Data Analytics**

### Team

- **Team Name:** MACHINE NOT LEARNING
- **Team Leader:** Rahul Kumar
- **Team Member:** Mayowung Khamrang
- **Institution:** I.K.G PTU Mohali Campus 1

---

## Project Overview

This project develops an end-to-end **unsupervised anomaly detection pipeline** for Mars HiRISE orbital imagery.

The objective is to learn a compact representation of normal Martian surface imagery using a custom-built deep convolutional autoencoder and then identify unusual samples using an Isolation Forest.

The pipeline combines:

1. Deep latent compression
2. Isolation Forest novelty detection
3. Statistical thresholding
4. Reconstruction-error analysis
5. Acquisition metadata analysis
6. Reconstruction heatmaps
7. Iterative model engineering from V1 to V3

No pretrained feature extractor, pretrained weights, or transfer learning is used.

---

## Pipeline

```text
Mars HiRISE Images
        │
        ▼
Image Preprocessing
        │
        ▼
Custom Convolutional Autoencoder
        │
        ▼
256-D Latent Representation
        │
        ▼
Isolation Forest
        │
        ▼
Novelty Scores
        │
        ▼
Robust Statistical Threshold
        │
        ▼
Flagged Anomalies
        │
        ├── Metadata Analysis
        │
        └── Reconstruction Error Heatmaps


Model Evolution
V1 — Baseline
Custom convolutional autoencoder
256-dimensional latent representation
MSE reconstruction loss
10 training epochs
V2 — Structure-Aware Reconstruction

The baseline was extended with a combined reconstruction objective:

Loss = 0.7 × MSE + 0.3 × (1 − SSIM)

This was introduced to preserve fine-scale Martian terrain structures that can become overly smooth under pure MSE training.

V3 — Border-Aware Preprocessing

Analysis of V2 revealed that dark connected regions touching image borders could influence novelty detection.

V3 therefore introduced border-aware preprocessing that suppresses these boundary-connected regions before encoding, while retaining the original images for interpretation.

The same MSE + SSIM objective was retained.

Final Results

The final V3 model achieved:

Final MSE: 0.001510
Final SSIM: 0.772957
Latent dimensionality: 256
Images analysed: 10,422

The final Isolation Forest used:

500 estimators
256-dimensional latent vectors

A robust MAD-based statistical threshold was applied to the novelty-score distribution rather than using an arbitrary fixed number of anomalies.

Novelty threshold: 0.022913
Images flagged: 115
Flagged proportion: 1.103%

The five most anomalous samples were subsequently selected from this statistically thresholded set for reconstruction-based interpretation.

Repository Structure
MACHINE-NOT-LEARNING-NSSC-2026/
│
├── changelog/
│   └── engineering_changelog.md
│
├── figures/
│   ├── training_history.csv
│   ├── v1_training_mse.png
│   ├── v2_v3_mse.png
│   ├── v2_v3_ssim.png
│   ├── final_novelty_distribution_threshold.png
│   ├── final_umap_novelty.png
│   └── sample_*_corrected_heatmap.png
│
├── latent/
│   ├── v2_latent_vectors.npy
│   ├── v2_umap_2d.npy
│   └── v3_latent_vectors.npy
│
├── models/
│   ├── autoencoder_v1.pt
│   ├── autoencoder_v2.pt
│   ├── autoencoder_v3.pt
│   └── autoencoder_v3_final_15ep.pt
│
├── notebook/
│   └── NSSC_2026_Data_Analytics.ipynb
│
├── report/
│   └── NSSC_2026_Data_Analytics_Report.pdf
│
└── results/
    ├── final_top5_anomalies.csv
    ├── final_v3_anomaly_metadata.csv
    ├── final_v3_novelty_scores.csv
    ├── report_summary.csv
    ├── top5_anomalies.csv
    ├── top5_error_components.csv
    ├── top5_reconstruction_metrics.csv
    ├── v3_anomaly_metadata.csv
    └── v3_novelty_scores.csv

Main Submission Artifacts
Notebook

notebook/NSSC_2026_Data_Analytics.ipynb

Contains the complete analysis pipeline, code, outputs, experiments, thresholding, metadata analysis, and reconstruction interpretation.

Report

report/NSSC_2026_Data_Analytics_Report.pdf

Contains the detailed methodology, results, plots, statistical threshold, anomaly analysis, reconstruction heatmaps, and conclusions.

Engineering Changelog

changelog/engineering_changelog.md

Documents the V1 → V2 → V3 engineering process using the:

Symptom → Diagnosis → Fix

structure.

Technologies
Python
PyTorch
NumPy
Pandas
Scikit-learn
UMAP
OpenCV
SSIM-based image analysis
Google Colab / Jupyter Notebook
Git & Git LFS
Important Notes

This project is an unsupervised novelty detection system. The detected samples are treated as anomalous based on their learned representation and statistical novelty score.

The geological interpretations presented in the reconstruction analysis are physical hypotheses rather than definitive classifications.



Team

MACHINE NOT LEARNING

Rahul Kumar
Mayowung Khamrang

NSSC 2026 — Data Analytics