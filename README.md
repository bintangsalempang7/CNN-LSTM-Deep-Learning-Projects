# Deep Learning Projects: Image Classification (CNN) & Time-Series Forecasting (LSTM)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN%20%7C%20LSTM-orange)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

This repository contains implementations of **Deep Learning architectures** to address two different case studies: **rice leaf disease classification** using a *Convolutional Neural Network* (CNN) and **daily rainfall forecasting** using a *Long Short-Term Memory* (LSTM) network. This project was developed as part of the Midterm Examination (TTS) for the Deep Learning course.

---

## Project Overview

### 1. Rice Leaf Disease Classification (CNN)

* **Code File:** `672024170_TTS_soal1_CNN.ipynb`
* **Dataset:** *Rice Leaf Disease Extensive Image Dataset*
* **Objective:** To develop an image classification model based on a *Convolutional Neural Network* (CNN) to automatically detect and classify different types of rice leaf diseases.
* **Main Steps:** Image preprocessing (resizing, normalization, and data augmentation), designing convolutional and pooling layers, model training, and performance evaluation using accuracy and a confusion matrix.

### 2. Daily Rainfall Forecasting (LSTM)

* **Code File:** `672024170_TTS_soal2_LSTM.ipynb`
* **Dataset:** *Daily Rainfall Observations from 460 Stations*
* **Objective:** To model meteorological time-series data and forecast daily rainfall using a *Long Short-Term Memory* (LSTM) recurrent neural network.
* **Main Steps:** Data cleaning (handling missing values), feature normalization, time-series sequence/windowing preparation, LSTM model training, and prediction evaluation.

## Dataset Sources

The datasets used in this project are obtained from the open-access **Mendeley Data** repository. They are not included directly in this GitHub repository because their file sizes exceed GitHub's 100 MB individual file upload limit.

* **Dataset 1 (CNN — [Rice Leaf Disease](https://data.mendeley.com/datasets/t46kkgh2yw/1))**
* **Dataset 2 (LSTM — [Daily Rainfall Observations](https://data.mendeley.com/datasets/d7j3s64vvr/3))**

---

## Repository Structure

```text
CNN-LSTM-Deep-Learning-Projects/
├── 672024170_TTS_soal1_CNN.ipynb              # CNN model experiments and training notebook
├── 672024170_TTS_soal2_LSTM.ipynb             # LSTM model experiments and training notebook
├── Laporan_TTS_672024170_Deep Learning.pdf    # Complete report covering methodology, analysis, and evaluation results
└── README.md                                  # Project documentation
```
