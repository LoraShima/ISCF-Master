# Multimodal Deep Learning for Electrical Motor Fault Diagnosis

This project uses deep learning to detect faults in electrical motors from vibration and sound signals. We focus on how well the models work at motor speeds they have not seen during training. It is part of the Master's program in Complex Systems Engineering (ISCF-AOS) at the Université de Technologie de Compiègne (UTC).

## Dataset

We use the HUSTmotor dataset, which contains vibration and acoustic recordings of motors in 6 health conditions. We work with 4 operating speeds: 5, 10, 20 and 30 Hz.

## Models

We have trained these models on the vibration signals:

- 1-D CNN: four convolutional blocks followed by a classifier.
- 1-D ResNet: a CNN with skip connections and global average pooling.
- MSK-1DCNN: a multiscale CNN with parallel kernels of sizes 3, 7 and 15.
- TCN: a temporal convolutional network with dilated causal convolutions.
- VibFM-inspired Transformer: a small Transformer applied to spectrogram patches. It is trained from scratch and does not use the pretrained VibFM weights.
- 2-D CNN: a small CNN applied to spectrograms.
- FISHER-tiny: a pretrained model for industrial signals. We tested it frozen, training only a linear classifier, and with its last two blocks fine-tuned.

We also tested adding statistical features to the signal: 11 time-domain features (v1.3) or 6 shape features (v1.4: crest, kurtosis, clearance, shape, skewness and impulse).

The 2-D CNN and FISHER-tiny use data v2.0, which has longer windows (320 ms) stored as spectrograms. We also trained MSK-1DCNN on the long v2.0 signals.

Each model is trained on three speeds and tested on the fourth. Every experiment is repeated with 10 random seeds. Models are trained for 50 epochs, except the fine-tuned FISHER-tiny, which has up to 15 extra fine-tuning epochs.

## Main Findings

Accuracies are averages over the 10 seeds.

Short windows (v1.x):

- MSK-1DCNN with 6 shape features has the best average accuracy over the four speeds (82.92%). The CNN with 11 features is very close (82.60%).
- Adding statistical features gives no clear gain. It changes the average accuracy by between -1.3 and +1.0 percentage points, depending on the model.
- 5 Hz is the hardest unseen speed for all models except the VibFM-inspired Transformer, which has the most trouble with 30 Hz.
- At 5 Hz, the VibFM-inspired Transformer reaches 68.03% using the signal only. It is the only model above the vibration-only baseline of the reference paper (63.87%), although the experimental setups may differ.
- No model is the best at every speed.

Long windows (v2.0):

- MSK-1DCNN has the best average accuracy (73.87%), followed by fine-tuned FISHER-tiny (70.89%), frozen FISHER-tiny (69.88%) and the 2-D CNN (69.05%).
- Fine-tuned FISHER-tiny is the best at 5 Hz (52.62%), which is still the hardest speed for all four models.
- At 30 Hz, all four models almost always classify healthy motors as faulty.
- These results cannot be compared directly with v1.x. There is much less data (504 training windows instead of 14,400), and only 42 test windows per speed.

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
| `07` | 2-D CNN (v2.0) |
| `08`, `09` | FISHER-tiny, frozen and fine-tuned (v2.0) |
| `10` | MSK-1DCNN on long windows (v2.0) |
| `data_utils` | Shared data loading and reproducibility functions |

Notebooks ending in `finished` or `zscore_only` use the signal only. `v1.3`/`v1_3` and `v1_4` refer to the feature sets described above. The notebooks run on Google Colab and expect the project folder in Google Drive.

## References

1. Zhao et al. (2025) — HUSTmotor dataset and vibration/acoustic fault diagnosis reference study.
2. Liu et al. (2023) — 1-D ResNet architecture for vibration-based fault diagnosis.
3. Cao et al. (2020) — Multiscale 1-D CNN architecture for fault diagnosis.
4. VibFM — vibration foundation model that inspired the Transformer. [Paper](https://doi.org/10.36001/phme.2026.v9i1.4912), [code](https://github.com/SFZ-Uni-Stuttgart/VibFM).
5. FISHER — pretrained foundation model for industrial signals. [Paper](https://arxiv.org/abs/2507.16696), [model](https://huggingface.co/jiangab/FISHER-tiny-0723).

The ResNet, MSK-1DCNN and VibFM-inspired architectures used in this project are adaptations inspired by the referenced methods, rather than exact reproductions.
