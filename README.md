# SportsVideo

This repository presents a benchmark open to the Research community which consists of a series of six multimedia tasks on table tennis. The first four tasks are related to image and video analysis, the fifth to sound analysis and the last one to textual information extraction. Those tasks have been identified and designed to be as independent. If combined, they can provide a more complete analysis of sports videos for both performance and tactical analysis. 

To cite this work, please use the following BibTeX entry:

```
@inproceedings{erades:hal-04490839,
  TITLE = {{SportsVideo: A Multimedia Dataset for Sports Event and Position Detection in Table Tennis and Swimming}},
  AUTHOR = {Erades, Aymeric and Martin, Pierre-Etienne and Vuillemot, Romain and Mansencal, Boris and P{\'e}teri, Renaud and Morlier, Julien and Duffner, Stefan and Benois-Pineau, Jenny},
  URL = {https://hal.science/hal-04490839},
  BOOKTITLE = {{CEUR Workshop Proceedings}},
  ADDRESS = {Amsterdam, Netherlands},
  YEAR = {2024},
  MONTH = Feb,
  PDF = {https://hal.science/hal-04490839v1/file/_MediaEval23__Overview_paper.pdf},
  HAL_ID = {hal-04490839},
  HAL_VERSION = {v1},
}
```

or the following:

```
Aymeric Erades, Pierre-Etienne Martin, Romain Vuillemot, Boris Mansencal, Renaud Péteri, Julien Morlier, Stefan Duffner, Jenny Benois-Pineau. **SportsVideo: A Multimedia Dataset for Sports Event and Position Detection in Table Tennis and Swimming.** In MediaEval 2023 Workshop collocated with MMM 2024, Feb 2024, Amsterdam, Netherlands
```



## Tasks Overview

**Task 1 - Position** Detection The main information in sports is related to the positions of players in videos featuring different numbers of sides around a table tennis table (seen from various angles). For this task we provide a dataset to detect bounding boxes of 2 or 4 (depending on whether single or double) of identified players. For this task we provide a total of 50 videos.

<img src="images/tracking.png" alt="" width="500">

**Task 2 - Event Detection** Key information in sports videos is related to events, in particular strokes, which are related to a particular time and typology. For this task we provide a dataset to identify the timestamp of the strokes (ie a ball hit with the racket) using close-up video, the classification is achieved with the next task. For this task we provide a total of 1155 videos of strokes.

<img src="images/hit.png" alt="" width="500">

**Task 3 - Event Classification** The goal of this task is to classify the type of stroke performed by a player in table tennis. For this task we provide a dataset of shortened table tennis stroke videos, each containing either a single stroke or no stroke at all. There are 3 different categories of strokes, services, forehand and backhand. There are 20 potential stroke categories and an extra category for non-strokes. For this task we provide a total of 1155 videos.

<img src="images/classification.png" alt="" width="500">

**Task 4 - Table Perspective Projection** Sports videos in general, and in particular the ones provided for the SportsVideo task, are usually recorded from the side. This task needs to find the homography transformation for each frame in the dataset. It consists of the projection that maps points of the table tennis space, to corresponding points in the video space. For this task we provide a total of 54 images containing a table.

<img src="images/table_detection.png" alt="" width="500">

**Task 5 - Sound Detection** Sports are highly multi-modal events. Sound is an important modality that can be used to detect events. They can be used as additional cues (eg, ball bounces). This task is to detect the exact frame when the ball bounces on the table using sound. In table tennis, the ball bounces on the table for every valid stroke. Videos are provided with the ball annotated. For this task we provide a total of 56 audio files.

<img src="images/bounces.png" alt="" width="500">

**Task 6 - Score and Results Extraction** In most sports, the outcome is presented on a scoreboard, featuring the current score of the game. These scoreboards are typically physical LCD screens close to the referee. Digital versions of scoreboards are also displayed on TV broadcasts as overlays as in table tennis where score and players' names are displayed. For this task we provide a total of 96 images containing a virtual scoreboard.

<img src="images/score_exemples.png" alt="" width="500">

