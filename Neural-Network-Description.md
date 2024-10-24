# This module is still in constrution...

In this module, we will explain how the neural network was built. We will first cover the source of the dataset [here](#dataset). This dataset comes from the previous block, the automatic labeler. Here we are going to use the samples marked by this module to train a neural network to identify emotions.

## Summary

- [Introduction](#introduction)
- [Dataset](#dataset)
    - [Balancing](#balancing)
    - [Normalization](#normalization)
- [Dataset Preprocessing](#pre-processing)
- [Network Architecture](#network-architecture)
- [Hyperparameter Tuning](#hyperparameter-tuning)
- [Training](#training)
    - [Input](#input)
    - [Output](#output)
- [Training Evaluation](#training-evaluation)
- [Performance Evaluation](#performance-evaluation)
- [Inferences](#inferences)
- [Conclusions](#conclusions)

### Network Architecture

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/neural-network-architecture.png" alt="Neural_network_architecture.png" width="900"/>
  <p>Figure 1: Network Architecture</p>
</div>

The architecture of the main network is significantly more complex than the one trained for CK+, as convolutional and normalization layers were incorporated into this structure. The complexity increases proportionally to the size of the sample set and the features for each sample. In this case, the generated dataset reached a volume about 20 times larger than CK+ and contains 81 more timesteps per time series.

In detail, the additional layers in this neural network are:

- **Convolution Layer:** 1D convolution to extract local features from the time series, useful for detecting local patterns over time.
- **Batch Normalization:** Normalizes activations of the previous layer, helping to speed up training and reduce overfitting.
- **MaxPooling1D:** Reduces the dimensionality of the features, consolidating information and reducing the number of parameters.
- **Dropout:** Applied again for regularization, after the pooling layer.
- **LSTM:** Similar to the LSTM layer in the CK+ network, but it receives pre-processed inputs from convolutional and pooling layers.
- **Flatten:** Flattens the LSTM output into a single dimension, preparing it for the dense layer.

The main network is an evolution of the CK+ network, designed to handle overfitting better and cope with a more complex and robust dataset.

### Dataset

First, we prepare the data from all the labeled videos in the [Dataset folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Dataset) and consolidate it into a single file, called `DATASET_SEQUENCES_x.CSV` ([example](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/DATASET_SEQUENCES_2.CSV)).

This dataset is the result of the marking process described in flow 5.5.2. It consists of 3,704 matrices, with varying row counts and 29 columns. Each matrix represents an emotion, where the rows represent frames and the columns represent facial measurements and some additional information.

Among the 3,704 occurrences, there are 1,488 samples of 'happy' and 2,216 samples of 'neutral'. The data balancing process aims to equalize the number of samples per class. After balancing, we have 2,976 matrices: 1,488 'happy' samples and 1,488 'neutral' samples.

In addition to class balancing, normalization of each sample's size is required to ensure equal row counts for all matrices. After this process, each matrix was padded to have 126 rows, which was the maximum sample length found in the dataset.

The dataset is then split into training, test, and validation sets, with 70% for training, 15% for testing, and 15% for validation. Below is the summary:

**Training Set:**
- 1,041 'happy' samples and 1,041 'neutral' samples
- X_Train: (2,082, 126, 22)
- Y_Train: (2,082)

**Test Set:**
- 224 'happy' samples and 223 'neutral' samples
- X_Test: (447, 126, 22)
- Y_Test: (447)

**Validation Set:**
- 223 'happy' samples and 224 'neutral' samples
- X_Val: (447, 126, 22)
- Y_Val: (447)

### Training

#### Input

For training, you can use the previously created `DATASET_SEQUENCES_x.CSV` [file](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/DATASET_SEQUENCES_17.CSV) or its [filtered version](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/filtered_sequences_17_m1_30_m3_25_m12_15_e2_20.CSV).

#### Output

The result of the training process is a model, which will be used to make inferences on new video data.

### Training Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/Accuracy_and_loss_graphs.png" alt="Accuracy_and_loss.png" width="900"/>
  <p>Figure 2: Accuracy and loss curves</p>
</div>

**Model Evaluation Metrics:**

**Accuracy:**  
- **Training Accuracy:** The training accuracy gradually increases, stabilizing around 75%.  
- **Validation Accuracy:** The validation accuracy follows the training trend but with greater volatility, stabilizing between 70-75%.

The graphs show that while the model learns from the training data, the validation metrics suggest room for optimization. The model demonstrates reasonable generalization capacity.

**Loss:**  
- Peaks in the validation loss suggest the model may be sensitive to nuances in the validation data. Despite these fluctuations, both training and validation losses converge towards a value around 0.5.

### Performance Evaluation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/ROC_curve.png" alt="ROC_curve.png" width="900"/>
  <p>Figure 3:ROC Curve</p>
</div>

**ROC Curve:**

An AUC of 0.85 indicates good discriminative capacity, meaning the model can distinguish between positive and negative classes effectively.

**Consistency Between Training and Testing:**  
- **Balance:** The consistent AUC across training and test sets suggests the model is not significantly overfitting, which is crucial for reliable generalization.

**Shape of the Curve:**  
The smooth and continuous shape of the curve suggests the model performs consistently across varying classification thresholds.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/neural_network_imgs/Confusion_matrix.png" alt="Confusion_matrix.png" width="900"/>
  <p>Figure 4:Confusion matrix</p>
</div>

**Confusion Matrix:**

The model shows balanced performance between classes in terms of recall but tends to have slightly more false positives for class 1. Precision and recall rates above 74% align with the observed AUC, indicating overall good classification performance, with room for improvement in reducing false positives and false negatives.