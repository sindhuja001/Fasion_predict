# Fasion_predict
# 👕 Fashion MNIST Image Classification Using CNN

## 📌 Project Overview

Fashion MNIST Image Classification is a Deep Learning project that uses a Convolutional Neural Network (CNN) to classify clothing images into 10 different categories.

The project uses TensorFlow and Keras to build, train and evaluate a CNN model. The model learns image features and predicts the clothing category from grayscale images.

The Fashion MNIST dataset is loaded using TensorFlow Datasets (TFDS).

## 🎯 Objectives

- Load the Fashion MNIST dataset.
- Preprocess and normalize image data.
- Visualize sample clothing images.
- Build a CNN model using TensorFlow and Keras.
- Train the model to classify 10 clothing categories.
- Evaluate model performance.
- Visualize actual and predicted classifications.

## 🛠️ Technologies Used

- **Python** – Programming language
- **TensorFlow** – Deep Learning framework
- **TensorFlow Datasets (TFDS)** – Dataset loading
- **Keras** – CNN model development
- **NumPy** – Numerical operations
- **Matplotlib** – Image visualization
- **Google Colab** – Development environment

## 📂 Dataset Information

**Dataset Name:** Fashion MNIST

The dataset contains grayscale clothing images belonging to 10 different categories.

### Dataset Classes

| Label | Clothing Category |
|---|---|
| 0 | T-shirt/top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle boot |

### Dataset Configuration

- Image size: 28 × 28 pixels
- Image channels: 1 (Grayscale)
- Training data: 85% of original training dataset
- Validation data: 15% of original training dataset
- Testing data: Original test dataset
- Batch size: 32
- Training epochs: 5
- Number of classes: 10

## ⚙️ Project Workflow

1. **Dataset Loading:** Load Fashion MNIST using TensorFlow Datasets.
2. **Image Visualization:** Display sample images with their corresponding clothing labels.
3. **Data Preprocessing:** Convert image pixels into floating-point values and normalize them between 0 and 1.
4. **Data Splitting:** Divide the training dataset into training and validation sets.
5. **Batch Processing:** Shuffle and divide the training images into batches of
