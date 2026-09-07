# NSSC 2026 — Model Evolution & Engineering Changelog

## 1. Objective

The goal is to build an end-to-end unsupervised novelty-detection pipeline for
10,422 grayscale Mars HiRISE image crops.

The pipeline learns a compact image representation using a custom deep
autoencoder and then applies Isolation Forest to the learned latent space.

Each engineering iteration follows:

**Symptom → Diagnosis → Fix**

---

# V1 — Baseline Convolutional Autoencoder

## Configuration

- Custom convolutional autoencoder
- Input: 227 × 227 × 1
- Latent dimension: 256
- Reconstruction loss: MSE
- No pretrained weights or external feature extractors
- Training: 10 epochs

## Symptom

The model learned the dominant Martian image distribution, with MSE decreasing
from 0.014542 in epoch 1 to 0.002509 in epoch 10.

However, visual inspection showed noticeably blurred reconstructions and loss of
fine-scale terrain detail.

## Diagnosis

The baseline used a pure pixel-wise MSE objective and aggressive spatial
compression into a 256-dimensional bottleneck.

MSE encourages average pixel agreement and does not explicitly preserve
structural similarity in fine terrain textures.

## Fix

Introduce SSIM into the reconstruction objective while retaining the same
encoder-decoder architecture.

---

# V2 — Structure-Aware Reconstruction

## Configuration

- Same custom convolutional autoencoder
- Latent dimension: 256
- Loss:

  **L = 0.7 × MSE + 0.3 × (1 − SSIM)**

- Training: 10 epochs

## Symptom

V1 reconstructions were too smooth and did not preserve enough fine-scale
terrain structure.

## Diagnosis

Pure MSE was insufficient for preserving structural detail such as terrain
boundaries, textures, and crater morphology.

## Fix

Add SSIM as a structure-aware component of the reconstruction loss.

## Observed Outcome

After 10 epochs:

- MSE = 0.002059
- SSIM = 0.717037

Visual comparison showed sharper structural reconstruction than V1.

## Additional Diagnostic Finding

The V2 novelty score showed a substantial correlation with border-connected
dark-region fraction:

- Correlation = 0.5481
- Mean border-dark fraction, all images = 3.58%
- Mean border-dark fraction, top 100 V2 candidates = 19.12%

Inspection of high-novelty images showed that many contained large black
edge-connected regions.

This indicated a possible representation shortcut in which crop-boundary/no-data
geometry influenced novelty scoring.

---

# V3 — Border-Aware Representation

## Configuration

- Same custom convolutional autoencoder
- Latent dimension: 256
- Loss:

  **L = 0.7 × MSE + 0.3 × (1 − SSIM)**

- Border-aware preprocessing
- Initial training: 10 epochs
- Extended training: 5 additional epochs
- Final training: 15 epochs total

## Symptom

The V2 novelty representation was strongly associated with border-connected
dark regions.

Because the competition targets image-content anomalies, this was treated as a
potential nuisance signal rather than as evidence of an actual anomaly.

## Diagnosis

The learned latent representation was sensitive to a recurring boundary-related
visual characteristic.

## Fix

Detect very dark connected components touching image boundaries and suppress
that nuisance region before encoding, while preserving the original images for
interpretability and final visualization.

## Final Training Outcome

The final 15-epoch V3 model achieved:

- MSE = 0.001510
- SSIM = 0.772957

Compared with V2:

- MSE decreased from 0.002059 to 0.001510
- SSIM increased from 0.717037 to 0.772957

The model continued improving after epoch 10, motivating the extension to
15 epochs.

## Border Dependence After V3

The final V3 novelty score had:

- Novelty ↔ border-dark correlation = -0.0362
- Mean border fraction among final V3 top 20 = 4.74%
- Median border fraction among final V3 top 20 = 0.00%
- Mean border fraction among final V3 top 100 = 5.53%
- Median border fraction among final V3 top 100 = 0.00%

This represents a substantial reduction in the border dependence observed in V2.

---

# 2. Final Novelty Detection Pipeline

The final 15-epoch V3 latent representation was used for Isolation Forest.

## Latent Representation

- Images: 10,422
- Latent dimension: 256

## Isolation Forest

- Estimators: 500
- max_samples: auto
- contamination: auto
- random_state: 42

The competition novelty convention was enforced:

**Higher Novelty Score = greater anomalousness**

---

# 3. Final Statistical Threshold

The final novelty-score distribution was strongly right-skewed.

A fixed number or assumed contamination fraction was therefore not used to
define the final candidate set.

The final boundary used a robust upper-tail rule:

**Threshold = Median + 3.5 × Robust Sigma**

where:

**Robust Sigma = 1.4826 × MAD**

Final values:

- Median = -0.089910
- MAD = 0.021742
- Robust Sigma = 0.032235
- Robust-Z cutoff = 3.5
- Final Novelty Threshold = 0.022913

This produced:

- 115 candidate images
- 1.103% of the 10,422-image dataset

The flagged count is treated as a statistically defined candidate set, not as a
claim that exactly 115 ground-truth anomalies exist.

---

# 4. Final Top-5 Candidates

The Top 5 were selected only after applying the final statistical threshold
and then ranking the thresholded candidates by Novelty Score.

| Rank | Filename | Novelty Score | Robust Z |
|---|---|---:|---:|
| 1 | sample_04113.jpg | 0.096129 | 5.771 |
| 2 | sample_07875.jpg | 0.087701 | 5.510 |
| 3 | sample_00849.jpg | 0.083867 | 5.391 |
| 4 | sample_09067.jpg | 0.083367 | 5.375 |
| 5 | sample_06917.jpg | 0.081580 | 5.320 |

These candidates were subsequently passed through the V3 decoder for
reconstruction-error analysis.

---

# 5. Reconstruction Interpretability

For each Top-5 candidate, the final analysis contains:

1. Original crop
2. V3 reconstruction
3. Pixel-wise absolute reconstruction error
4. Error heatmap overlay

The heatmaps are used to identify the spatial regions in which the learned
representation fails to reproduce the observed image.

Physical interpretations are presented as hypotheses rather than definitive
classifications.

---

# 6. Engineering Summary

| Version | Main Change | Final MSE | Final SSIM | Main Finding |
|---|---|---:|---:|---|
| V1 | CNN Autoencoder + MSE | 0.002509 | — | Blurry reconstruction |
| V2 | MSE + SSIM | 0.002059 | 0.717037 | Better structural reconstruction; border shortcut discovered |
| V3 | Border-aware preprocessing + MSE + SSIM | 0.001510 | 0.772957 | Better reconstruction and greatly reduced border dependence |

---

# 7. Reproducibility

All final model checkpoints, latent representations, novelty scores, metadata
tables, Top-5 results, reconstruction heatmaps, and analysis outputs are stored
with the project artifacts.

