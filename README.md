# Handwritten_GAN

A Generative Adversarial Network (GAN) implementation for generating handwritten digit images using the MNIST dataset.

## Project Description

This project implements a vanilla GAN with fully-connected layers to generate realistic handwritten digit images. The model learns to transform random noise vectors into 28x28 grayscale images that resemble human handwriting.

### Features

- Generator network that transforms 100-dimensional latent vectors into digit images
- Discriminator network that distinguishes real from generated images
- Training visualization with loss plots and generated image samples
- GPU acceleration support via CUDA

## Requirements

- Python 3.x
- PyTorch
- torchvision
- numpy
- matplotlib
- tqdm
- Jupyter Notebook

## Usage

1. Open `Handwritten_GAN.ipynb` in Jupyter Notebook
2. Run all cells sequentially
3. The MNIST dataset downloads automatically to `./data/`
4. Generated images are saved to `./generated_images/`

## Author

Jonas dos Santos Silva
Electronics Engineer / Data Scientist
eng.jonas.s@gmail.com
