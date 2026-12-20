---
title: "Classifying poultry disease from a phone photo"
description: "A class project that used classical ML to flag four poultry diseases from images a farmer could take with a phone."
kind: Project
project_url: "https://github.com/MuaazWahid/cs550/blob/main/midterm/README.md"
---

Can a phone photo tell a farmer whether a bird is sick before symptoms are obvious? That was the question behind this CS550 midterm project, built with Glenn Marvin Musoke at San Francisco Bay University.

## The problem

Coccidiosis, Newcastle disease, and salmonella can move quickly through a flock, and early detection usually means a lab. A model that could triage a photo on a phone would give farmers a much faster first signal. We framed it as a four-class image classification problem: **coccidiosis, healthy, Newcastle disease, and salmonella**.

## The data and approach

We used a Kaggle dataset of roughly **6.8k images (~8.6 GB)**. The pipeline deliberately stayed simple:

- Optional grayscale conversion
- Center crop to 800×800
- Flatten into 1D NumPy arrays
- Label-encode the four classes

We then compared SVM, decision tree, random forest, logistic regression, and XGBoost. Random forest and XGBoost performed best, and feature-importance views gave us some sense of which image regions the models were using.

## What I took away

The useful result was also a caution. Classical models on flattened pixels gave us a baseline, but the underrepresented class (Newcastle disease) dragged precision down, and flattening throws away most of the spatial structure in a leaf or bird photo. That pushed us toward convolutional models for the final project.

> [FILL IN] Exact accuracies / confusion matrix, which part of the pipeline I personally owned, and whether we put any of this behind a demo or API.

## Related

- [Cauliflower leaf disease classification](/posts/cauliflower-leaf-disease-classification/) — the follow-up project.
