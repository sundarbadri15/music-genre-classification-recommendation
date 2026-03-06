# Music Genre Classification & Recommendation System

## Overview
This project builds a machine learning system to classify music genres and recommend similar songs based on audio features.  
The model is trained on the GTZAN dataset, which contains 1000 audio tracks across 10 different music genres.

## Features
- Music genre classification using Artificial Neural Networks (ANN)
- Audio feature extraction using Librosa
- Content-based music recommendation using cosine similarity
- Machine learning pipeline implemented using Python and TensorFlow

## Technologies Used
- Python
- TensorFlow / Keras
- Scikit-learn
- Librosa
- NumPy
- Pandas
- Jupyter Notebook

## Dataset
This project uses the **GTZAN Music Genre Dataset**.

Dataset details:
- 1000 audio tracks
- 10 genres (blues, classical, country, disco, hiphop, jazz, metal, pop, reggae, rock)
- Each track is 30 seconds long

Dataset link:
https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification

Download the dataset and place it inside the project directory before running the notebook.

## Feature Extraction
The following audio features are extracted from each audio file:
- MFCC (Mel-Frequency Cepstral Coefficients)
- Spectral Centroid
- Zero Crossing Rate

These features are used as inputs to train the neural network model.

## Model Architecture
The classification model uses a fully connected Artificial Neural Network:

Input Layer  
Dense Layer (128 units, ReLU)  
Dense Layer (64 units, ReLU)  
Output Layer (Softmax)

## Model Performance
- Train/Test Split: 80/20
- Classification Accuracy: ~75% on the GTZAN dataset

## Recommendation System
A content-based recommendation system is implemented using cosine similarity.  
Songs with similar audio feature vectors are recommended as similar tracks.

## Project Structure
music-genre-classification-recommendation
│
├── music_genre_classification.ipynb
├── README.md
├── requirements.txt

## Author
Badri Sundar  
B.Tech Computer Science and Engineering  
VIT-AP University

GitHub: https://github.com/sundarbadri15
