# Graph Neural Networks — Link Prediction Project

## Overview
This project implements a **Link Prediction task** using a **Graph Neural Network (GNN)**.  
The objective is to predict whether a connection (edge) should exist between two nodes in a graph based on structural patterns.

The implementation follows a complete pipeline:
- Graph construction
- Data preparation
- GNN-based embedding learning
- Link prediction
- Model evaluation

---

## Problem Definition — Link Prediction

Link Prediction aims to answer:

> Given two nodes in a graph, should there be an edge between them?

This is commonly used in:
- Social networks (friend recommendation)
- Knowledge graphs
- Biological networks

---

## Dataset Description — Facebook SNAP

This project uses the Facebook Ego Network dataset from the Stanford SNAP repository.

### Dataset Characteristics
- Nodes represent users
- Edges represent friendship connections
- Data is provided as an edge list
- Real-world social network structure

### Key Properties
- Undirected graph
- Sparse connectivity
- Presence of highly connected nodes (hubs)

---

## Step 1 — Graph Construction

The dataset is loaded from an edge list and converted into a graph.

- Each line: `(u, v)` represents an edge between two nodes
- Graph is undirected
- Nodes are automatically created when edges are added

---

## Step 2 — Preparing Data for Link Prediction

### Core idea:
Hide some edges and try to predict them

### Process:
1. Split edges:
   - 80% for training
   - 20% for testing

2. Remove test edges from the graph to create the training graph

3. Generate negative samples:
   - Node pairs that do not have an edge

4. Create labels:
   - 1 for real edges
   - 0 for fake edges

---

## Step 3 — Largest Connected Component (LCC)

To ensure proper training:

- Extract the largest connected component
- Remove isolated or disconnected nodes

### Reason:
Graph Neural Networks rely on neighborhood information. Disconnected nodes do not provide useful structural context.

---

## Step 4 — Node Mapping

After converting the graph to PyTorch Geometric format, node indices are reindexed.

### Problem:
- Original node IDs from NetworkX do not match embedding indices

### Solution:
- Create a mapping:
- `original node ID → new index`
- - Apply this mapping to all edge lists

---

## Step 5 — Learning Node Embeddings (GCN)

A Graph Convolutional Network (GCN) is used to learn node representations.

### Architecture:
- Input layer: node features
- Hidden layer: aggregates information from neighbors
- Output layer: produces node embeddings

### Key idea:
Each node updates its representation based on its neighbors.

### Output:
Each node is represented by a vector (embedding)

---

## Step 6 — Link Prediction Mechanism

To predict an edge:

1. Retrieve embeddings of two nodes
2. Compute similarity using dot product
3. Apply sigmoid to obtain a probability

### Interpretation:
- High probability → likely edge
- Low probability → unlikely edge

---

## Step 7 — Training the Model

The model is trained to distinguish between:
- Real edges (positive samples)
- Fake edges (negative samples)

### Loss Function:
Binary Cross Entropy (BCE)

### Training Process:
1. Compute node embeddings
2. Predict edge scores
3. Compare predictions with labels
4. Update model weights

---

## Step 8 — Model Evaluation

The model is evaluated on unseen (test) edges.

### Metrics:
- Accuracy
- AUC (Area Under the Curve)
- Confusion Matrix

---

## Evaluation Results

### Accuracy
Accuracy: 0.7640562248995983

### AUC Score
AUC: 0.9162553829776938

### Confusion Matrix
<img width="539" height="453" alt="image" src="https://github.com/user-attachments/assets/ee7eb5da-cb83-4d94-8ccf-9705f3881671" />


---

## Success and Failure Analysis

### Success Case
An example where the model correctly predicted an edge:

- Edge: (u, v)
- Prediction: 1
- Actual: 1
- Probability: value

Explanation:
The model successfully identifies connections between nodes that share structural similarities, such as common neighbors or belonging to the same community.

---

### Failure Case
An example where the model made an incorrect prediction:

- Edge: (u, v)
- Prediction: 1 or 0
- Actual: opposite value
- Probability: value

Explanation:
Incorrect predictions may occur when nodes are in sparse regions or when structural patterns are not strong enough to indicate a clear relationship.

---

## Video Presentation

Add your video link here:
لسة معملتش الفيديو
