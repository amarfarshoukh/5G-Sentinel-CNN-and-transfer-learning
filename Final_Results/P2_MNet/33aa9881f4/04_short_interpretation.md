### Step 6.7 — Results and Scientific Interpretation

We compared the original MobileNetV2 fine-tuning recipe with **last 15 unfrozen layers** and **a smaller fine-tuning learning rate**, using the same train/validation split, three seeds, and fixed threshold 0.50.

The original model achieved **0.961 ± 0.008** validation macro-F1 (mean ± SD). The last-15-layer model obtained **0.935 ± 0.009**; lower learning rate obtained **0.941 ± 0.005**.

**Decision:** Neither focused change met the predefined improvement criteria; retain the original fine-tuned MobileNetV2. Occasional loss spikes do not imply poor seed-to-seed reproducibility, and smoother loss alone is insufficient grounds for selection.

**Limitations:** Only three seeds and the repeatedly used WALDO validation split; the proposed groups are based on visual relationships, **not verified recording sessions**. **No test images were evaluated in Step 6.7.**