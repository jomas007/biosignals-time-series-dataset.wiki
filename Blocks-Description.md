# Data generation flow

You can check the summary of the videos used at this project at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/00%20-%20Summarize%20Dataset%20Statistics.ipynb)

## Indexer

The Indexer Module performs the indexing of videos from two sources, YouTube and Local, while also extracting the [initial characteristics](#basic-information-will-be-saved-into-the-vd_infocsv-file) of the videos. This block is divided in two modules, YouTube Video Indexer and Local Indexer.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/Indexer_img.png" alt="g1.png" width="770"/>
  <p>Figure 1: Example of video indexing</p>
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
- process_status: Processing stage (I) (L)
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

The Feature Extractor Module extracts primary and [raw landmarks](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/g2.jpg) for each frame of videos indexed on YouTube and Local folders.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/Feature_extractor_img.png" alt="g1.png" width="770"/>
  <p>Figure 2: Example of feature extraction</p>
</div>

### Input

- File containing information of each video, [VD_INFO.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_INFO.CSV), and the video frames.

### Output

File containing frame-by-frame extraction, [VD_FEATURES_L1.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L1.CSV), with the 68 points describing the face based on [DLIB](https://dlib.net/).

### Feature extractor Visualization

If you want to check how the feature extractor process works, just go at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/02%20-%20Feature%20Visualizer.ipynb) and run all the cells.

## Video Adjuster Module

The Video Adjuster Module analyzes temporal discontinuities between frames, characterizes them, and performs interpolations to correct them. The limit of frames that will be interpolated is by default 5, but it can be changed on the [source code](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/03%20-%20Video%20Adjuster/301%20-%20Descontinuity%20Interpolator.ipynb). If the discontinuity if above the frame limit, then the series are considered different, and they will be separated.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/Video_adjuster_img.png" alt="g1.png" width="900"/>
  <p>Figure 3: Example of video frames interpolation</p>
</div>

### Input

- Raw landmarks extracted series [VD_FEATURES_L1.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L1.CSV)

### Output

- Landmarks extracted series with discontinuities interpolated [VD_FEATURES_L2.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L2.CSV)

### Video adjuster Visualization

If you want to check how the video adjuster process works, just go at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/03%20-%20Video%20adjuster%20visualizer.ipynb) and run all the cells.

## Measure Maker

The Measure Maker Module standardizes measurements based on [FACS](https://www.paulekman.com/facial-action-coding-system/) fundamentals and extracts [22 measures](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/table4.jpg) transformed into time series.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/Measure_maker_img.png" alt="g1.png" width="900"/>
  <p>Figure 4: Example of measures making</p>
</div>

### Inputs

Landmarks time series with interpolated discontinuities [VD_FEATURES_L2.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_FEATURES_L2.CSV)

### Outputs

Time series with [22 measures](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/table4.jpg) each, resulting in the following file [VD_MEASURE_L0.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_MEASURE_L0.CSV)

### Measure making Visualization

If you want to check how the measure making process works, just go at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/04%20-%20Measure%20visualizer.ipynb) and run all the cells.

## Labeling and Qualification Flow

### Manual Labeler (Flow B)

Performs [indexation](#indexer), [extraction](#feature-extractor), and [measurements](#measure-maker) on [reference videos](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Video-Source/in_REF-Gold/) (seed) containing intervals of previously cataloged expression events. There are two sources of origin for these videos, one is from known repositories in the community like ([color-k](https://scikit-learn.org/stable/auto_examples/cluster/plot_color_quantization.html), etc), the other is from visual and temporal observation with respective tagging of events in videos from the own database of this research.

#### Input

- Seeds, called [reference videos](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Video-Source/in_REF-Gold/), only with the expression (**smile**, for example).

#### Output

- Multivariate time series corresponding to the [video labeled](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV).

## Automatic Labeler

From the previously cataloged [reference patterns](./Dataset/REF-Gold-Label/VD_R_0000000001/) and transformed into time series (seeds), performs an automatic search for similar ones in the raw data mass created in [Flow A](#indexer) and performs labeling, creating the [labeled files](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV) of the proposed dataset in this research for future training.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/Automatic_labeler_img.png" alt="g4" width="700"/>
  <p>Figure 5: Labeling process, 1 representing the seeds, 2 representing the measurement time series and 3 representing the labeled series.</p>
</div>

### Inputs

- File with FACS measures extracted from [VD_MEASURE_L0.CSV](.https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_MEASURE_L0.CSV), represented by 2 in [Figure 5](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/souza10.jpg) above.
- Cataloged references at [flow B](#manual-labeler-flow-b) ([seed](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV)), represented by 1 in [Figure 5](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/souza10.jpg) above.

### Outputs

- Labeled series stored in [VD_LABELED_L0.CSV](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/Dataset/DD-Local/VD_D_0000000001/VD_LABELED_L0.CSV) and represented by 3 in [Figure 5](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/blocks_description_imgs/souza10.jpg) above.

### Automatic labeler Visualization

If you want to check how the automatic labeler process works, just go at [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/00%20-%20Visualizers/05%20-%20Automatic%20Visualizer.ipynb) and run all the cells.

## Neural network

From the labeled videos by the [automatic labeler](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/06%20-%20Automatic%20Labeler/01-Automatic-Pattern-Search.ipynb) we can train a neural network using tensorflow for predicting the emotion at any other video who will be used as the input for the inference.

### Input

#### Training

- All the labeled videos at [Dataset folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Dataset)

#### Inference

- Any other video you want to check if that emotions are in there. For this process you need to insert your video into the [Dataset folder](https://github.com/jomas007/biosignals-time-series-dataset/tree/main/Dataset), run all the process for it (Indexer, Feature extraction, Video adjuster, Measure making, automatic labeler) and them insert it's CSV file at the second cell of [this notebook](https://github.com/jomas007/biosignals-time-series-dataset/blob/main/07%20-%20Neural%20Network/01%20-%20Training%20Neural%20Network.ipynb).

## References

[Color k](https://scikit-learn.org/stable/auto_examples/cluster/plot_color_quantization.html)
