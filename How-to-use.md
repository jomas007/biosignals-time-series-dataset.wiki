# How to use the application

## Do it your self

If you want to use your own videos from locally or online sources follow the following steps

### Inserting the videos into the folders

- In case you want to insert Local videos, go to [this folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Video-Source/in_DD-Local/) and insert your videos there.

- In case you want to insert Online videos, go to [this file](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Video-Source/in_YT-List/NEW_VIDEO_LIST.LST) and insert the youtube link video there.

### Running the modules

#### Indexer, feature extractor, video adjuster, measure maker

- For these modules it's just needed to run all the cells in the jupyter notebooks located in each folder.

#### Manual Labeler

- At this module you can choose witch video you want to use as the seed. If you want to insert others seeds is only necessary to insert than into [this folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Video-Source/in_REF-Gold/).
- With the videos you want as seeds in the folder, open the following notebooks and run all the code cells in it
    - [Manual labeler Local Indexer](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/501%20-%20M-Labeler%20Local%20Indexer.ipynb)
    - [Manual labeler Feature Extractor](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/502%20-%20M-Labeler%20Feature%20Ext%20L1.ipynb)
    - [Manual labeler Spatial Normalization](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/503%20-%20M-Labeler%20Spatial%20Normalization.ipynb)
    - [Manual labeler Measure Maker](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/504%20-%20M-Labeler%20Measure%20Maker.ipynb)
- After running the notebooks, open this last [notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/505%20-%20M-Labeler%20Labeler.ipynb), go to the seventh code cell and change the `VIDEO_ID` variable for the video ID you want to create the seed. (To check the `VIDEO_ID` of your video just look at the table created by the previous code cell witch has all the reference videos with it's id's names and other information, [here](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/how_to_use_imgs/seed_videos_index.png) an example of this table).
- Go to this [file](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/505%20-%20M-Labeler%20Labeler.ipynb), at the **Label the selected frames** cell (fourteenth cell) and change the init frame and end frame to fit your video specifications, select the class, and the measures you want to mark the video as.

### Automatic labeler

- For this module you need to go to [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/06%20-%20Automatic%20Labeler/06%20-%20Automatic%20Pattern%20Search.ipynb), and run all the cells in it if you want to use all your seed videos to mark all your dataset videos. Make sure to select the `frame_distance_threshold` variable and the `euclidean_distance_threshold` variable as your preference. The first one is responsible for the delay in witch a series can be considered, y axis, decreasing this variable can impact in a lower number of matching founds. The second one is the distance of the euclidean matching algorithm that will be considered, decreasing this variable can impact in a bigger number of matching founds.
- After that, will be created a [VD_LABELED_L0.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV) file in every video folder with the occurrences of the seeds you searched for.
- To check if the seed is present in a video just go to [VD_LABELED_L0.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV) file of your video, at the last column on the right and scroll down, if the seed was located, it will appear like in the Figure 1 at the frames it was found.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/how_to_use_imgs/labeled_frame_example.png" alt="g1.png" width="300"/>
  <p>Figure 1 - Example of labeled frame.</p>
</div>

### Neural network module

- For the neural network process, it's necessary to first prepare the data, for this step is only necessary to run all code cells in [prepare data notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/800%20-%20Prepare%20Data.ipynb)
- After the data is ready, you need to filter the data you are using, for doing so, go for the [filter data notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/801%20-%20Data%20Filter.ipynb) at the eighth code cell and select what is the data sequences file you want to filter. After that, go to the tenth code cell and select the measure and the maximum association cost for that measure. 
- Now it's only needed to run the remaining code cells. Take a look at the eleventh code cell output so you can see what samples was maintained and witch ones were removed. You can also see the amount of sequences before at the ninth code cell and the amount after at the twelfth code cell. So run the last code cell to build the filtered data sequences.

Obs: As the result of this filtering process, a file named like `filtered_sequences_17_m1_30_m3_25_m12_15_e2_20.CSV` will be created in the result sequences folder. This filename description goes like:

`filtered_sequences_[17:data sequences file number]_[m1:first measure]_[30: maximum association cost for first measure]_[m3:second measure]_[25: maximum association cost for second measure]_[m12:third measure]_[15: maximum association cost for third measure]_[e2:fourth measure]_[20: maximum association cost for fourth measure].CSV`

#### Training your model

- For training your model go to the training notebook and just run all the cells in it. The result is going to be a model saved at the folder of the notebook.
