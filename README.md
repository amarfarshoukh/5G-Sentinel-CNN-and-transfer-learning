# 5G Sentinel — CNN & Transfer Learning

<p align="center">
  <strong>5G Signal Detection from Wireless Spectrograms</strong><br>
  Master's Project · MIAI 504 — Neural Networks and Deep Learning · 2026–2027
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white">
  <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-2.19-FF6F00?logo=tensorflow&logoColor=white">
  <img alt="Keras" src="https://img.shields.io/badge/Keras-Deep%20Learning-D00000?logo=keras&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white">
  <img alt="MobileNetV2" src="https://img.shields.io/badge/Transfer%20Learning-MobileNetV2-00897B">
</p>

## Overview

5G Sentinel is a deep learning research project that detects the presence of 5G signals in wireless spectrogram images using the WALDO dataset. The project combines telecommunications domain knowledge with computer vision, starting from a custom convolutional neural network (CNN) and progressing to ImageNet-pretrained MobileNetV2.

The study investigates not only classification accuracy, but also minority-class recognition, data integrity, model-selection methodology and reproducibility across random seeds.

**Academic context:** M2 Artificial Intelligence & Data Engineering, Lebanese University.

## Research objectives

- Build a binary classifier for **5G absent (0)** versus **5G present (1)**.
- Evaluate architectural and hyperparameter choices for CNNs trained from scratch.
- Compare frozen and fine-tuned transfer-learning models.
- Investigate potential cross-partition image dependencies and evaluate a separate group-aware split.
- Assess classification performance and training variability using multiple random seeds.

## Dataset and preprocessing

