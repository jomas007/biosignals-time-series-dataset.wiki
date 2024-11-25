Aqui está o README completo com os ajustes feitos:

---

# This module is still in construction

In this module, we will explain how the prototypes of neural networks were built. We will first cover the source of the dataset [here](#bio-signals-dataset). This dataset comes from the previous block, the automatic labeler. Here we are going to use the samples marked by this module to train a neural network to identify emotions.

## Summary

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

- [AFEW Neural Networks](#afew-neural-network)
  - [AFEW Arousal Neural Network](#afew-arousal-neural-network)
    - [Introduction](#introduction-2)
    - [Dataset](#dataset-2)
    - [Network Architecture](#network-architecture-2)
    - [Hyperparameter Tuning](#hyperparameter-tuning-2)
    - [Training](#training-2)
    - [Training Evaluation](#training-evaluation-2)
    - [Performance Evaluation](#performance-evaluation-2)
    - [Conclusions](#conclusions-2)

  - [AFEW Valence Neural Network](#afew-valence-neural-network)
    - [Introduction](#introduction-3)
    - [Dataset](#dataset-3)
    - [Network Architecture](#network-architecture-3)
    - [Hyperparameter Tuning](#hyperparameter-tuning-3)
    - [Training](#training-3)
    - [Training Evaluation](#training-evaluation-3)
    - [Performance Evaluation](#performance-evaluation-3)
    - [Conclusions](#conclusions-3)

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
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p>Figure 1: Network Architecture</p>
</div>

The network incorporates convolutional layers, normalization, and LSTMs for advanced feature extraction from time series data.

### Hyperparameter Tuning

### Training

#### Input

You can use the previously created `DATASET_SEQUENCES_x.CSV` [file](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/DATASET_SEQUENCES_17.CSV) or its [filtered version](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/filtered_sequences_17_m1_30_m3_25_m12_15_e2_20.CSV).

#### Output

The result of the training process is a model, which will be used to make inferences on new video data.

### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="900"/>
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
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/roc_curve.png" alt="ROC_curve.png" width="900"/>
  <p>Figure 3: ROC Curve</p>
</div>

Accuracy: 0.80
Precision: 0.80
Recall: 0.80
F1-Score: 0.80

**AUC:**  
An AUC of 0.85 indicates strong model performance.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/bio-signals_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="900"/>
  <p>Figure 4: Confusion matrix</p>
</div>

**Confusion Matrix:**  
Balanced performance, with room to reduce false positives.

#### Conclusions

To be described.

---

## CK Neural Network

### Introduction

Details about the CK network development will be provided here.

### Dataset

Amount of each emotion sample BEFORE data augmentation:

- surprise:    81
- happy:       65
- disgust:     59
- anger:       39
- sadness:     26
- fear:        21
- contempt:    18
Total: 309

Amount of each emotion sample AFTER data augmentation:

- surprise:    81
- happy:       65
- disgust:     59
- anger:       47
- sadness:     33
- fear:        26
- contempt:    28
Total: 339

#### Detailed dataset description

**Data Information**
- Timesteps: 30
- Number of classes: 7
- Number of features: 22

**Label Mapping**
- 'anger' -> 0
- 'contempt' -> 1
- 'disgust' -> 2
- 'fear' -> 3
- 'happy' -> 4
- 'sadness' -> 5
- 'surprise' -> 6

**Data Summary**
- Shape of X: (339, 30, 22)
- Shape of Y: (339,)
- Sample count per class:
- Class 'anger' (Value 0): 47 samples
- Class 'contempt' (Value 1): 28 samples
- Class 'disgust' (Value 2): 59 samples
- Class 'fear' (Value 3): 26 samples
- Class 'happy' (Value 4): 65 samples
- Class 'sadness' (Value 5): 33 samples
- Class 'surprise' (Value 6): 81 samples

**Training Set**
- Shape of X_train: (237, 30, 22)
- Shape of Y_train: (237, 1)
- Class 'anger' (Value 0): 33 samples
- Class 'contempt' (Value 1): 20 samples
- Class 'disgust' (Value 2): 41 samples
- Class 'fear' (Value 3): 18 samples
- Class 'happy' (Value 4): 45 samples
- Class 'sadness' (Value 5): 23 samples
- Class 'surprise' (Value 6): 57 samples

**Validation Set**
- Shape of X_val: (51, 30, 22)
- Shape of Y_val: (51, 1)
- Class 'anger' (Value 0): 7 samples
- Class 'contempt' (Value 1): 4 samples
- Class 'disgust' (Value 2): 9 samples
- Class 'fear' (Value 3): 4 samples
- Class 'happy' (Value 4): 10 samples
- Class 'sadness' (Value 5): 5 samples
- Class 'surprise' (Value 6): 12 samples

**Test Set**
- Shape of X_test: (51, 30, 22)
- Shape of Y_test: (51, 1)
- Class 'anger' (Value 0): 7 samples
- Class 'contempt' (Value 1): 4 samples
- Class 'disgust' (Value 2): 9 samples
- Class 'fear' (Value 3): 4 samples
- Class 'happy' (Value 4): 10 samples
- Class 'sadness' (Value 5): 5 samples
- Class 'surprise' (Value 6): 12 samples

### Network Architecture

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p>Figure 1: Network Architecture</p>
</div>


### Hyperparameter Tuning

Best params found: {'lstm_units': 95, 'dropout_lstm': 0.41702449854349044, 'learning_rate': 0.012690441398986268}


### Training

To be described.

### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="900"/>
  <p>Figure 2: Accuracy and loss curves</p>
</div>

### Performance Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/roc_curve.png" alt="ROC_curve.png" width="900"/>
  <p>Figure 3: ROC Curve</p>
</div>

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ck+_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="900"/>
  <p>Figure 4: Confusion matrix</p>
</div>

Accuracy: 0.75
Precision: 0.73
Recall: 0.75
F1-Score: 0.73

### Conclusions

To be described.

---

## AFEW Neural Network

### Afew Arousal Neural Network

#### Introduction

Details about the AFEW network development will be provided here.

#### Dataset

**Data Information**

- Timesteps: 27
- Number of classes: 2
- Number of features: 22

**Label Mapping**
- 'high' -> 0
- 'low' -> 1

**Data Before Balancing**
- Shape of X: (1452, 27, 22)
- Shape of Y: (1452,)
- Sample count per class:
- Class 'high' (Value 0): 808 samples
- Class 'low' (Value 1): 644 samples

**Data After Balancing**
- Shape of X: (1288, 27, 22)
- Shape of Y: (1288,)
- Sample count per class:
- Class 'high' (Value 0): 644 samples
- Class 'low' (Value 1): 644 samples

**Training Set**
- Shape of X_train: (900, 27, 22)
- Shape of Y_train: (900, 1)
- Class 'high' (Value 0): 450 samples
- Class 'low' (Value 1): 450 samples

**Validation Set**
- Shape of X_val: (194, 27, 22)
- Shape of Y_val: (194, 1)
- Class 'high' (Value 0): 97 samples
- Class 'low' (Value 1): 97 samples

**Test Set**
- Shape of X_test: (194, 27, 22)
- Shape of Y_test: (194, 1)
- Class 'high' (Value 0): 97 samples
- Class 'low' (Value 1): 97 samples

#### Network Architecture

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/arousal_neural_network/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p>Figure 1: Network Architecture</p>
</div>

#### Hyperparameter Tuning

params = {'conv_filters': 43, 'kernel_size': 5, 'lstm_units': 145, 'dropout_conv': 0.32637355805043977, 'dropout_lstm': 0.2370430852353591, 'learning_rate': 7.917781181243878e-05, 'kernel_regularizer_l1': 0.0007690285741501394, 'kernel_regularizer_l2': 8.728170483644189e-05}


#### Training

To be described.

#### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/arousal_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="900"/>
  <p>Figure 2: Accuracy and loss curves</p>
</div>

#### Performance Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/arousal_neural_network/roc_curve.png" alt="ROC_curve.png" width="900"/>
  <p>Figure 3: ROC Curve</p>
</div>

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/arousal_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="900"/>
  <p>Figure 4: Confusion matrix</p>
</div>

Accuracy: 0.65
Precision: 0.66
Recall: 0.65
F1-Score: 0.65

#### Conclusions

To be described.

### Afew Valence Neural Network

#### Introduction

Details about the AFEW network development will be provided here.

#### Dataset

**Data Information**
- Timesteps: 27
- Number of classes: 2
- Number of features: 22

**Label Mapping**
- 'high' -> 0
- 'low' -> 1

**Data Before Balancing**
- Shape of X: (1452, 27, 22)
- Shape of Y: (1452,)
- Sample count per class:
- Class 'high' (Value 0): 808 samples
- Class 'low' (Value 1): 644 samples

**Data After Balancing**
- Shape of X: (1288, 27, 22)
- Shape of Y: (1288,)
- Sample count per class:
- Class 'high' (Value 0): 644 samples
- Class 'low' (Value 1): 644 samples

**Training Set**
- Shape of X_train: (900, 27, 22)
- Shape of Y_train: (900, 1)
- Class 'high' (Value 0): 450 samples
- Class 'low' (Value 1): 450 samples

**Validation Set**
- Shape of X_val: (194, 27, 22)
- Shape of Y_val: (194, 1)
- Class 'high' (Value 0): 97 samples
- Class 'low' (Value 1): 97 samples

**Test Set**
- Shape of X_test: (194, 27, 22)
- Shape of Y_test: (194, 1)
- Class 'high' (Value 0): 97 samples
- Class 'low' (Value 1): 97 samples


#### Network Architecture

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/valence_neural_network/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p>Figure 1: Network Architecture</p>
</div>

#### Hyperparameter Tuning

Best params found: {'conv_filters': 23, 'kernel_size': 3, 'lstm_units': 65, 'dropout_conv': 0.2758425822707516, 'dropout_lstm': 0.3199563384498149, 'learning_rate': 0.0017161628546610616, 'kernel_regularizer_l1': 0.00024578445738074876, 'kernel_regularizer_l2': 9.957042545527352e-09}

#### Training

To be described.

#### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/valence_neural_network/accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="900"/>
  <p>Figure 2: Accuracy and loss curves</p>
</div>

#### Performance Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/valence_neural_network/roc_curve.png" alt="ROC_curve.png" width="900"/>
  <p>Figure 3: ROC Curve</p>
</div>

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/afew_neural_networks/valence_neural_network/confusion_matrix.png" alt="Confusion_matrix.png" width="900"/>
  <p>Figure 4: Confusion matrix</p>
</div>

Accuracy: 0.56
Precision: 0.56
Recall: 0.56
F1-Score: 0.56

#### Conclusions

To be described.

---

Se precisar de algo mais ou de ajuda para preencher as seções em branco, é só avisar!
