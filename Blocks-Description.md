# Data generation flow

You can check the summary of the videos used at this project at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/00%20-%20Summarize%20Dataset%20Statistics.ipynb)

## Summary

- [Indexer module](#indexer)

- [Video adjuster moule](#video-adjuster-module)

  - [Discontinuities interpolation](#discontinuities-interpolation)
  - [Spacial Normalization](#spacial-normalization)

- [Measure maker](#measure-maker)
- [Manual labeler](#manual-labeler-flow-b)
- [Automatic Labeler](#automatic-labeler)

## Blocks resume

At the bellow image it's possible to check the macro view of the whole data generating process. At the left you have the dataset folder, witch is responsible to store all the results files from the process, and at the right you have the source codes witch are responsible to process each part of the data generation. Let's go step by step for a better understanding:

1. The **M1.1** and **M1.2** modules receives the **S0** (source video from local file and a list of links from youtube videos located at the video source folder at in_DD-Local and in_REF-Gold respectively) and saves the [basic information](#basic-information-will-be-saved-into-the-vd_infocsv-file) at the **F0** (VD_INFO.CSV) file. [More detailed explanation here](#indexer).

2. After that, the **M2** module receives both the **S0** (same one from the previous step) and the **F0**, witch is the file with the videos information. This module is responsible for extracting the landmarks from each frame of the video, resulting at the **F1** (VD_FEATURES_L1.CSV) file. [More detailed explanation here](#feature-extractor).

3. Now it's time for the [video adjusting](#video-adjuster-module), here we have the **M3.1** module witch receives the **F1** file and interpolate it's discontinuities, resulting at the **F2** (VD_FEATURES_L2.CSV) file. [More detailed explanation here](#discontinuities-interpolation).

4. Continuing with the [video adjusting](#video-adjuster-module) step, now we proceed for the **M3.2** module, it will receive the **F2** file (video with it's discontinuities interpolated) and apply the spacial normalization at the video, normalizing the **Z axis** and **roll rotation**, resulting at the **F3** (VD_FEATURES_L3.CSV) file. [More detailed explanation here](#spacial-normalization).

5. With the video adjusting step concluded, it's time for the measure making step, **M4**. This module receives the **F3** file and performs the measures in it, resulting at the **F4** (VD_MEASURES_L0.CSV) file. [More detailed explanation here](#measure-maker).

6. Finally it's time for the automatic labeling process, **M6**. This module will receive both the **F4** and **MF4** (check who is the **MF4** file [here](#manual-labeler-flow-b) at the manual labeling process) files and perform the search for the **MF4** file at all the **F4** files of all the videos, resulting on a **F6** (VD_LABELED_L0.CSV) file for each video. [More detailed explanation here](#automatic-labeler).

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/blocks_resume.png" alt="blocks_resume.png" width="900"/>
  <p>Figure 1: Blocks resume at a macro view</p>
</div>

## Indexer

The Indexer Module performs the indexing of videos from two sources, YouTube and Local, while also extracting the [initial characteristics](#basic-information-will-be-saved-into-the-vd_infocsv-file) of the videos. This block is divided in two modules, YouTube Video Indexer and Local Indexer.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/Indexer_img.png" alt="indexer.png" width="770"/>
  <p>Figure 2: Example of video indexing</p>
</div>

### Online Video Indexer Module

This module allows users to add links to the [NEW_VIDEO_LIST.LST](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Video-Source/in_YT-List/NEW_VIDEO_LIST.LST) file, which will then be indexed.

#### Input

- A file containing a [list of links](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Video-Source/in_YT-List/NEW_VIDEO_LIST.LST) to YouTube videos

#### Output

- In each video folder, a file named [VD_INFO.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_INFO.CSV) is added, which aggregates [basic information](#basic-information-will-be-saved-into-the-vd_infocsv-file) throughout the video qualification process.

### Local Video Indexer Module

Users can place videos with unique names in the [video source folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Video-Source/in-DD-Local/), and the module will automatically index all the videos.

#### Input

- A [video source folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Video-Source/in-DD-Local/) containing videos in .mp4 format downloaded locally.

#### Output

- In each video folder, a file named [VD_INFO.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_INFO.CSV) is added, which aggregates [basic information](#basic-information-will-be-saved-into-the-vd_infocsv-file) throughout the video qualification process.

##### Basic Information will be saved into the [VD_INFO.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_INFO.CSV) file

- video_id: Video ID
- origin_vid: Video origin, either local (D) or youtube (y)
- process_status: Processing stage (I for indexed) (L for labeled)
- link_video: Video link or name (if locally downloaded)
- height_vid: Video height in pixels
- width_vid: Video width in pixels
- duration_vid: Video duration in seconds
- fps_vid: Video FPS
- total_frames: Total number of frames in the video
- time_step_fr: Frame update frequency

### Indexer Visualization

If you want to check how the indexer works, just go at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/01%20-%20Indexer%20visualizer.ipynb) and run all the cells.

## Feature Extractor

The Feature Extractor Module extracts primary and raw landmarks for each frame of videos indexed on YouTube and Local folders.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/feature_extractor_img.png" alt="feat_extractor.png" width="770"/>
  <p>Figure 3: Example of feature extraction</p>
</div>

### Input

- File containing information of each video, [VD_INFO.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_INFO.CSV), and the video frames.

### Output

File containing frame-by-frame extraction, [VD_FEATURES_L1.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L1.CSV), with the 68 points describing the face based on [DLIB](https://dlib.net/).

### Feature extractor Visualization

If you want to check how the feature extractor process works, just go at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/02%20-%20Feature%20Visualizer.ipynb) and run all the cells.

## Video Adjuster Module

The Video Adjuster Module analyzes temporal discontinuities between frames, characterizes them, and performs interpolations to correct them. The limit of frames that will be interpolated is by default 5, but it can be changed on the [source code](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/03%20-%20Video%20Adjuster/301%20-%20Discontinuity%20Interpolation.ipynb). If the discontinuity if above the frame limit, then the series are considered different, and they will be separated.

After pursuing the interpolations, this module also performs the spacial normalization at the **Z axis** and **roll rotation**.

### Discontinuities interpolation

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/discontinuity_interpolation.png" alt="discontinuity_interpolation.png" width="900"/>
  <p>Figure 4: Example of video frames interpolation</p>
</div>

### Input

- Raw landmarks extracted series [VD_FEATURES_L1.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L1.CSV)

### Output

- Landmarks extracted series with discontinuities interpolated [VD_FEATURES_L2.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L2.CSV)

### Spacial normalization

Bellow is a image of how the spacial normalization process works, on the left you have the original landmarks and on the right is possible to see the rotated ones.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/spacial_normalization.png" alt="Spacial_normalization.png" width="900"/>
  <p>Figure 5: Example of video frames spacial normalization</p>
</div>

For the **Z axis** normalization, it was used a default size for a chosen measure. The measure is the distance between the point **1** and point **17** at the figure 3 bellow, the default distance chosen was **100** (this distance is calculated with the euclidean distance using the **x** and **y** coordinates of those points). As the face go backwards the new distance between the 1 and 17 points will decrease, and a scale factor will be increased so it's possible to maintain the distance fo **100**, this scale factor multiplies every other points on the face so it can normalize the whole face using only the default distance between the **1** and **17** points of the face.

Now for the **roll rotation** (illustrated on figure 4) normalization it's necessary to calculate the rotation angle of the head, for this task was used the distance of the center of the eyes, when the eyes are horizontally aligned they form a angle equals to 0, but when you start to rotate the head at the roll rotation, the line connecting the center of the eyes start to form a certain angle with the line between the center of the eyes when the head was at starting position, check this angle on figure 6. This angle will be used to multiply all the landmarks points of the face so it can go for it's default position. This calculus can be seen bellow.

// LATEX

    rotated_x = x * cos_theta - y * sin_theta
    rotated_y = x * sin_theta + y * cos_theta

// CRIAR FIGURA COM O ANGULO DE ROTACAO

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/face_landmarks.png" alt="face_landmarks.png" width="450"/>
  <p>Figure 6: Image of the face landmarks points</p>
</div>

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/roll_rotation_illustration.png" alt="roll_rotation.png" width="300"/>
  <p>Figure 7: Roll rotation illustration</p>
</div>

### Input

- Interpolated landmarks [VD_FEATURES_L2.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L2.CSV)

### Output

- Landmarks normalized at Z and roll axis [VD_FEATURES_L3.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L3.CSV)

### Video adjuster visualization

If you want to check how the video adjuster process works, just go at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/03%20-%20Video%20adjuster%20visualizer.ipynb) and run all the cells.

## Measure Maker

The Measure Maker Module standardizes measurements based on [FACS](https://www.paulekman.com/facial-action-coding-system/) fundamentals and extracts [22 measures](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/table4.jpg) transformed into time series.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/measure_maker_img.png" alt="measure_maker.png" width="900"/>
  <p>Figure 8: Example of measures making</p>
</div>

### Inputs

Landmarks time series with discontinuities interpolated and spacial normalized frames [VD_FEATURES_L3.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L3.CSV)

### Outputs

Time series with [22 measures](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/table4.jpg) each, resulting in [VD_MEASURE_L0.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_MEASURE_L0.CSV)

### Measure maker visualization

If you want to check how the measure making process works, just go at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/04%20-%20Measure%20visualizer.ipynb) and run all the cells.

## Labeling and Qualification Flow

### Manual Labeler (Flow B)

For the manual labeler we have a little bit different process, it will be responsible for the manual labeling step for each video seed we will have, these video seed will be useful for searching them into the original videos. With the seed videos been labeled, for example, with the happy emotion, the [automatic pattern search](#automatic-labeler) will search for this video pattern at every video in the dataset, when finding this pattern the automatic pattern search will label that frames with the emotion the seed video was initially labeled. This module counts with some steps:

1. It first performs [indexation](#indexer) at the **M5.1** module, this process receives the source video **S0** and get the [basic information](#basic-information-will-be-saved-into-the-vd_infocsv-file) of every video inside the REF-Gold-Label file, resulting at a **MF0** (VD_INFO.CSV) file for each seed video.

2. Now the **M5.2** module receives the **S0** and **MF0** file and performs the [extraction](#feature-extractor) of the features from it, resulting at the **MF1** file with the features extracted.

3. The **M5.3** module performs the [spacial normalization](#spacial-normalization) of the previously extracted features, it will normalize both the **Z axis** and the **roll rotation** resulting at the **MF2** (VD_FEATURES_L2.CSV) file.

4. For the **M5.4** module we have the [measure making](#measure-maker) process, witch will receive the **MF2** file and give as result the **MF3** file with the measures done.

5. Finally we have the **M5.5** module, this is the most important one and is where the labeling itself happens. This module will receive the **MF3** file with the measures done and will result at the **MF4** file with will be a file labeled with a emotion, happy, sad or surprise, for example.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/manual_blocks_resume.png" alt="manual_blocks_resume.png" width="900"/>
  <p>Figure 9: Manual labeling blocks resume</p>
</div>

Bellow is a brief example of how the **M5.5** step works, the number **1** represents the frames of the video that will be labeled, the number **2** is the time series correspondent to that frames (**MF3** on figure 7) and number **3** is that time series marked with a certain emotion (**MF4** at the figure 7), this case is **anger**. This is a manual process where you choose the initial and final frame to be labeled and the emotion you want to label that interval. This labeled interval will be further used to search this time series pattern at all the videos time series at the dataset folder, when the automatic pattern search finds a similar pattern, it will label that interval of frames with the emotion manually labeled at the seed file.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/manual_labeler_img.png" alt="manual_labeler_img.png" width="900"/>
  <p>Figure 10: Manual labeling M5.5 step example</p>
</div>

#### Input

- Seeds **S0**, called [reference videos](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Video-Source/in_REF-Gold/), only with the expression (**smile**, for example).

#### Output

- **MF4** file, a multivariate time series corresponding to the [video labeled](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV).

## Automatic Labeler

From the previously cataloged [reference patterns](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/REF-Gold-Label/VD_R_0000000020/VD_LABELED_L0.CSV) and transformed into time series (seeds), performs an automatic search for similar ones in the raw data mass created in [Flow A](#indexer) and performs labeling, creating the [labeled files](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV) of the proposed dataset in this research for future training. *This matching process is done using the euclidean distance and the stumpy matching algorithm.*

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/automatic_labeler_img.png" alt="automatic_labeler.png" width="700"/>
  <p>Figure 11: Labeling process, 1 representing the seeds, 2 representing the measurement time series and 3 representing the labeled series.</p>
</div>

### Inputs

- File with FACS measures extracted from [VD_MEASURE_L0.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_MEASURE_L0.CSV), represented by 2 in Figure 6 above.
- Cataloged references at [flow B](#manual-labeler-flow-b) ([seed](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV)), represented by 1 in Figure 6 above.

### Outputs

- Labeled series stored in [VD_LABELED_L0.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV) and represented by 3 in Figure 6 above.

### Automatic labeler Visualization

If you want to check how the automatic labeler process works, just go at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/05%20-%20Automatic%20Visualizer.ipynb) and run all the cells.

If you want to see the euclidian algorithm results for each sequences, go for [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/502%20-%20Euclidian%20Plotter.ipynb).

## Neural network

From the labeled videos by the [automatic labeler](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/06%20-%20Automatic%20Labeler/06%20-%20Automatic%20Pattern%20Search.ipynb) we can train a neural network using tensorflow for predicting the emotion at any other video who will be used as the input for the inference.

First we need to Prepare the data from all the labeled videos at [Dataset folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Dataset) at get it together in a single file, witch we called `DATASET_SEQUENCES_x.CSV` ([here](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/DATASET_SEQUENCES_2.CSV) is an example of this file).

Second we pass the `DATASET_SEQUENCES_x.CSV` through a filter witch will delete the sequences that has a lower similarity between the seed and the marked ones. This marking process can be seen at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/502%20-%20Euclidian%20Plotter.ipynb). The [filter](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/801%20-%20Data%20Filter.ipynb) uses the DTW (dynamic time warping) algorithm to get the association cost for the both series, if this cost is bigger then the maximum, this sequence will be removed from the dataset. The maximum cost can be determined inside the notebook after the name af the column. As the result of this filtering process, a file named like `filtered_sequences_17_m1_30_m3_25_m12_15_e2_20.CSV` will be created. This filename description goes like:

`filtered_sequences_[17:data sequences file number]_[m1:first measure]_[30: maximum association cost for first measure]_[m3:second measure]_[25: maximum association cost for second measure]_[m12:third measure]_[15: maximum association cost for third measure]_[e2:fourth measure]_[20: maximum association cost for fourth measure].CSV`

### Training

#### Input

- As the training dataset, can be used the previously made `DATASET_SEQUENCES_x.CSV` entire [file](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/DATASET_SEQUENCES_17.CSV) or its [filtered version](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/08%20-%20Neural%20Network/result_sequences/filtered_sequences_17_m1_30_m3_25_m12_15_e2_20.CSV).

#### Output

- The result of the training process is a model, witch will be used to make the inferences in other videos data.

## References

[Color k](https://scikit-learn.org/stable/auto_examples/cluster/plot_color_quantization.html)
