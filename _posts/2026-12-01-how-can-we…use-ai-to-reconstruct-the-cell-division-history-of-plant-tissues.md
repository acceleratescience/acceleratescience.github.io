---
layout: blog-single
title: " How can we…use AI to reconstruct the cell division history of plant tissues?"
excerpt: >
  Climate change is increasingly threatening the foundations of food security,
  making understanding how plants grow and their responses to abiotic stress an
  increasingly important area of research. 

  Together with Kumud Saini in Sarah Robinson’s group from the Sainsbury Laboratory, I am studying thermomorphogenesis,  the phenomenon of how organ development is altered by temperature. We are using the most widely used model plant in biology - Arabidopsis thaliana – to investigate fundamental principles underpinning the response. Scientists are interested in how leaves grow differently depending on the ambient temperature,  warmer temperatures cause the leaves to be longer and narrower which can result in less desirable appearance and food waste. We therefore wanted to better understand what was driving the differences in leaf growth at different temperatures.  
author: Elise Laruelle, Research Associate, the Sainsbury Laboratory
date: 2026-12-01T14:17:45+00:00
image: /assets/uploads/elise-laruelle-blogpost-photo-1-.jpg
---
Climate change is increasingly threatening the foundations of food security, making understanding how plants grow and their responses to abiotic stress an increasingly important area of research. 


Together with Kumud Saini in Sarah Robinson’s group from the Sainsbury Laboratory, I am studying thermomorphogenesis,  the phenomenon of how organ development is altered by temperature. We are using the most widely used model plant in biology - Arabidopsis thaliana – to investigate fundamental principles underpinning the response. Scientists are interested in how leaves grow differently depending on the ambient temperature,  warmer temperatures cause the leaves to be longer and narrower which can result in less desirable appearance and food waste. We therefore wanted to better understand what was driving the differences in leaf growth at different temperatures.

\
Sarah Robinson’s group is looking at the surface of the leaf epidermis - an accessible tissue for studying leaf development - to propose hypotheses on how cellular mechanisms and their regulation impact plant development. Leaves experience changes in cell divisions and cell fate under warming, a previous study on leaf thermomorphogenesis (Saini et al 2022) directed our attention to track and study cell division at the early stages of development.  Cell division is typically studied by filming the growing leaf with a microscope and following each cell to identify when it divides. Although effective for cell tracking, this method is time consuming and can damage the leaf. 


To reduce the need for repeat imaging, we are training a neural network to reconstruct the cell division history of plant proliferative tissues from a single static image with the aim of making it possible to find cell lineage from only one time point.


This project was supported by a grant from the Accelerate-C2D3 funding call, which enabled me to dedicate my time to the project and build a small team to work on it, to take the research to the next stage. 

**Planting the seed for success**


Cells on the mature leaf’s epidermis have different shapes to suit their function - round cells for breathing and jigsaw cells for structural purposes. During the early leaf stages before acquiring their final function, the leaf’s cells are quite stereotypical. As the cells don’t move, experts can guess how they have divided to give rise to two new cells, and which wall is new. Using a classical method, scientists overlay two images taken at different times to compare the segmentation of the two time points to pinpoint new cell walls created. But this method has limitations such as temporal distance between the time points and error accumulation.


Enabled by the Accelerate-C2D3 funding, with guidance of Carola Bibiane Schönlieb and her team from the Department of Applied Maths and Theoretical Physics at the University of Cambridge, deep learning approaches have been explored and developed by a master student, Eris Ilina in the Robinson lab. 


We used time lapses of proliferative tissues from A. thaliana as training data, as well as combining several existing approaches to encode images and help the network understand the geometry of cells. Ground-truth data built from the lineage of several organs was used to guide the network to detect cells originating from the same division event. This process enabled us to develop a tool capable of taking a pattern from the segmentation of data and returning a cell lineage. 


On validation sets, the model is performing better on strictly proliferative tissues with a precision reaching 97% in the prediction of the recent divisions, in comparison to 89% for young developing leaves. Due to the progressive differentiation of the leaf’s cell to acquire their function, we observe a progressive change of the cell geometries making them less looking like at proliferative stage. The decrease in performance on leaf tissues reflects this biological process.


One challenge that needed to be overcome was accessing refined and precise datasets covering the biological question. Eris has explored and corrected the data sets to exclude doubts on the origin of the wrong predictions. Moreover, data adjustments included the spatial dimensionality of the organs requiring the use of algorithms transferring 3D surfaces into 2D images as the use of approximations of the 3D images may have impacted the network’s prediction.


This short-term project was designed in part to test the accuracy of the model to infer the dynamics from static images of leaves so we can look at how properties of the leaf cell walls evolved over longer periods. It will make it possible to combine cell division estimates with other data that can only be obtained on fixed or dead tissue including herbarium specimens or samples collected in the field. This greatly expands its use beyond the basic research questions that initially motived its development. 


By extending an interface with the deep learning approach, the tool has been embedded in [ImageJ](http://imagej.net/plugins/treej) which is a popular open-source software for image analysis. This makes the tool widely available, and others can also further develop it for their own purposes. 


**Future growth**


The model could prove valuable in examining how increases in temperature affect leaf cell growth. We already know that an increase of 5°C changes the morphology of the leaf with fewer, larger cells. The tool can enable us to make quicker progress in identifying the mechanism underpinning this change. The\[KL4.1] high throughput nature of the method also makes it possible to screen for mutations or other changes in gene expression that could alter the response to high temperature, potentially identifying new candidates in our fight to create plants that are more resistant to temperature fluctuations.

Laruelle, E., Palauqui, JC., Andrey, P. *et al.* TreeJ: an ImageJ plugin for interactive cell lineage reconstruction from static images. *Plant Methods* **19**, 128 (2023). https://doi.org/10.1186/s13007-023-01106-x

F﻿ind the tool on [ImageJ.](http://imagej.net/plugins/treej)

*This project was funded through the 2025 Accelerate-C2D3 funding call for novel applications of AI for research and innovation. You can read more about other funded projects [here.](https://science.ai.cam.ac.uk/news/2025-11-26-ai-for-tomorrows-breakthroughs-15-new-projects-funded-to-transform-research)*