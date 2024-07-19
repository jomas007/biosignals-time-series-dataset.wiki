# How to use the application

## Run the application

The process to run the application is pretty simple, just need to go at each block and run the jupyter notebook located in it.

## Do it your self

If you want to use your own videos from locally or online sources follow the following steps

### Inserting the videos into the folders

- In case you want to insert Local videos, go to [this folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Video-Source/in_DD-Local/) and insert your videos there.

- In case you want to insert Online videos, go to [this file](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Video-Source/in_YT-List/NEW_VIDEO_LIST.LST) and insert the youtube link video there.

### Running the modules

#### Indexer, feature extractor, video adjuster, measure maker

- For these modules it's just needed to run the jupyter notebooks located in each folder.

#### Manual Labeler

- At this module you can choose witch video you want to use as the seed. If you want to insert others seeds is only necessary to insert than into [this folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Video-Source/in_REF-Gold/).
- With the videos you want as seeds in the folder, open the following notebooks and run all the code cells in it
    - [Manual labeler Local Indexer](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/501%20-%20M-Labeler%20Local%20Indexer.ipynb)
    - [Manual labeler Feature Extractor](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/502%20-%20M-Labeler%20Feature%20Ext%20L1.ipynb)
    - [Manual labeler Spatial Normalization](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/503%20-%20M-Labeber%20Spacial%20Normalization.ipynb)
    - [Manual labeler Measure Maker](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/504%20-%20M-Labeber%20Measure%20Maker.ipynb)
- After running the notebooks, open this last [notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/505%20-%20M-Labeler%20Labeler.ipynb), go to the third code cell and change the `VIDEO_ID` variable for the video ID you want to create the seed. (To check the `VIDEO_ID` of your video just access the [VD_INFO.csv](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/REF-Gold-Label/VD_R_0000000001/VD_INFO.CSV) file of your video).
- Go to this [file](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/05%20-%20Manual%20Labeler/505%20-%20M-Labeler%20Labeler.ipynb), at the **Label the selected frames** cell and change the init frame and end frame to fit your video specifications, select the class, and the measures you want to find.

### Automatic labeler

- For this module you need to go to [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/06%20-%20Automatic%20Labeler/06%20-%20Automatic%20Pattern%20Search.ipynb), at the fourth code cell and select witch label name you want to find on the videos.
- After that, will be created a [VD_LABELED_L0.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV) file in every video folder with the occurrences of the seed you searched for.
- To check if the seed is present in a video just go to [VD_LABELED_L0.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV) file of your video, at the last column on the right and scroll down, if the seed was located, it will appear like in the Figure 1 at the frames it was found.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/how_to_use_imgs/labeled_frame_example.png" alt="g1.png" width="300"/>
  <p>Figure 1 - Example of labeled frame.</p>
</div>
