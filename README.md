# Edge Aware Pavement Crack Detection

A deep learning project implementing crack segmentation for pavement inspection using a CrackU-Net style U-Net architecture with an edge-aware loss variant.

## Overview

This project aims to train a crack segmentation model on the **CrackDataset_DL_HY** dataset. The notebook implements a U-Net based architecture for pixel-wise pavement crack detection with experimental edge-aware loss functions to improve detection accuracy on crack boundaries.

## Key Features

- **Semantic Segmentation**: Pixel-level binary classification for crack detection
- **CrackU-Net Architecture**: U-Net style convolutional neural network optimized for crack detection
- **Edge-Aware Loss**: Custom loss variants to emphasize crack edges during training
- **Dataset**: Uses CrackDataset_DL_HY with 470 pavement images and binary ground-truth masks
- **Comprehensive Metrics**: Tracks Accuracy, Precision, Recall, F1-Score, and IoU (Jaccard Index)

## Dataset

- **Size**: 470 pavement images with corresponding pixel-level masks
- **Format**: RGB images paired with grayscale binary ground-truth labels
- **Source**: CrackDataset_DL_HY (semantic segmentation subset)
- **Preprocessing**: Image augmentation and data split for training/validation

## Technologies Used

- **PyTorch**: Deep learning framework
- **TorchVision**: Computer vision utilities and transforms
- **TorchMetrics**: Evaluation metrics (F1, IoU, Precision, Recall, Accuracy)
- **OpenCV**: Image processing
- **scikit-learn**: Data splitting utilities
- **Matplotlib**: Visualization
- **PIL**: Image loading and manipulation

## Main Sections

### 1. Data Loading
- Loads pavement images and binary masks from the CrackDataset_DL_HY
- Separates grayscale masks from RGB images automatically
- Provides visualization of overlayed predictions on original images

### 2. Helper Functions
- `stem()`: Match image files with mask files by filename
- `read_rgb()`: Consistent RGB image loading
- `read_mask()`: Grayscale mask loading
- `show_overlay()`: Visualize masks over original images for verification

### 3. Model Training
- Implements CrackU-Net architecture
- Custom edge-aware loss function for improved boundary detection
- Training loop with comprehensive logging and metric tracking

### 4. Evaluation
- Binary classification metrics (Accuracy, Precision, Recall, F1-Score)
- Semantic segmentation metrics (Jaccard Index / IoU)
- Visualization of model predictions

## References

- Huyan, J., Li, W., Tighe, S., Xu, Z., & Zhai, J. **CrackU-net: A novel deep convolutional neural network for pixelwise pavement crack detection.** *Structural Control and Health Monitoring*
- Huyan, J., Li, W., Tighe, S., Zhai, J., Xu, Z., & Chen, Y. (2019). **Detection of sealed and unsealed cracks with complex backgrounds using deep convolutional neural network.** *Automation in Construction*

## Getting Started

1. Install dependencies:
   ```bash
   pip install torch torchvision torchmetrics opencv-python scikit-learn matplotlib pillow
   ```

2. Download or mount the CrackDataset_DL_HY

3. Run the notebook to train the model and evaluate on test data

## Project Structure

- `edge-aware-pavement-crack-detection.ipynb`: Main training notebook
- `README.md`: Project documentation (this file)

## Future Improvements

- Implement additional edge-aware loss variants
- Experiment with different backbone architectures
- Add data augmentation strategies
- Deploy model as inference API
- Benchmark against other SOTA methods

---

**Author**: Mogboella  
**Last Updated**: 2026-01-08
