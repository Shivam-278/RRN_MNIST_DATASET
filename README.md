MNIST Digit Classification using RNN (PyTorch)

This project implements a Recurrent Neural Network (RNN) to classify handwritten digits from the MNIST dataset using PyTorch. Although Convolutional Neural Networks (CNNs) are typically used for image classification, this project explores how an RNN can be applied by treating each image as a sequence.

The MNIST dataset consists of 28×28 grayscale images of handwritten digits (0–9). In this implementation, each image is interpreted as a sequence of 28 rows, where each row contains 28 pixel values. The RNN processes these rows sequentially, learning patterns across the image before producing a final prediction.
