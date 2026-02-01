# /ml/training

Model training scripts and notebooks.

## Files (planned)

- `train.py` - Main training script
- `data_preprocessing.py` - Image augmentation and preparation
- `evaluate.py` - Model evaluation on test set
- `export.py` - Export to TFLite format
- `notebooks/` - Jupyter notebooks for experimentation

## Training Pipeline

1. **Data Collection**
   - Download spider images from iNaturalist
   - Filter for quality and verified IDs
   - Balance classes

2. **Preprocessing**
   - Resize to model input size
   - Augmentation (rotation, flip, brightness)
   - Train/validation/test split

3. **Training**
   - Transfer learning from MobileNetV3 or EfficientNet
   - Fine-tune on spider dataset
   - Early stopping on validation loss

4. **Evaluation**
   - Test set accuracy
   - Confusion matrix
   - Per-species accuracy

5. **Export**
   - Convert to TensorFlow Lite
   - Quantize for mobile performance
