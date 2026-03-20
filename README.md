# mnist-gan-tensorflow
Beginner-friendly implementation of a GAN on the MNIST dataset using TensorFlow/Keras, with baseline and improved models.

# MNIST GAN (TensorFlow)

This repository contains a beginner-friendly implementation of a Generative Adversarial Network (GAN) trained on the MNIST dataset using TensorFlow/Keras.

The project demonstrates the baseline GAN setup, identifies training issues, and applies improvements to enhance generated image quality.

---

## Objective

- Understand GAN architecture (Generator + Discriminator)
- Implement a baseline GAN
- Analyze training instability
- Improve model performance
- Compare results before and after modification

---

## Dataset

- **MNIST Handwritten Digits**
- 60,000 training images
- Image size: 28 × 28 (grayscale)

---

## Model Architecture

### Generator
- Input: Random noise vector (latent dimension = 100)
- Dense layers with ReLU activation
- Output layer with Sigmoid activation (784 units)
- Reshaped to 28 × 28 image

### Discriminator
- Input: Flattened image (784)
- Dense layers with ReLU activation
- Output: Binary classification (real vs fake)

---

## Loss Function

- Binary Cross-Entropy Loss
- Generator tries to fool discriminator
- Discriminator tries to distinguish real vs fake

---

## Training Process

1. Sample real images from dataset
2. Generate fake images from noise
3. Train discriminator on real + fake images
4. Train generator to fool discriminator
5. Repeat for multiple epochs

---

## Results

### Baseline Model
- Generated images appeared as noise
- Poor learning due to limited architecture

### Improved Model
- Increased generator capacity
- Balanced training between generator and discriminator
- More epochs

Result:
- Generated images show recognizable digit patterns

<img width="423" height="424" alt="image" src="https://github.com/user-attachments/assets/c90ea60d-b12c-4e4e-963a-19094496b1f0" />


---

## Key Challenges

- GAN training instability
- Mode collapse
- Imbalance between generator and discriminator

---

## Improvements Applied

- Increased generator layers (128 → 256 → 512)
- Adjusted training balance
- Increased training epochs
- Reduced discriminator dominance

---

## How to Run

```bash
pip install tensorflow matplotlib numpy
