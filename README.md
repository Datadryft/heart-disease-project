# ❤️ Heart Disease Prediction using Machine Learning

## Overview
This project explores using various Python-based machine learning and data science libraries to build a model capable of predicting whether or not someone has heart disease based on their medical attributes.

## Approach
1. Problem Definition
2. Data
3. Evaluation
4. Features
5. Modelling
6. Experimentation

## 1. Problem Definition
Given clinical parameters about a patient, can we predict whether or not they have heart disease?

## 2. Data
The dataset used is the [Cleveland Heart Disease dataset](https://archive.ics.uci.edu/ml/datasets/heart+Disease) from the UCI Machine Learning Repository, also available on [Kaggle](https://www.kaggle.com/datasets/sumaiyatasmeem/heart-disease-classification-dataset).

## 3. Evaluation
The goal is to reach at least **95% accuracy** in predicting whether or not a patient has heart disease during the proof of concept.

## 4. Features
Key medical attributes used as inputs:
- Age
- Sex
- Chest pain type
- Resting blood pressure
- Cholesterol levels
- Fasting blood sugar
- Resting ECG results
- Max heart rate achieved
- Exercise-induced angina
- And more...

## 5. Modelling
Several machine learning models were tested and compared, including:
- Logistic Regression
- K-Nearest Neighbors
- Random Forest Classifier

## Project Structure
```
heart-disease-project/
│
├── end-to-end-heart-disease-classification.ipynb   # Main notebook
├── .gitignore                                       # Ignores data/env folders
└── README.md                                        # This file
```

## How to Run
1. Clone this repo
2. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/sumaiyatasmeem/heart-disease-classification-dataset) and place it in a `data/` folder
3. Set up a Python environment and install dependencies
4. Open and run the notebook
