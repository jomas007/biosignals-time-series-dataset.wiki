# Neural network description

Summary

- Dados
    - Balanceamento
    - Normalizacao
- Preprocessamento dos dados e extracao das informacoes
- Arquitetura de rede
- Tunning
- Treinamento
- Avaliacao do treinamento
- Avaliacao da performance do modelo com novos dados



















First we need to Prepare the data from all the labeled videos at [Dataset folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Dataset) at get it together in a single file, witch we called `DATASET_SEQUENCES_x.CSV` ([here](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/DATASET_SEQUENCES_2.CSV) is an example of this file).

Second we pass the `DATASET_SEQUENCES_x.CSV` through a filter witch will delete the sequences that has a lower similarity between the seed and the marked ones. This marking process can be seen at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/502%20-%20Euclidian%20Plotter.ipynb). The [filter](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/801%20-%20Data%20Filter.ipynb) uses the DTW (dynamic time warping) algorithm to get the association cost for the both series, if this cost is bigger then the maximum, this sequence will be removed from the dataset. The maximum cost can be determined inside the notebook after the name af the column. As the result of this filtering process, a file named like `filtered_sequences_17_m1_30_m3_25_m12_15_e2_20.CSV` will be created. This filename description goes like:

`filtered_sequences_[17:data sequences file number]_[m1:first measure]_[30: maximum association cost for first measure]_[m3:second measure]_[25: maximum association cost for second measure]_[m12:third measure]_[15: maximum association cost for third measure]_[e2:fourth measure]_[20: maximum association cost for fourth measure].CSV`

### Training

#### Input

- As the training dataset, can be used the previously made `DATASET_SEQUENCES_x.CSV` entire [file](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/DATASET_SEQUENCES_17.CSV) or its [filtered version](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/filtered_sequences_17_m1_30_m3_25_m12_15_e2_20.CSV).

#### Output

- The result of the training process is a model, witch will be used to make the inferences in other videos data.
