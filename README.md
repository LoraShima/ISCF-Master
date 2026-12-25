# Multimodal Deep Learning for Electrical Motor Fault Diagnosis

This project uses deep learning to detect faults in electrical motors from vibration and sound signals. We focus on how well the models work at motor speeds they have not seen during training. It is part of the Master's program in Complex Systems Engineering (ISCF-AOS) at the Université de Technologie de Compiègne (UTC).

## Dataset

We use the HUSTmotor dataset, which contains vibration and acoustic recordings of motors in 6 health conditions. We work with 4 operating speeds: 5, 10, 20 and 30 Hz.

## Models

So far we have trained five models on the vibration signals:

- 1-D CNN: four convolutional blocks followed by a classifier.
- 1-D ResNet: a CNN with skip connections and global average pooling.
- MSK-1DCNN: a multiscale CNN with parallel kernels of sizes 3, 7 and 15.
- TCN: a temporal convolutional network with dilated causal convolutions.
- VibFM-inspired Transformer: a small Transformer applied to spectrogram patches. It is trained from scratch and does not use the pretrained VibFM weights.

We also tested adding statistical features to the signal: 11 time-domain features (v1.3) or 6 shape features (v1.4: crest, kurtosis, clearance, shape, skewness and impulse).

Each model is trained on three speeds and tested on the fourth. Every experiment runs for 50 epochs and is repeated with 10 random seeds.

## Main Findings

Accuracies are averages over the 10 seeds.

- MSK-1DCNN with 6 shape features has the best average accuracy over the four speeds (82.92%). The CNN with 11 features is very close (82.60%).
- Adding statistical features gives no clear gain. It changes the average accuracy by between -1.3 and +1.0 percentage points, depending on the model.
- 5 Hz is the hardest unseen speed for all models except the VibFM-inspired Transformer, which has the most trouble with 30 Hz.
- At 5 Hz, the VibFM-inspired Transformer reaches 68.03% using the signal only. It is the only model above the vibration-only baseline of the reference paper (63.87%), although the experimental setups may differ.
- No model is the best at every speed.

## Repository Structure

```text
ISCF_Project/
├── notebooks/     Data exploration, shared utilities and one notebook per experiment
├── checkpoints/   Trained model weights (.pt), one folder per experiment
└── results/       Training histories, detailed results and summary tables (.csv)
```

| Notebook prefix | Content |
|---|---|
| `01` | Exploratory data analysis |
| `02` | 1-D CNN |
| `03` | 1-D ResNet |
| `04` | MSK-1DCNN |
| `05` | TCN |
| `06` | VibFM-inspired Transformer |
| `data_utils` | Shared data loading and reproducibility functions |

Notebooks ending in `finished` or `zscore_only` use the signal only. `v1.3`/`v1_3` and `v1_4` refer to the feature sets described above. The notebooks run on Google Colab and expect the project folder in Google Drive.

## References

1. Zhao et al. (2025) — HUSTmotor dataset and vibration/acoustic fault diagnosis reference study.
2. Liu et al. (2023) — 1-D ResNet architecture for vibration-based fault diagnosis.
3. Cao et al. (2020) — Multiscale 1-D CNN architecture for fault diagnosis.
4. VibFM — vibration foundation model that inspired the Transformer. [Paper](https://doi.org/10.36001/phme.2026.v9i1.4912), [code](https://github.com/SFZ-Uni-Stuttgart/VibFM).

The ResNet, MSK-1DCNN and VibFM-inspired architectures used in this project are adaptations inspired by the referenced methods, rather than exact reproductions.
