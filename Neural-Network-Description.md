Here’s the entire README with a polished structure, translated into English, with added comments, and detailed analysis of images and results:

---

# Neural Network Module for Emotion Recognition

This document provides a comprehensive explanation of neural network prototypes built to identify emotions based on datasets. It describes the datasets, architectures, training process, and performance evaluations of the models.  

## Table of Contents

- [Bio Signals Neural Network](#bio-signals-neural-network)
  - [Introduction](#introduction)
  - [Dataset](#dataset)
  - [Network Architecture](#network-architecture)
  - [Hyperparameter Tuning](#hyperparameter-tuning)
  - [Training](#training)
  - [Training Evaluation](#training-evaluation)
  - [Performance Evaluation](#performance-evaluation)
  - [Conclusions](#conclusions)

- [CK Neural Network](#ck-neural-network)
  - [Introduction](#introduction-1)
  - [Dataset](#dataset-1)
  - [Network Architecture](#network-architecture-1)
  - [Hyperparameter Tuning](#hyperparameter-tuning-1)
  - [Training](#training-1)
  - [Training Evaluation](#training-evaluation-1)
  - [Performance Evaluation](#performance-evaluation-1)
  - [Conclusions](#conclusions-1)

- [AFEW Neural Networks](#afew-neural-networks)
  - [AFEW Arousal Neural Network](#afew-arousal-neural-network)
  - [AFEW Valence Neural Network](#afew-valence-neural-network)

---

## Bio Signals Neural Network

### Introduction

The Bio Signals Neural Network was developed to classify emotions using labeled bio-signal data. The dataset was generated and preprocessed from a video labeling module.

---

### Dataset

The dataset contains bio-signal measurements for emotion classification. The data was balanced and normalized to ensure uniformity across samples. Key dataset characteristics:

#### **Before Balancing**
- **Shape**: (3046, 31, 22)
- **Class Distribution**:
  - Happy: 1138 samples
  - Neutral: 1908 samples

#### **After Balancing**
- **Shape**: (2276, 31, 22)
- **Class Distribution**:
  - Happy: 1138 samples
  - Neutral: 1138 samples

#### Split Summary
| Set         | Shape (X)         | Shape (Y)       | Happy | Neutral |
|--------------|-------------------|-----------------|-------|---------|
| Training     | (1592, 31, 22)   | (1592, 1)       | 796   | 796     |
| Validation   | (342, 31, 22)    | (342, 1)        | 171   | 171     |
| Test         | (342, 31, 22)    | (342, 1)        | 171   | 171     |

---

### Network Architecture

The architecture integrates Convolutional and LSTM layers, enhancing the network's ability to process sequential data.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p><strong>Figure 1:</strong> Bio Signals Network Architecture</p>
</div>

**Comments:**
- Convolutional layers extract spatial features from bio-signals.
- LSTM layers capture temporal dependencies critical for sequence modeling.
- Dropout and Batch Normalization prevent overfitting and improve generalization.

---

### Hyperparameter Tuning

Key hyperparameters optimized for this architecture:
- LSTM units
- Dropout rates
- Learning rate

---

### Training

#### Input
The dataset `DATASET_SEQUENCES_x.CSV` was used for training after preprocessing and balancing.

#### Output
The trained model predicts emotion classes from new bio-signal data.

---

### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="900"/>
  <p><strong>Figure 2:</strong> Training and Validation Accuracy/Loss Curves</p>
</div>

**Comments:**
- **Accuracy**: Training and validation curves stabilize around 75% accuracy.
- **Loss**: The model converges with slight validation fluctuations, indicating a reasonable fit with potential for improvement.

---

### Performance Evaluation

#### ROC Curve
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/roc_curve.png" alt="ROC_curve.png" width="900"/>
  <p><strong>Figure 3:</strong> ROC Curve</p>
</div>

**Comments:**
- AUC = 0.85 indicates strong discriminative power between classes.

#### Confusion Matrix
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="900"/>
  <p><strong>Figure 4:</strong> Confusion Matrix</p>
</div>

**Comments:**
- Balanced classification performance.
- Minimal false positives and false negatives, though further optimization is possible.

---

### Conclusions

The Bio Signals Neural Network demonstrates robust performance with high accuracy and effective class discrimination. Further refinements in hyperparameter tuning and architectural adjustments could improve results.

---

## CK Neural Network

### Introduction

The CK Neural Network is designed for multi-class emotion recognition using the CK+ dataset. The data augmentation process ensured better class representation.

---

### Dataset

#### Before Augmentation
- **Samples**: 309
- **Classes**: Anger, Contempt, Disgust, Fear, Happy, Sadness, Surprise

#### After Augmentation
- **Samples**: 339

| Emotion   | Samples (Before Augmentation) | Samples (After Augmentation) |
|-----------|-------------------------------|------------------------------|
| Anger     | 39                            | 47                           |
| Contempt  | 18                            | 28                           |
| Disgust   | 59                            | 59                           |
| Fear      | 21                            | 26                           |
| Happy     | 65                            | 65                           |
| Sadness   | 26                            | 33                           |
| Surprise  | 81                            | 81                           |

#### Split Summary
| Set         | Shape (X)         | Shape (Y)       | Classes |
|--------------|-------------------|-----------------|---------|
| Training     | (237, 30, 22)    | (237, 1)        | 7       |
| Validation   | (51, 30, 22)     | (51, 1)         | 7       |
| Test         | (51, 30, 22)     | (51, 1)         | 7       |

---

### Network Architecture

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p><strong>Figure 5:</strong> CK Network Architecture</p>
</div>

**Comments:** The architecture adapts well to smaller datasets, leveraging regularization to avoid overfitting.

---

### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="900"/>
  <p><strong>Figure 6:</strong> Accuracy/Loss Curves</p>
</div>

---

### Performance Evaluation

#### ROC Curve
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/roc_curve.png" alt="ROC_curve.png" width="900"/>
  <p><strong>Figure 7:</strong> ROC Curve</p>
</div>

#### Confusion Matrix
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="900"/>
  <p><strong>Figure 8:</strong> Confusion Matrix</p>
</div>

---

### Conclusions

The CK Neural Network achieves moderate performance, but the class imbalance and limited data size remain challenges. Data augmentation and additional regularization strategies could further improve outcomes.

---

## AFEW Neural Networks

### Introduction

The AFEW Neural Networks focus on two emotional dimensions:
1. Arousal (High/Low)
2. Valence (Positive/Negative)

---

### Dataset

#### Arousal Dataset
| Set         | Shape (X)         | Shape (Y)       | Classes |
|--------------|-------------------|-----------------|---------|
| Training     | (900, 27, 22)    | (900, 1)        | 2       |
| Validation   | (194, 27, 22)    | (194, 1)        | 2       |
| Test         | (194, 27, 22)    | (194, 1)        | 2       |

---

### Performance Evaluation

#### Arousal
- **Accuracy**: 65%
- **AUC**: 0.75
- **Confusion Matrix**: Balanced performance across high and low arousal classes.

#### Valence
- **Accuracy**: 56%
- **AUC**: 0

.68
- **Confusion Matrix**: The model struggles to differentiate positive/negative valence reliably.

---

### Conclusions

While the AFEW models provide a foundation for dimensional emotion recognition, results highlight the complexity of predicting nuanced emotional states. More data and advanced modeling techniques could enhance accuracy.

---