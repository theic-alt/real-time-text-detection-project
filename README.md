# real-time-text-detection-project

# Real-Time Sign Language Detection System

## 📌 Overview
This project is a real-time hand gesture recognition system built using Deep Learning and Computer Vision techniques. It detects and classifies sign language gestures using a webcam feed.

The system uses a Convolutional Neural Network (CNN) model trained on hand gesture images and integrates OpenCV for real-time video processing.

---

## 🎯 Objective
To build an intelligent system that can recognize hand gestures in real-time and assist in communication through sign language.

---

## ⚙️ How It Works
1. The webcam captures live video frames.
2. Each frame is preprocessed (resized, normalized).
3. The trained CNN model (`model.h5`) predicts the gesture.
4. The predicted label is displayed on the screen.
5. A bounding box highlights the detected hand region.

---

## 🧠 Model Details
- Model Type: Convolutional Neural Network (CNN)
- Input Size: 64x64 RGB images
- Output: Gesture class (e.g., A, B, Peace, Thumbs Up)
- Activation: ReLU, Softmax
- Framework: TensorFlow / Keras

---

## 🛠️ Technologies Used
- Python
- OpenCV
- TensorFlow / Keras
- NumPy

---

## 📊 Features
- Real-time gesture detection
- Fast prediction with low latency
- Easy-to-use interface
- Supports multiple gesture classes

---

## 📷 Sample Output
The system successfully detects gestures such as “Peace Sign” in real-time using webcam input. Predictions are displayed with bounding boxes and confidence scores.

---

## 🚧 Challenges
- TensorFlow installation compatibility issues
- Real-time performance optimization
- Lighting and background variations affecting accuracy

---

## 🔮 Future Scope
- Add full sentence recognition
- Improve accuracy using advanced models (ResNet, MobileNet)
- Deploy as a mobile or web application
- Add voice output for accessibility

---

## ▶️ How to Run
```bash
pip install opencv-python tensorflow numpy
python app.py
