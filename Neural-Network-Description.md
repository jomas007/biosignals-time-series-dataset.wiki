Aqui está o README completo com os ajustes feitos:

---

# This module is still in construction

In this module, we will explain how the prototypes of neural networks were built. We will first cover the source of the dataset [here](#bio-signals-dataset). This dataset comes from the previous block, the automatic labeler. Here we are going to use the samples marked by this module to train a neural network to identify emotions.

## Summary

- [Bio Signals Neural Network](#bio-signals-neural-network)
  - [Introduction](#bio-signals-introduction)
  - [Dataset](#bio-signals-dataset)
  - [Network Architecture](#bio-signals-network-architecture)
  - [Hyperparameter Tuning](#bio-signals-hyperparameter-tuning)
  - [Training](#bio-signals-training)
  - [Training Evaluation](#bio-signals-training-evaluation)
  - [Performance Evaluation](#bio-signals-performance-evaluation)
  - [Conclusions](#bio-signals-conclusions)

- [CK Neural Network](#ck-neural-network)
  - [Introduction](#ck-introduction)
  - [Dataset](#ck-dataset)
  - [Network Architecture](#ck-network-architecture)
  - [Hyperparameter Tuning](#ck-hyperparameter-tuning)
  - [Training](#ck-training)
  - [Training Evaluation](#ck-training-evaluation)
  - [Performance Evaluation](#ck-performance-evaluation)
  - [Conclusions](#ck-conclusions)

- [AFEW Neural Network](#afew-neural-network)
  - [Introduction](#afew-introduction)
  - [Dataset](#afew-dataset)
  - [Network Architecture](#afew-network-architecture)
  - [Hyperparameter Tuning](#afew-hyperparameter-tuning)
  - [Training](#afew-training)
  - [Training Evaluation](#afew-training-evaluation)
  - [Performance Evaluation](#afew-performance-evaluation)
  - [Conclusions](#afew-conclusions)

---

## Bio Signals Neural Network

### Introduction

This section introduces the development of the neural network trained on bio-signal datasets, including its architecture and training process.

### Dataset

First, we prepare the data from all the labeled videos in the [Dataset folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Dataset) and consolidate it into a single file, called `DATASET_SEQUENCES_x.CSV` ([example](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/DATASET_SEQUENCES_2.CSV)).

This dataset is the result of the marking process described in flow 5.5.2. It consists of 3046 matrices, with varying row counts and 22 columns. Each matrix represents an emotion, where the rows represent frames and the columns represent facial measurements and some additional information.

After class balancing and normalization, each matrix is padded to 31 rows, ensuring consistency. The dataset is split into training (70%), test (15%), and validation (15%) sets.

**Split Summary:**

**Data Before Balancing**
- Shape of X: (3046, 31, 22)
- Shape of Y: (3046,)
- Sample count per class:
- Class 'happy' (Value 0): 1138 samples
- Class 'neutral' (Value 1): 1908 samples

**Data After Balancing**
- Shape of X: (2276, 31, 22)
- Shape of Y: (2276,)
- Sample count per class:
- Class 'happy' (Value 0): 1138 samples
- Class 'neutral' (Value 1): 1138 samples

**Training Set**
- Shape of X_train: (1592, 31, 22)
- Shape of Y_train: (1592, 1)
- Class 'happy' (Value 0): 796 samples
- Class 'neutral' (Value 1): 796 samples

**Validation Set**
- Shape of X_val: (342, 31, 22)
- Shape of Y_val: (342, 1)
- Class 'happy' (Value 0): 171 samples
- Class 'neutral' (Value 1): 171 samples

**Test Set**
- Shape of X_test: (342, 31, 22)
- Shape of Y_test: (342, 1)
- Class 'happy' (Value 0): 171 samples
- Class 'neutral' (Value 1): 171 samples

### Network Architecture

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p>Figure 1: Network Architecture</p>
</div>

The network incorporates convolutional layers, normalization, and LSTMs for advanced feature extraction from time series data.

### Training

#### Input

You can use the previously created `DATASET_SEQUENCES_x.CSV` [file](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/DATASET_SEQUENCES_17.CSV) or its [filtered version](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/filtered_sequences_17_m1_30_m3_25_m12_15_e2_20.CSV).

#### Output

The result of the training process is a model, which will be used to make inferences on new video data.

### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/Accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="900"/>
  <p>Figure 2: Accuracy and loss curves</p>
</div>

**Model Metrics:**

**Accuracy:**

- Training accuracy stabilizes around 75%.
- Validation accuracy stabilizes between 70-75%.

**Loss:**

- Training and validation losses converge toward 0.5, showing room for optimization.

### Performance Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ROC_curve.png" alt="ROC_curve.png" width="900"/>
  <p>Figure 3: ROC Curve</p>
</div>

**AUC:**  
An AUC of 0.85 indicates strong model performance.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/Confusion_matrix.png" alt="Confusion_matrix.png" width="900"/>
  <p>Figure 4: Confusion matrix</p>
</div>

**Confusion Matrix:**  
Balanced performance, with room to reduce false positives.

---

## CK Neural Network

### Introduction

Details about the CK network development will be provided here.

### Dataset

To be described.

### Network Architecture

To be described.

### Hyperparameter Tuning

To be described.

### Training

To be described.

### Training Evaluation

To be described.

### Performance Evaluation

To be described.

### Conclusions

To be described.

---

## AFEW Neural Network

### Introduction

Details about the AFEW network development will be provided here.

### Dataset

To be described.

### Network Architecture

To be described.

### Hyperparameter Tuning

To be described.

### Training

To be described.

### Training Evaluation

To be described.

### Performance Evaluation

To be described.

### Conclusions

To be described.

---

Se precisar de algo mais ou de ajuda para preencher as seções em branco, é só avisar!
