# Neural Network Module for Emotion Recognition

This document provides a comprehensive explanation of neural network prototypes built to identify emotions based on datasets. It describes the datasets, architectures, training process, and performance evaluations of the models.  

## Table of Contents

- [Bio Signals Neural Network](#bio-signals-neural-network)
  - [Introduction](#introduction)
  - [Dataset](#dataset)
  - [Network Architecture](#network-architecture)
  - [Training](#training)
  - [Training Evaluation](#training-evaluation)
  - [Performance Evaluation](#performance-evaluation)
  - [Conclusions](#conclusions)

- [CK Neural Network](#ck-neural-network)
  - [Introduction](#introduction-1)
  - [Dataset](#dataset-1)
  - [Network Architecture](#network-architecture-1)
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

#### **Key Components**
1. **Convolutional Layers**:
   - Extract spatial features from the input.
   - Filters: 16, Kernel Size: 2.
2. **LSTM Layer**:
   - Captures temporal dependencies.
   - LSTM Units: 42.
3. **Dropout Layers**:
   - Regularization to reduce overfitting (Conv Dropout: 0.313, LSTM Dropout: 0.389).
4. **Output Layer**:
   - Dense layer with softmax activation for binary classification (High/Low Valence).
5. **Other hyperparameters**
    - Learning rate: 0.0007
    - Kernel Regularizer L1: 1.767e-05,
    - Kernel Regularizer L2: 0.0004

---

### Training

#### Input
The dataset `DATASET_SEQUENCES_x.CSV` was used for training after preprocessing and balancing.

#### Output
The trained model predicts emotion classes from new bio-signal data.

---

### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="600"/>
  <p><strong>Figure 2:</strong> Training and Validation Accuracy/Loss Curves</p>
</div>

**Comments:**
- **Accuracy**: Training and validation curves stabilize around 75% accuracy.
- **Loss**: The model converges with slight validation fluctuations, indicating a reasonable fit with potential for improvement.

---

### Performance Evaluation

#### ROC Curve
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/roc_curve.png" alt="ROC_curve.png" width="600"/>
  <p><strong>Figure 3:</strong> ROC Curve</p>
</div>

**Comments:**
- AUC = 0.85 indicates strong discriminative power between classes.

#### Confusion Matrix
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="600"/>
  <p><strong>Figure 4:</strong> Confusion Matrix</p>
</div>

**Comments:**
- Balanced classification performance.
- Minimal false positives and false negatives, though further optimization is possible.

##### Key Observations

- Architecture: Effective combination of convolutional layers (for spatial feature extraction) and LSTM layers (for temporal dynamics).
- Performance:
- Accuracy: ~75%, indicating a solid baseline.
- AUC: 0.85, showing strong classification potential.
- Confusion Matrix: Balanced performance with minimal misclassification.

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

#### **Key Components**

Key hyperparameters optimized for this architecture:

1. **LSTM layer**
    - Captures temporal dependencies in sequential data.
    - LSTM units: 95 uni
2. **Dropout LSTM**
    - Regularizes the model by preventing overfitting, randomly dropping 41.7% of connections.
    - Quantity: 0.417
3. **Learning rate**
    - Controls the speed of weight adjustments during training.
    - Quantity: 0.012

### Training

#### Input
The dataset `DATASET_SEQUENCES_x.CSV` was used for training after preprocessing and balancing.

#### Output
The trained model predicts emotion classes from new bio-signal data.

---

### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="600"/>
  <p><strong>Figure 6:</strong> Accuracy/Loss Curves</p>
</div>

---

### Performance Evaluation

#### ROC Curve
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/roc_curve.png" alt="ROC_curve.png" width="600"/>
  <p><strong>Figure 7:</strong> ROC Curve</p>
</div>

#### Confusion Matrix
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="600"/>
  <p><strong>Figure 8:</strong> Confusion Matrix</p>
</div>

**Performance Metrics Analysis**

The CK Neural Network achieved the following key performance metrics:

- Accuracy (0.75):
  - Indicates that the model correctly classified 75% of the test samples across all classes. This shows a good baseline performance given the dataset's limited size and class imbalance.

- Precision (0.73):
  - Demonstrates that 73% of the predictions for a specific class were correct. This is particularly important for minimizing false positives in multi-class emotion recognition.

- Recall (0.75):
  - Indicates that the model correctly identified 75% of the true samples for each class. This is critical for ensuring the model captures most true cases, especially for underrepresented classes like Contempt and Fear.

- F1-Score (0.73):
  - Combines precision and recall into a single metric, reflecting a balanced trade-off. The value of 0.73 highlights that the model maintains reasonable performance across all classes without overemphasizing one metric over another.

---

### Conclusions

The CK Neural Network achieves moderate performance, but the class imbalance and limited data size remain challenges. Data augmentation and additional regularization strategies could further improve outcomes.

---

Below are detailed explanations of the two neural networks developed for the AFEW dataset: Arousal and Valence networks. These networks are tailored to predict two emotional dimensions—arousal (high/low) and valence (positive/negative)—from the dataset.

---

## AFEW Neural Networks

### AFEW Arousal Neural Network

#### **Introduction**
The Arousal Neural Network was developed to classify bio-signal data into two classes: High Arousal and Low Arousal. The network leverages convolutional layers for feature extraction and LSTM layers for capturing temporal relationships.

---

#### **Dataset**

##### **Data Characteristics**

- **Timesteps**: 26
- **Number of Classes**: 2 (High/Low)
- **Features**: 22

##### **Data Balancing**

| Set         | Shape (X)         | Shape (Y)       | High         | Low          |
|--------------|-------------------|-----------------|--------------|--------------|
| Training     | (1018, 26, 22)   | (1018, 1)       | 509          | 509          |
| Validation   | (219, 26, 22)    | (219, 1)        | 109          | 110          |
| Test         | (219, 26, 22)    | (219, 1)        | 110          | 109          |

--- 

#### **Network Architecture**

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/arousal_neural_network/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p><strong>Figure 1:</strong> Arousal Neural Network Architecture</p>
</div>

##### Key Components
1. **Convolutional Layers**:
   - Extract spatial features from the input.
   - Filters: 30, Kernel Size: 4.
2. **LSTM Layer**:
   - Captures temporal dependencies.
   - LSTM Units: 134.
3. **Dropout Layers**:
   - Regularization to reduce overfitting (Conv Dropout: 0.296, LSTM Dropout: 0.395).
4. **Output Layer**:
   - Dense layer with softmax activation for binary classification (High/Low Valence).
5. **Other hyperparameters**
    - Learning rate: 0.004
    - Kernel Regularizer L1: 4.457
    - Kernel Regularizer L2: 0.005
---

#### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/arousal_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="600"/>
  <p><strong>Figure 2:</strong> Training and Validation Accuracy/Loss Curves</p>
</div>

##### Comments
- **Accuracy**: Training and validation accuracy stabilize around 65%.
- **Loss**: The model shows convergence, with validation loss slightly higher, indicating mild overfitting.

---

#### Performance Evaluation

##### ROC Curve
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/arousal_neural_network/roc_curve.png" alt="ROC_curve.png" width="600"/>
  <p><strong>Figure 3:</strong> ROC Curve</p>
</div>

- **AUC**: 0.79 indicates good discrimination between High and Low Arousal classes.

##### Confusion Matrix
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/arousal_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="600"/>
  <p><strong>Figure 4:</strong> Confusion Matrix</p>
</div>

- The model performs well, though some misclassifications are observed.

---

### AFEW Valence Neural Network

#### **Introduction**
The Valence Neural Network is designed to predict emotional valence: High Valence (positive) and Low Valence (negative). It uses a similar architecture to the Arousal network, with slight modifications for hyperparameters.

---

#### **Dataset**

##### **Data Characteristics**
- **Timesteps**: 27
- **Number of Classes**: 2 (High/Low Valence)
- **Features**: 22

##### **Data Balancing**
| Set         | Shape (X)         | Shape (Y)       | High Valence | Low Valence |
|--------------|-------------------|-----------------|--------------|-------------|
| Training     | (900, 27, 22)    | (900, 1)        | 450          | 450         |
| Validation   | (194, 27, 22)    | (194, 1)        | 97           | 97          |
| Test         | (194, 27, 22)    | (194, 1)        | 97           | 97          |

---

#### **Network Architecture**

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/valence_neural_network/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p><strong>Figure 5:</strong> Valence Neural Network Architecture</p>
</div>

##### **Key Components**
1. **Convolutional Layers**:
   - Extract spatial features from the input.
   - Filters: 34, Kernel Size: 2.
2. **LSTM Layer**:
   - Captures temporal dependencies.
   - LSTM Units: 25.
3. **Dropout Layers**:
   - Regularization to reduce overfitting (Conv Dropout: 0.423, LSTM Dropout: 0.335).
4. **Output Layer**:
   - Dense layer with softmax activation for binary classification (High/Low Valence).
5. **Other hyperparameters**
    - Learning rate: 0.001
    - Kernel Regularizer L1: 0.0005
    - Kernel Regularizer L2: 3.628e-09

---

#### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/valence_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="600"/>
  <p><strong>Figure 6:</strong> Training and Validation Accuracy/Loss Curves</p>
</div>

##### Comments
- **Accuracy**: Training and validation accuracy stabilize around 66%.
- **Loss**: Validation loss fluctuates, indicating potential issues in generalization.

---

#### Performance Evaluation

##### ROC Curve
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/valence_neural_network/roc_curve.png" alt="ROC_curve.png" width="600"/>
  <p><strong>Figure 7:</strong> ROC Curve</p>
</div>

- **AUC**: 0.68 suggests moderate performance in distinguishing High and Low Valence.

##### Confusion Matrix
<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/valence_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="600"/>
  <p><strong>Figure 8:</strong> Confusion Matrix</p>
</div>

- The model has difficulty differentiating between High and Low Valence, as shown by significant misclassifications.

---

#### Summary of Both Networks

| Metric           | Arousal Network | Valence Network |
|-------------------|-----------------|-----------------|
| Accuracy          | 70%             | 63%             |
| AUC               | 0.79            | 0.68            |
| Strengths         | Good balance    | Moderate        |
| Weaknesses        | Slight overfitting | Generalization issues |

These networks serve as baselines for dimensional emotion recognition. While the Arousal Network achieves promising results, the Valence Network needs further optimization and potentially larger datasets to improve performance.