# Thermal Image Generation using a Hybrid GAN

## Overview
This project implements a Hybrid GAN architecture to generate synthetic thermal images.  
The goal is to augment limited thermal datasets and support downstream computer vision tasks such as detection, segmentation, or classification in low-visibility conditions.

## Why Thermal + GAN?
Thermal datasets are often small and expensive to collect. GAN-based generation can:
- Increase data diversity
- Reduce overfitting when training thermal vision models
- Improve robustness across environments and devices

## Methodology
### 1) Data Preparation
- Load thermal images
- Resize / normalize images
- Split into training/validation sets

### 2) Model Architecture (Hybrid GAN)
- **Generator:** learns to synthesize realistic thermal-like textures and shapes
- **Discriminator:** distinguishes real vs generated thermal images
- **Hybrid aspect:** combines multiple blocks/strategies (e.g., convolutional backbone + stabilization tricks)
  
> Note: The exact architecture details are implemented in the notebook.

### 3) Training
- Adversarial training loop (Generator vs Discriminator)
- Loss monitoring and stability techniques (as shown in the notebook)
- Periodic sampling to visualize output quality

## Results
The model generates synthetic thermal images that resemble real samples and can be used for:
- Dataset augmentation
- Benchmarking generative approaches on thermal imaging
- Supporting thermal-based CV pipelines

*(Optional: add example images in /assets and link them here)*

## Technologies
- Python
- TensorFlow / Keras (or PyTorch if applicable)
- NumPy, Matplotlib
- OpenCV / Pillow

## How to Run
1. Clone the repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
