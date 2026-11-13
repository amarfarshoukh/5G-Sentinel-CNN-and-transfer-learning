### Step 6.6 — Brief results and interpretation

**Experiment:** The existing small-noise CNN was compared with noise + lower learning rate and noise + mild training-only smoothing, using the same split, three random seeds, and classification threshold (0.50). Error visualizations used **validation images only**.

**Result:** The small-noise reference achieved macro-F1 **0.880 ± 0.030**; the chosen recipe **Small noise (reference)** achieved **0.880 ± 0.030** (mean ± sample SD). Its mean no-5G recall was **0.881**, and its mean epoch-to-epoch validation-loss change was **0.0725**.

**Decision:** Neither new recipe met all the predeclared improvement criteria; retain small noise. Higher macro-F1, lower seed-to-seed variation, and smoother loss are **different objectives**; smoothing alone is not evidence of better classification.

**Limitations:** Three seeds, exploratory validation-guided model development, and a provisional visual-family split. This study did not evaluate the WALDO test partition and does not prove generalization to independent recording sessions.