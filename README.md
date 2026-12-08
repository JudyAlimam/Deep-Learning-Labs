# Deep Learning Labs 🧠

My lab work for **CS4085 Deep Learning** at Effat University (instructor: Dr. Naila Marir). The labs start with neural networks written from scratch in NumPy and end with CNNs, object detection and semantic segmentation in TensorFlow/Keras.

| # | Lab | What I built | Tools |
|---|---|---|---|
| 1 | [Logistic Regression as a Neural Network](DL_Lab1.ipynb) | Image classifier with forward and backward propagation and gradient descent, written from scratch | NumPy |
| 2 | [Planar Data Classification](DL_Lab2.ipynb) | First neural network with one hidden layer, compared against logistic regression | NumPy |
| 3 | [Weight Initialization](DL_Lab3.ipynb) | Zero vs random vs He initialization and their effect on training | NumPy |
| 4 | [Regularization](DL_Lab4.ipynb) | L2 regularization and dropout from scratch to fight overfitting | NumPy |
| 5 | [CNN Applications](DL_Lab5.ipynb) | Smile detector (Sequential API) and sign-language digit classifier (Functional API) | TensorFlow, Keras |
| 6 | [Car Detection with YOLO](DL_Lab6.ipynb) | Perception module for a self-driving car: box filtering, IoU and non-max suppression on YOLOv2 outputs | TensorFlow |
| 7 | [Image Segmentation with U-Net](DL_Lab7.ipynb) | Pixel-level road-scene segmentation (road, car, pedestrian, sidewalk) | TensorFlow, Keras |

## Running the labs

The notebooks were written for **Google Colab**. Labs 6 and 7 expect the course data (pre-trained YOLO weights, CARLA camera images and masks) in Google Drive, and that data isn't included here.

## Related

I apply these foundations in [LABEEB](https://github.com/JudyAlimam/LABEEB), a project that uses distilled LSTMs with MC Dropout uncertainty for desalination plants.
