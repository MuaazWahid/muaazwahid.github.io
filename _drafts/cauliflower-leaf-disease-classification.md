---
title: "Classifying cauliflower leaf disease from a photo"
description: "Comparing classical ML models on cauliflower leaves, and why the best result still pointed toward CNNs."
kind: Project
project_url: "https://github.com/MuaazWahid/cs550/blob/main/final/README.md"
---

For the CS550 final project, Glenn Marvin Musoke and I turned from poultry to crops: could we classify a cauliflower leaf as healthy, black rot, or insect-damaged from an image?

## The problem

Black rot and insect damage have different treatments, and both are easier to manage early. The goal was a model a farmer could eventually run from a phone — real-time monitoring, precision farming, and smartphone-based diagnosis rather than a lab visit.

## Data and preprocessing

The Kaggle dataset had about **5.3k images (~6.25 GB)**, including both original photos and processed versions with the background masked out. Each image was:

- Optionally grayscaled
- Center-cropped to 500×500
- Resized to 64×64
- Flattened into a 1D NumPy array, with labels encoded

## Model comparison

| Model | Accuracy | Note |
|---|---:|---|
| SVM (linear) | 53% | Fast, lower accuracy |
| SVM (RBF) | 64% | Better recall on the minority class |
| Decision tree | 51% | Overfit with small depth |
| Random forest | 68% | Best overall |
| Logistic regression | 57% | Decent but less robust |
| XGBoost | 64% | Strong alternative |

We tuned SVM with `GridSearchCV` (best `C=10`, `gamma='scale'`, 62% CV accuracy), then used PCA with six components for visualization and DBSCAN to look at cluster structure in that reduced space. Processed/grayscale variants helped slightly in some configurations, and limited samples for minority classes remained the main source of errors.

## What I took away

A 68% baseline is enough to learn from and not enough to ship. The flattening step discards spatial structure, and the class imbalance is real. The natural next steps — a CNN, more diverse data, and a mobile-friendly interface — are the parts I'd want to pick up if revisiting this.

> [FILL IN] My specific contribution, which notebook I drove, and any qualitative error analysis beyond the accuracy table.

## Related

- [Poultry disease classification](/posts/poultry-disease-classification/) — the midterm project that led to this one.
