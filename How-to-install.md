# Installation guide

## Windows

### Using anaconda to create an environment on Windows and installing the packages

Install Anaconda

- [Download link](https://repo.anaconda.com/archive/Anaconda3-2024.02-1-Windows-x86_64.exe)

Open an Anaconda Terminal

- Press the `windows key` at your keyboard and type 'anaconda terminal' and them press `enter`.

Update Conda packages

    conda update --all

Create a conda environment (Here an environment called "**my-env**" will be used to install the packages)

    conda create --name my-env python=3.12 pip cmake ipython jupyter

Activate the environment

    conda activate my-env

Install conda packages

    conda install -c conda-forge dlib opencv numpy pandas matplotlib imutils stumpy plotly

Install pip packages

    pip install youtube_dl==2021.12.17 pafy==0.5.5 moviepy==1.0.3 notebook dash tensorflow sckit-learn

Download the landmark model

    curl -O http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2
    bzip2 -d shape_predictor_68_face_landmarks.dat.bz2

Copying the landmark model into the folders where it will be needed

    copy shape_predictor_68_face_landmarks.dat "02 - Feature Extraction\"
    copy shape_predictor_68_face_landmarks.dat "05 - Manual Labeler\"

Removing the landmark from the source folder

    del shape_predictor_68_face_landmarks.dat

## Using Tensorflow for GPU on Windows

If you want to use tensorflow on your GPU for training and making inferences at the neural net, just follow the installation guide here bellow.

[Tensorflow installation guide](https://www.tensorflow.org/install/pip#windows-native)

## Running errors on windows

If there are errors while extracting features from YouTube, you'll need to update the youtube_dl and pafy packages. Just follow the instructions below:

- Editing this file: \anaconda3\envs\<my_env>\Lib\site-packages\youtube_dl\extractor\youtube.py in line 1794 as follows:

    Replace:

        1794: 'uploader_id': self._search_regex(r'/(?:channel|user)/([^/?&#]+)', owner_profile_url, 'uploader id') if owner_profile_url else None

    With:

        1794: 'uploader_id': self._search_regex(r'/(?:channel|user)/([^/?&#]+)', owner_profile_url, 'uploader id', fatal=False) if owner_profile_url else None

- Editing this file: \anaconda3\envs\<my_env>\Lib\site-packages\pafy\backend_youtube_dl.py in lines 53 and 54 as follows:

    Replace:

        53: self._likes = self._ydl_info['like_count']
        54: self._dislikes = self._ydl_info['dislike_count']

    With:

        53: self._likes = self._ydl_info.get('like_count', 0)
        54: self._dislikes = self._ydl_info.get('dislike_count', 0)

## Linux

### Using anaconda to create an environment on Linux and installing the packages

Install Anaconda

    wget https://repo.anaconda.com/archive/Anaconda3-2024.02-1-Linux-x86_64.sh
    bash Anaconda3-2024.02-1-Linux-x86_64.sh -u
    rm Anaconda3-2024.02-1-Linux-x86_64.sh

Update Conda packages

    conda update --all

Create a conda environment (Here an environment called "**my-env**" will be used to install the packages)

    conda create --name my-env python=3.12 pip cmake ipython jupyter

#### After restarting your terminal window, run the last following commands

Activate the environment

    conda activate my-env

Install conda packages

    conda install -c conda-forge dlib opencv numpy pandas matplotlib imutils stumpy plotly

Install pip packages

    pip install youtube_dl==2021.12.17 pafy==0.5.5 moviepy==1.0.3 notebook dash tensorflow sckit-learn

Download the landmark model

    wget http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2
    bzip2 -d shape_predictor_68_face_landmarks.dat.bz2

Copying the landmark model into the folders where it will be needed

    cp shape_predictor_68_face_landmarks.dat 02\ -\ Feature\ Extraction/
    cp shape_predictor_68_face_landmarks.dat 05\ -\ Manual\ Labeler/

Removing the landmark from the source folder

    rm shape_predictor_68_face_landmarks.dat

## Using Tensorflow for GPU on Linux

If you want to use tensorflow on your GPU for training and making inferences at the neural net, just follow the installation guide here bellow.

[Tensorflow installation guide](https://www.tensorflow.org/install/pip)

## Running errors on linux

If there are errors while extracting features from YouTube, you'll need to update the youtube_dl and pafy packages. Just follow the instructions below:

- Editing this file: \anaconda3\envs\<my_env>\Lib\site-packages\youtube_dl\extractor\youtube.py in line 1794 as follows:

    Replace:

        1794: 'uploader_id': self._search_regex(r'/(?:channel|user)/([^/?&#]+)', owner_profile_url, 'uploader id') if owner_profile_url else None

    With:

        1794: 'uploader_id': self._search_regex(r'/(?:channel|user)/([^/?&#]+)', owner_profile_url, 'uploader id', fatal=False) if owner_profile_url else None

- Editing this file: \anaconda3\envs\<my_env>\Lib\site-packages\pafy\backend_youtube_dl.py in lines 53 and 54 as follows:

    Replace:

        53: self._likes = self._ydl_info['like_count']
        54: self._dislikes = self._ydl_info['dislike_count']

    With:

        53: self._likes = self._ydl_info.get('like_count', 0)
        54: self._dislikes = self._ydl_info.get('dislike_count', 0)