The [WALDO dataset](https://genesys-lab.org/waldo) contains wireless spectrogram images and XML signal annotations. Other signal types in the annotations include LTE, DSSS and radar.

| Dataset characteristic   |         Value |
| ------------------------ | ------------: |
| Original spectrograms    |         1,229 |
| Exact duplicates removed |            78 |
| Unique spectrograms      |     **1,151** |
| 5G absent                |   282 (24.5%) |
| 5G present               |   869 (75.5%) |
| Model input              | 224 × 224 RGB |

Preprocessing includes image–annotation matching, duplicate detection using decoded RGB hashes, image quality and dimension checks, resizing comparisons, class weighting and normalization computed from training data only. Macro-F1 and balanced accuracy complement accuracy because the dataset is imbalanced.

## Methodology

```mermaid
flowchart TD
    A[WALDO spectrograms and XML annotations] --> B[Label extraction and duplicate removal]
    B --> C[Image-quality and similarity audit]
    C --> D[Original stratified image split]
    C --> E[Provisional visual-family-aware split]
    D --> F[CNN baseline, architecture search and tuning]
    F --> G[MobileNetV2 feature extraction and fine-tuning]
    G --> H[Original test evaluation]
    E --> I[Separate model refits and sensitivity evaluation]
    I --> J[Seed stability and focused refinements]
    H --> K[Protocol-qualified comparison]
    J --> K
```

### 1. Custom CNN development

The initial CNN uses two convolutional layers, ReLU, max pooling, global average pooling and a sigmoid output. Four architecture alternatives assess the effects of depth, activation functions, batch normalization and dropout.

An eight-configuration hyperparameter search explores optimizers, learning rates, batch size, dropout and training duration. Threshold selection and checkpoint selection are performed on validation data.

### 2. Transfer learning

MobileNetV2 is initialized with ImageNet weights. Training proceeds in two stages:

1. Freeze the pretrained backbone and train the classification head.
2. Fine-tune the final 30 backbone layers, keeping batch-normalization layers frozen, with a learning rate of `1e-5`.

The comparison quantifies how pretrained visual representations adapt to the spectrogram classification task.

### 3. Dataset-integrity investigation

The project audits exact-image overlap, perceptual hashes (pHash/dHash), structural similarity (SSIM) and fine-grained texture correlation. Three visually suspicious image pairs are grouped in a separate sensitivity experiment.

| Protocol                        | Train | Validation | Test |
| ------------------------------- | ----: | ---------: | ---: |
| Original stratified image split |   805 |        173 |  173 |
| Provisional group-aware split   |   805 |        172 |  174 |

The two protocols are intentionally retained as different experiments. The identified visual relationships do not establish common recording origin.

### 4. Stability and refinement

Controlled experiments across seeds 42, 123 and 2026 compare the custom CNN, mild input noise, learning-rate adjustments, AdamW, gradient clipping and targeted MobileNetV2 fine-tuning alternatives.

## Results

### Original image-level test evaluation

The following figures are recorded in the final notebook (Step 7), with model checkpoints and thresholds selected on validation data.

| Model                      |   Accuracy |   Macro-F1 | Balanced accuracy |
| -------------------------- | ---------: | ---------: | ----------------: |
| Majority-class baseline    |     75.14% |     42.90% |            50.00% |
| Selected custom CNN        |     89.60% |     86.07% |            86.07% |
| Frozen MobileNetV2         |     93.06% |     90.41% |            89.16% |
| **Fine-tuned MobileNetV2** | **96.53%** | **95.28%** |        **94.58%** |

The selected model correctly classified **167 of 173** test spectrograms, achieving 90.70% recall for 5G-absent images and 98.46% recall for 5G-present images.

### Separate group-aware sensitivity evaluation

| Fine-tuned MobileNetV2       | Accuracy | Macro-F1 |
| ---------------------------- | -------: | -------: |
| Original image-level test    |   96.53% |   95.28% |
| Provisional group-aware test |   97.13% |   96.23% |

Performance remained strong when the three detected visual families were kept within individual partitions. These scores are from different test assignments and retrained models; their numerical difference does **not** measure leakage correction.

### Validation stability across three seeds

| Model / training recipe       | Mean macro-F1 | Standard deviation (pp) |
| ----------------------------- | ------------: | ----------------------: |
| Custom CNN reference          |        69.63% |                   13.36 |
| Custom CNN + mild input noise |        87.99% |                    3.01 |
| **Fine-tuned MobileNetV2**    |    **96.07%** |                **0.79** |

These experiments use the same provisional group-aware training and validation partitions and a common 0.50 threshold. Transfer learning provided the strongest performance and consistency; mild training-only input noise was the best retained custom-CNN refinement.

## Technology stack

| Area                          | Tools                               |
| ----------------------------- | ----------------------------------- |
| Deep learning                 | TensorFlow, Keras, CNN, MobileNetV2 |
| Data preprocessing            | NumPy, pandas, Pillow               |
| Similarity and image analysis | SciPy, scikit-image                 |
| Evaluation and splitting      | scikit-learn                        |
| Visualization                 | Matplotlib                          |
| Experiment development        | Python, Jupyter Notebook, Git       |

## Repository structure

```text
.
├── notebooks/             # Main experiment notebooks
├── data/                  # Dataset material and annotations
├── Final_Results/         # Recorded research outputs and model evaluation
├── Final_Results_v2/      # Additional preprocessing results
├── Outliers_Experiment/   # Outlier investigation
├── results/               # Earlier experiment results
└── step1_colab/           # Initial exploration work
```

The principal notebook is `5G_Sentinel_Final_Project_presentable_edition_FINAL.ipynb`. It documents the full experimental sequence and includes recorded plots, metrics, scientific interpretations and references.

## Reproduce the experiments

1. Use Python 3.10 and install the main dependencies:

   ```bash
   python -m pip install tensorflow==2.19.0 numpy pandas matplotlib pillow scipy scikit-image scikit-learn jupyter
   ```

2. Obtain WALDO from its [dataset source](https://genesys-lab.org/waldo) and place its archive in `data/`, or extract the images and XML annotations into `data/waldo_dataset/`. If the repository uses Git LFS pointers for dataset files, install Git LFS and retrieve the actual files.

3. Launch Jupyter from the repository root:

   ```bash
   jupyter notebook
   ```

4. Open the final notebook and execute the sections in order. The notebook locates the repository using its `data/` directory or the optional `WALDO_PROJECT_ROOT` environment variable.

A complete re-execution requires access to the dataset and pretrained ImageNet weights, as well as sufficient training time and storage. A GPU can accelerate training but is not required by the recorded CPU-based setup. New experiment artifacts are written to `Final_Results/Presentable_Run/` to preserve historical research results. Some standalone comparison and reproducibility reports use previously saved artifacts; their provenance is identified in the notebook.

## Research limitations and future work

- WALDO is relatively small and imbalanced.
- Visual similarity checks do not prove recording-session identity. Reliable new-recording generalization remains unverified without authoritative acquisition groups.
- Repeated development decisions on a single validation set can create selection bias. The three-seed analysis is a limited reproducibility check rather than a statistical guarantee.
- A genuinely independent acquisition batch would strengthen future evaluation.

This is an academic research prototype, not a validated live-spectrum monitoring or production deployment system.

## References

- [WALDO dataset — GENESYS Lab](https://genesys-lab.org/waldo)
- [Keras MobileNetV2](https://keras.io/api/applications/mobilenet/)
- [Keras transfer learning and fine-tuning guide](https://keras.io/guides/transfer_learning/)
- [TensorFlow documentation](https://www.tensorflow.org/guide/keras)
- N. Soltani, V. Chaudhary, D. Roy, and K. Chowdhury, [Finding Waldo in the CBRS Band: Signal Detection and Localization in the 3.5 GHz Spectrum](https://genesys-lab.org/papers/waldo.pdf), IEEE GLOBECOM 2022, pp. 4570–4575.

---

**Portfolio repository:** [Amar Masalkhi Farshoukh](https://github.com/amarfarshoukh)  
**MIAI 504 — Neural Networks and Deep Learning | 2026–2027**
