# Hand Gesture Recognition using CNN

This project implements a **Hand Gesture Recognition System** using the LeapGestRecog dataset. 
The model is built with **Convolutional Neural Networks (CNNs)** to classify different hand gestures from grayscale images.

## Dataset
The dataset used is the [LeapGestRecog dataset](https://www.kaggle.com/datasets/gti-upm/leapgestrecog), which contains 10 classes of hand gestures collected from multiple users.

## Project Workflow
1. Load and preprocess images (grayscale, resize to 64x64, normalization).
2. Split dataset into training and testing sets.
3. Train a CNN model using TensorFlow/Keras.
4. Evaluate the model accuracy on unseen test data.
5. Predict random gesture images and test with webcam input.

## Requirements
Install the dependencies using:
```bash
pip install -r requirements.txt
```

## How to Run
1. Download the dataset from [LeapGestRecog](https://www.kaggle.com/datasets/gti-upm/leapgestrecog).
2. Place the dataset in your project folder (e.g., `HandGestureDataset/leapGestRecog`).
3. Open and run the Jupyter Notebook `HandGestureRecognition.ipynb` step by step.
4. Try real-time gesture recognition with your webcam (press 'q' to exit).

---
✅ This project was developed as part of **SkillCraft Technology Internship - Task 3**.
