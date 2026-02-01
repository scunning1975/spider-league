# /ml/models

Trained model files for spider identification.

## Contents (planned)

- `spider_classifier.tflite` - TensorFlow Lite model for on-device inference
- `spider_classifier.h5` - Full Keras model for server-side inference
- `labels.json` - Class labels (spider species)
- `model_metadata.json` - Model version, accuracy, training date

## Model Requirements

- Input: Image (224x224 or 299x299 RGB)
- Output: Probability distribution over spider species
- Target: Top-5 accuracy > 80% on common species

## Version Control

Large model files should use Git LFS:
```bash
git lfs track "*.tflite"
git lfs track "*.h5"
```
