# /src/services/ml

Machine learning integration for spider identification.

## Files (planned)

- `spiderIdentifier.ts` - Main identification service
- `imagePreprocessing.ts` - Image preparation for ML model
- `speciesDatabase.ts` - Spider species info and stat ranges
- `types.ts` - ML-related TypeScript types

## Identification Flow

1. User captures/uploads spider photo
2. Image is preprocessed (resize, normalize)
3. Image sent to ML model (cloud API or on-device)
4. Model returns species predictions with confidence scores
5. Top prediction used to look up species attributes
6. Stat ranges presented to user for assignment

## Options for ML

- **Cloud API**: Google Cloud Vision, AWS Rekognition, or custom model
- **On-device**: TensorFlow Lite model bundled with app
- **Hybrid**: On-device for speed, cloud for accuracy
