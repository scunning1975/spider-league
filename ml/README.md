# /ml

Machine learning components for spider identification.

## Purpose

This directory contains everything needed to train, deploy, and serve the spider identification model that powers the core game mechanic.

## Structure

```
ml/
├── models/    # Trained model files
├── training/  # Training scripts and notebooks
└── data/      # Training data and species database
```

## Approach Options

### Option 1: Cloud API (Recommended for MVP)
- Use Google Cloud Vision or AWS Rekognition
- Add custom classification layer for spider species
- Pros: Fast to implement, no training needed
- Cons: Per-request costs, requires internet

### Option 2: Custom Model
- Train on iNaturalist spider dataset
- Use transfer learning (MobileNet, EfficientNet)
- Deploy as API or on-device with TensorFlow Lite
- Pros: Full control, can work offline
- Cons: Requires training data and infrastructure

### Option 3: Hybrid
- On-device for quick classification
- Cloud API for detailed species identification
- Best of both worlds

## Spider Species Database

Beyond identification, we need a database mapping species to:
- Common names
- Geographic distribution
- Typical size ranges
- Venom potency
- Hunting behavior
- Suggested stat ranges for game balance
