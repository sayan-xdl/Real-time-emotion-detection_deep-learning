# Emotion detection using Deep learning
This is a real-time emotion detection system built from scratch using Convolutional neural network(CNN).It shows emotions like Happy,Sad,Disguist,Fear,Angry,Surprise,Neutral in real-time by webcam.

## Features:
- This system runs in real-time.
- It can detect various emotions(e.g-happy,sad,angry etc).
- It creates a bounding box around the face and follow the face.
- Shows emotion labels on top of the bounding box.
- If the emotion changes,the label also changes.

## Tech stack:
- Python
- OpenCV
- Tensorflow/Keras
- Numpy
- Matplotlib

## Project structure:
- emotion-detection.ipynb -> model training.
- main.py -> inference/real-time emotion detection using open-CV.
- haarcascade_frontalface_default.xml -> face detection cascade.
- .gitignore -> ignore files/folders.

## How to download the model:
Download the trained emotion detection model from here:https://drive.google.com/file/d/1wkCuME9INM6tlpiE5T_hgMAlFdVR8CuF/view?usp=sharing. Place it in project folder before run "main.py".

## How to download dataset:
Dataset link-https://www.kaggle.com/datasets/jonathanoheix/face-expression-recognition-dataset

## How to run:
1. Clone the repo.
2. Install dependencies.
3. run main.py to detect emotions in real-time.

## What I learned:
- Build a CNN model from scratch.
- Train the model using emotion dataset.
- Understood image preprocessing(grayscale,normalization).
- Implemented real-time emotion detection using OpenCV.
- Learned how frame by frame prediction works in real time.
- Managed model saving/loading properly.



