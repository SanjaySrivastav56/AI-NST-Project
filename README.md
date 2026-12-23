# AI-NST-Project
An AI-powered Neural Style Transfer application built using Python, PyTorch, and Flask. It uses Adaptive Instance Normalization (AdaIN) and a VGG19-based encoder to transform ordinary images into artistic creations by blending the content of one image with the visual style of another.

# AI Neural Style Transfer

## Overview
AI Neural Style Transfer is a deep learning-based application that combines the content of one image with the artistic style of another to generate a visually transformed image.

The project uses **Adaptive Instance Normalization (AdaIN)** to transfer artistic styles while preserving the structural details of the original content image. It leverages a VGG19-based encoder and a trained decoder built using PyTorch.

## Key Features
- Upload a content image and a reference style image.
- Apply artistic styles using Adaptive Instance Normalization (AdaIN).
- Preserve the structural information of the original image.
- Generate stylized images using deep learning.
- Web-based interface powered by Flask.

## Technologies Used
- Python
- PyTorch
- Torchvision
- Flask
- NumPy
- Pillow
- VGG19
- Adaptive Instance Normalization (AdaIN)

## How It Works
1. Upload a content image.
2. Upload a style reference image.
3. The VGG19 encoder extracts feature representations from both images.
4. AdaIN aligns the feature statistics of the content image with those of the style image.
5. The trained decoder reconstructs the final stylized image.
6. View the generated output through the web interface.

## Project Objective
To demonstrate how deep learning and computer vision can be used to combine artistic creativity with neural networks, enabling automated artistic image transformation.
