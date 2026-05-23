# Smart Driver Drowsiness Detection System

An AI-based driver monitoring system developed using Computer Vision and Machine Learning techniques to detect driver drowsiness and improve road safety.

The project analyzes facial and eye movements in real time to determine whether the driver is drowsy or alert.

## Project Idea

The main objective of the project is to reduce road accidents caused by driver fatigue by building an intelligent monitoring system capable of detecting drowsiness automatically.

The system processes driver images, detects facial features and eyes, extracts important image features, and classifies the driver state using Machine Learning algorithms.

## Project Workflow

Input Image → Face Detection → Eye Detection → Image Enhancement → Feature Extraction → SVM Classification → Driver State Prediction

## Methodology

### 1. Dataset Preparation
The dataset was divided into two classes:
- Drowsy
- Non Drowsy

The system loads and processes images from both categories for training and testing.

### 2. Face Detection
The project uses Haar Cascade Classifiers from OpenCV to detect the driver’s face inside the image.

This step helps isolate the facial region before eye analysis.

### 3. Eye Detection
After detecting the face, the system detects the eye region using Haar Cascade Eye Detection.

The eye area is extracted and resized for further processing.

### 4. Image Enhancement using CLAHE
CLAHE (Contrast Limited Adaptive Histogram Equalization) was applied to improve image lighting and visibility under different illumination conditions.

This improves detection accuracy in low-light or uneven lighting environments.

### 5. Noise Reduction
Gaussian Blur was applied to reduce image noise and smooth the eye region before feature extraction.

### 6. Edge Detection
Canny Edge Detection was used to extract important eye features and edge patterns related to eye openness and drowsiness.

### 7. Data Augmentation
Image flipping was applied to increase dataset diversity and improve model generalization.

### 8. Machine Learning Classification
The extracted feature vectors were used to train a Linear SVM (Support Vector Machine) classifier.

The SVM model learns to distinguish between:
- Drowsy eyes
- Non-drowsy eyes

### 9. Testing & Prediction
The trained model predicts the driver state on new test images and displays:
- Driver status
- Face detection rectangle
- Prediction result

## Technologies Used

- Python
- OpenCV
- NumPy
- Scikit-learn
- Machine Learning
- Haar Cascade
- CLAHE
- Linear SVM

## Features

- Real-Time Driver Monitoring
- Face Detection
- Eye Detection
- Image Enhancement
- Edge Detection
- Drowsiness Classification
- Machine Learning Prediction

## Applications

- Smart Driver Safety Systems
- Automotive AI Systems
- Driver Monitoring Systems
- Accident Prevention Systems
- Intelligent Transportation Systems
