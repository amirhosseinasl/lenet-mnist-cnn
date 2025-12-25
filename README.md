# LeNet CNN on MNIST

This project implements a simple LeNet-style CNN using TensorFlow/Keras
for handwritten digit classification on the MNIST dataset.

## Model Architecture
- Conv2D (5x5)
- MaxPooling
- Dense (500)
- Softmax (10 classes)

## Training
- Optimizer: Adam
- Loss: Categorical Crossentropy
- Dataset: MNIST

## Run
```bash
python train.py
