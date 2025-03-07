## Introduction 

In a fundamental way, the science of movements is based on the broad field of mechanics, which can be classified into two major areas of study: dynamics and kinematics. Dynamics studies models that explain the causes behind movements. Kinematics, on the other hand, focuses on the motion of bodies, involving fundamental properties such as position, reference frame, displacement, trajectory, velocity, time, duration, and acceleration. For the purposes of this study, only kinematics will be considered, without addressing the causes that generate movements [1].

### Concepts

To record and analyze a movement, the following kinematic concepts are required [1] [2]:

1. Observation arrangement in space and the respective observation duration. According to the temporal definition, only relative motion can be measured – absolute motion has an indeterminate meaning in Physics;

2. Body (object under observation). In kinematics, it is possible to analyze objects by considering their basic dimensions (height, width, and length), which define what is known as an extended body. If its dimensions are disregarded, the object is referred to as a particle.

3. Observer (or reference frame). A fixed point from which the variations of the body are analyzed in relation to it;

4. Reference. The base point in space or on the body where a respective variation can be determined. Fundamentally, a body is considered to be in motion when there is a variation relative to the observer and/or reference; conversely, when no variation occurs, the body is defined as being at rest;

5. Trajectory. A kind of trace or path that a given body follows in relation to its observer/reference during a specific observation window. The trajectory is a sequence of points of a moving object recorded at different observation instants over time.

6. Displacement. The variation between the initial and final positions, representing the change in the position of a moving body relative to its trajectory. Displacement is a vector quantity; therefore, it has magnitude, direction, and sense [2];

7. Distance traveled. The total space covered along the trajectory, meaning the sum of the magnitudes of each displacement along the path. The distance traveled by an object corresponds to the length of the path it follows from its initial position to its final position. It is a scalar quantity, always represented by a positive number [1].

In general, when analyzing a movement, the interactions occurring over a given period between the body, reference, and observer along space are evaluated. Based on these interactions, it is possible to describe the trajectory and calculate displacement, corresponding distance, velocity, and acceleration, among other parameters.  

The decomposition of the trajectory from the observer’s perspective is one of the key aspects studied and applied in various engineering solutions that utilize natural and/or artificial vision. However, the trajectory is considered relative and depends on the spatial relationship of the observer. In other words, different observers may perceive the same movement differently, as illustrated in Figure 1.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/motion_science_imgs/Imagem1png.png" alt="img1" width="400"/>
  <p>Figure 1 - Different Perspectives on the Same Trajectory.</p>
</div>

In Figure 1, the movement of a train is presented from three different observation perspectives: I), II), and III). To facilitate the representation of the train's motion, a "sphere" was placed at the front of the locomotive as a point of interest, disregarding its dimensional properties. Additionally, two-dimensional graphs (displayed on the right side of the figure) were generated to illustrate the respective trajectories. From these representations, it is possible to observe that the trajectories may vary in direction and even shape during the movement from point A to point B.

Furthermore, for illustrative purposes, I’) presents a graph that considers the dimensional properties of the sphere. This demonstrates that as the train approaches the observation point, the apparent dimensions of the sphere increase. In digital motion recording systems, similar situations occur regarding different perspectives, where the observer is a video camera capturing the scene in a two-dimensional format, a topic that will be further discussed in the following sections.

## Digital Image and Video Acquisition

In a general overview, digital images can be obtained from various sources, phenomena, and principles such as ultrasound, electromagnetic waves, radioactive emissions, visible spectrum light, infrared, among others. In its most well-known form, digital cameras, currently present not only as standalone electronic devices but also integrated into mobile phones, tablets, laptops, and other equipment, are based on the use of visible light (with a wavelength ranging from 380 nm to 750 nm) for image formation. In these devices, objects and scenes are represented in acquisition systems through the effects of reflection or absorption of energy from one or more light sources on these objects and the respective scene [3].

Traditional digital cameras that use visible light rely on color channels to digitally represent information. The most commonly used channels are based on the principles of the additive color system, which consists of red, blue, and green (or RGB, from the English red, green, and blue). During image formation, when visible spectrum light from a source such as the sun passes through objects or a scene and enters through the lenses that determine the image’s field of view, a set of nested prisms separates the brightness components for each of the three RGB channels. From there, sensors arranged in matrices capture the energy, discretizing, quantizing, and converting it into a binary digital signal, usually composed of 8-bit (1-byte) sequences per channel, allowing the representation of 16,777,216 possible color variations through the combination of the three RGB channels.

In these systems, each sensor unit is called a pixel, and its quantity directly affects the representation or resolution of the acquired scene. In other words, the larger and denser a camera’s pixel matrix, the higher the definition of the resulting digital image. In Figure 2 (adapted by the author from [3] [4] [5]), a breakdown of the digital camera acquisition process is illustrated up to its corresponding two-dimensional (2D) pixel matrix. This figure also demonstrates the effect of increasing the number of pixels in a camera, where for each additional pixel, the digital representation of a circle becomes more accurate, sharp, and well-defined.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/motion_science_imgs/Imagem2.png" alt="img2" width="400"/>
  <p>Figure 2 - Digital Image Acquisition.</p>
</div>

A video, in its most basic form, is considered a time-sequenced series of images, where each acquired image (or frame), with its respective pixel resolution, represents a moment in the scene, and the set of these frames represents the evolution of this scene over time, or motion. Regarding acquisition systems, video is considered the digital element that allows the recording of movement, as it takes into account the fundamental properties of observation (camera) and the temporal recording of displacements. Thus, from a video, it is possible to define the bodies of study, estimate reference points, analyze trajectory, displacement, and other characteristics.

