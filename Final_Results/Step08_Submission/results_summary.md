# 5G Sentinel — Results Summary

Dataset: WALDO wireless spectrograms + XML annotations
Target: 5G absent (0) versus 5G present (1)
Original matched images: 1,229
Unique images after exact deduplication: 1,151
Split: train 805, validation 173, test 173
Selected custom CNN: original_cnn_seed_2026 (threshold 0.45)
Selected transfer model: MobileNetV2 fine-tuned (threshold 0.55)

## Final held-out test scores

- Always predict 5G: accuracy=0.7514, macro-F1=0.4290, 5G recall=1.0000, no-5G recall=0.0000
- Selected custom CNN: accuracy=0.8960, macro-F1=0.8607, 5G recall=0.9308, no-5G recall=0.7907
- MobileNetV2 frozen: accuracy=0.9306, macro-F1=0.9041, 5G recall=0.9692, no-5G recall=0.8140
- MobileNetV2 fine-tuned: accuracy=0.9653, macro-F1=0.9528, 5G recall=0.9846, no-5G recall=0.9070

## Limitations

- Capture/generation-group independence could not be established.
- Repeated threshold/model tuning on a small validation set risks overfitting.
- Exact duplicates were removed before splitting; dHash screening is not proof of independence.
- The results apply to this labeled spectrogram dataset, not live 5G reception.