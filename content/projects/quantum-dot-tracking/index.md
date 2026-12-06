---
title: "Tracking quantum dots in neurons"
date: 2020-01-22
summary: "Jupyter notebooks that find quantum dots in microscope image sequences of neuronal cells and follow each dot's brightness from frame to frame."
kind: software
tags: [Python, Image analysis, Quantum dots]
status: finished
figure: figure.svg
figure_caption: "A stack of frames with a region drawn round each dot, and the brightness inside one region plotted frame by frame. The analysis looks for the peaks in that trace."
---

The first notebook uses trackpy to locate bright spots in every frame and link them into tracks. The later ones take a simpler route: they combine the frames into one image, threshold it, and mark each dot with a distance transform and a search for local maxima. Summing the pixel values in a circular region round each dot, frame by frame, gives one brightness trace per dot. Peaks are then picked out of the traces above a fitted baseline. Side notebooks try blob detection and watershed segmentation for the same job.

It is research code with fixed paths, and the images aren't in the repository.
