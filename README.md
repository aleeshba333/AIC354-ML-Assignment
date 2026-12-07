# AIC354-ML-Assignment

## Introduction
This repository contains the completed solution for Assignment No. 3 of the
Artificial Intelligence course, covering Clustering (K-Means, DBSCAN,
Hierarchical Clustering) and Artificial Neural Networks with Backpropagation.

### Clustering
Clustering is an unsupervised learning technique used to group unlabeled data
points into clusters based on similarity, without using predefined labels.
It helps uncover hidden patterns such as customer segments, dense complaint
areas, or natural student groupings. Three algorithms were studied:

- **K-Means** – partitions data into a fixed number of spherical clusters by
  minimising distance to cluster centroids.
- **DBSCAN** – groups points based on density, automatically discovering
  clusters of arbitrary shape while labelling sparse points as noise.
- **Hierarchical Clustering** – builds a nested tree of clusters (a
  dendrogram) that can be cut at any level to obtain the desired number of
  groups.

### Artificial Neural Networks (ANN)
An ANN is a layered network of neurons (input, hidden and output layers) that
learns from data through forward propagation, loss calculation and
backpropagation. Weights and biases are adjusted using gradients computed via
the chain rule, which gradually reduces the loss and improves the network's
prediction accuracy over successive training epochs.

## Summary of Concepts Learned
- Difference between K-Means, DBSCAN and Hierarchical Clustering, and when
  to use each one.
- How core, border and noise points are defined in density-based clustering.
- How dendrograms help decide the number of clusters.
- The roles of weights, bias and activation functions in an ANN.
- How forward propagation, loss functions and backpropagation work together
  to train a neural network.

## Contents
- `Assignment-03.pdf` – completed assignment solution
- `Images/` – supporting diagrams for Clustering and ANN/Backpropagation
  - `Clustering.png` – K-Means, DBSCAN and dendrogram diagrams
  - `ANN-Backpropagation.png` – ANN structure and backpropagation cycle diagrams