The metric used in videos is based on frames per second (or FPS, frames per second). Currently, it is common to find videos using 24 to 30 FPS in standard recordings, 60 to 120 FPS in intermediate videos, and advanced frame rates exceeding 960 FPS. Consequently, in the digital study of movements, the higher the FPS, the greater the number of intermediate observation points over time, resulting in a more accurate representation of the trajectory. Digital image and video files contain, in addition to pixel data, other characteristics and attributes necessary for their representation, such as format and source, among other information. In the case of videos, additional layers can also be found, including synchronized audio and subtitles.

### Field of View

For a camera to capture elements of interest in a scene, it is necessary to consider which items are within the camera’s field of view, which can vary intrinsically depending on how the lenses are adjusted to project the image onto the pixel sensor matrix or how the camera and objects are arranged in the scene.

As illustrated in Item A of Figure 3 (assembled by the author based on [6]), the partial representation created by the camera’s field of view excludes certain elements and objects present in the scene. In the process of representation through an observed image, it is also essential to note that even if an object is within the field of view, it may not necessarily be fully represented. This is the case with the equipment illustrated in Item B of Figure 3: within the field of view, it is displayed in a frontal position (Item C); however, the lateral elements of the device (Item D) cannot be visualized unless the camera changes position or the equipment undergoes rotation.

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/motion_science_imgs/Imagem3.png" alt="img3" width="400"/>
  <p>Figure 3 - Illustration of the limited representation of a scene by a camera.</p>
</div>

Representation limitations directly influence how objects are identified and recognized, as in many situations they may be partially sampled, viewed from different angles and faces, obstructed by other objects, affected by shadows, or exposed to excessive lighting, among other factors.

In addition to these cases, movement within a scene increases the complexity of recognizing situations and elements, as it introduces various conditions with different variables. One of these factors is the interaction of movement effects between the camera and an object, given that the object can move through space and along its own axes, while the camera itself can also move. This movement may introduce new elements by altering the field of view, revealing previously unconsidered perspectives, faces, or additional details of the initial object.

## Image Processing and Computer Vision

Computer Vision and Image Processing are interconnected, as both aim to represent the real three-dimensional world through two-dimensional images. Depending on the bibliographic reference used and the time of its publication, the terms may seem interchangeable; however, there is currently a clear distinction between them. In general, image processing is considered one of the stages of computer vision, being responsible for extracting image primitives such as edges, corners, filters, and basic elements, among others. Computer vision, in turn, is responsible for grouping and assigning meaning to these primitive forms, generating, for example, semantic relationships, classification, recognition, or identification [7].

Computer vision can be applied to various functions, such as object identification, feature extraction, element classification, biometric data collection, and a wide range of other applications across multiple industries, including robotics, medicine, autonomous transportation, the legal sector, and aerospace, among others. As illustrated in Figure 4, basic examples of image segmentation are presented, ranging from traditional image processing methods for line detection (circles in the eye and road markings) to more advanced computer vision applications (segmented vision in an autonomous vehicle and facial identification for person recognition).

<div align="center">
  <img src="https://github.com/jomas007/biosignals-time-series-dataset/blob/main/images/motion_science_imgs/Imagem4.png" alt="img4" width="400"/>
  <p>Figure 4 - Examples of Image Processing and Computer Vision.</p>
</div>

In general, object identification and recognition are among the main applications of computer vision. One well-known technique that utilizes image processing is template matching, where multiple patterns are stored in a system database and compared with input values. If a satisfactory coefficient is found, the corresponding element is returned. However, this method is highly susceptible to noise, perspective changes, distortions, lighting variations, and other factors that can affect recognition accuracy, as well as requiring system specialization for complex items with a large number of classes [7] [8] [9].

In recent years, computer vision has been enhanced by the use of neural networks and artificial intelligence techniques, which allow for task automation and system specialization through training based on a large dataset of images and information [8].

## Bibliography

[1] P. A. TIPLER e G. MOSCA, “Física: para cientistas e engenheiros,” 6. ed. [S. l.]: Gen LTC, 2008. 

[2] M. H. NUSSENSZVEIG, “Física Básica: Mecânica,” 4. ed. [S. l.]: Edgar Blucher, 2002. 

[3] R. C. Gonzalez e R. C. Woods, “Processamento digital de imagens 3. ed.,” Pearson Prentice Hall, São Paulo, 2010. 

[4] P. Mechanics, “How to Buy (and What's Inside) a Digital SLR Camera,” <https://br.pinterest.com/pin/7388786858545155/>, Acessado em Janeiro/2022. 

[5] Infaimon, “CÁMARAS COLOR 3CCD,” <https://www.infaimon.com/enciclopedia-de-la-vision/camaras-color-3ccd/>, Acessado em Janeiro/2022. 

[6] SketchFab, “Recovery Room 3D,” <https://sketchfab.com/3d-models/recovery-room-eaca09ed02ba401f8728113e17a2ce3b>, 2016, acessado em agosto/2021.. 

[7] S. Khan e H. Rahmani, “A Guide to Convolutional Neural Networks for Computer Vision,” Morgan & Claypool, 2018. 

[8] R. Szeliski, “Computer Vision: Algorithms and Applications,” Springer, 2011. 

[9] I. Goodfellow, “Deep Learning,” The Mit Press, 2016. 




