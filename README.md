# CNN Fashion MNIST Classifier

This project builds a Convolutional Neural Network (CNN) to classify clothing images using the Fashion MNIST dataset.

## Project Overview

The model classifies images into 10 categories such as:

- T-shirt
- Trouser
- Pullover
- Dress
- Coat
- Sandal
- Sneaker
- Bag
- Ankle Boot

## Tech Stack

Python
TensorFlow / Keras
NumPy
Matplotlib
Seaborn
Scikit-learn

## Model Architecture

Conv2D → ReLU → MaxPooling  
Conv2D → ReLU → MaxPooling  
Conv2D → ReLU  
Flatten  
Dense Layer  
Softmax Output

## Accuracy

~90% Test Accuracy

## Project Structure

cnn-fashion-classifier

notebook  
models  
images  
requirements.txt  
README.md

## Results

Confusion matrix and prediction visualization included.

## Future Improvements

- Hyperparameter tuning
- Data augmentation
- Deployment using Streamlit