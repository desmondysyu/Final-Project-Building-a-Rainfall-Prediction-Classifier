# 🌦️ Australian Weather – Rainfall Prediction Classifier
## 📌 Overview

This project was completed as part of the IBM Data Science Professional Certificate. The goal was to use historical weather data from Australia to build a machine learning classifier that predicts whether it will rain tomorrow.

## 🎯 Objectives

Clean and preprocess weather data for analysis.

Engineer meaningful features (e.g., seasonality from date).

Explore class balance and potential data leakage issues.

Train and evaluate classification models for rainfall prediction.

## 📂 Dataset

Source: Australian Weather Dataset

Features: Temperature, humidity, pressure, wind, rainfall, location, and more.

Target Variable: RainTomorrow (Yes/No).

## 🛠️ Tools & Libraries

Languages: Python

Libraries: pandas, NumPy, scikit-learn, matplotlib, seaborn

Environment: Jupyter Notebook

## 🔍 Key Steps

Data Cleaning & Preparation

Dropped missing values.

Selected relevant locations (Melbourne, Melbourne Airport, Watsonia).

Addressed data granularity and renamed columns.

Feature Engineering

Converted date column to datetime format.

Created a new seasonality feature based on the month.

Class Balance Analysis

Checked for imbalances in rainfall outcomes.

Considered sampling strategies for training.

Modeling & Evaluation

Trained classification models on weather features.

Evaluated accuracy and potential overfitting.

## 📈 Results

Successfully predicted rainfall likelihood using historical weather data.

Identified seasonality and humidity as strong predictors.

Noted class imbalance as a key challenge in model performance.
