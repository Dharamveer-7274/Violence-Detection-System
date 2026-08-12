# Anomaly Detection System for Violence Detection

This project uses deep learning techniques to detect violent activities in videos, with a focus on real-time surveillance and public safety applications. It leverages Inflated 3D Convolutional Networks (I3D) for feature extraction and Multiple Instance Learning (MIL) for classification.

## Key Skills / Tools Used

- Deep Learning
- Computer Vision
- I3D (Inflated 3D ConvNet)
- Multiple Instance Learning (MIL)
- Optical Flow
- PCA (Principal Component Analysis)
- PyTorch
- Feature Extraction
- Video Classification

## Methodology

1. **Feature Extraction**  
   Used I3D models (RGB & optical flow) to extract spatial and temporal features from video segments.

2. **Dimensionality Reduction**  
   Applied PCA to reduce feature vector size and improve model efficiency.

3. **Classification**  
   Trained a Multiple Instance Learning (MIL) classifier to label video segments as 'Violence' or 'Non-Violence'.

## Results

- High accuracy in detecting violent segments
- Effective generalization across various test video clips
- Evaluated using confusion matrix and accuracy metrics

## Future Work

- Fine-tune I3D on violence-specific datasets
- Expand dataset for more violent scenarios
- Deploy for real-time surveillance monitoring
