---
layout: page
title: Isomap 2D Mapping Python
description: Isomap dimensionality reduction example showing 2D manifold unfolding via connected graphs and Dijkstra shortest path algorithm.
img: assets/img/p3.jpg
importance: 3
category: Lecture
---

# Isomap Dimensionality Reduction: Unfolding the Face Manifold

This project explores **non-linear dimensionality reduction** using the **Isomap (Isometric Feature Mapping)** algorithm to embed high-dimensional facial image data into a meaningful 2D representation. Unlike linear techniques such as **Principal Component Analysis (PCA)**, which project data onto a flat hyperplane, Isomap preserves the intrinsic geometry of the underlying manifold—arranging photos on a 2D surface based on face orientation and similarity rather than scattering them randomly.

---

## 📊 Visualizations

### 1. 2D Embedding Scatter Plot
![Scatter Plot of 2D Embedding](scatter_plot.png)
*Figure 1: The resulting 2D coordinate space showing the global structure of the dataset after manifold unfolding.*

### 2. Unfolded Face Manifold
![Unfolded Face Manifold](unfold_plot.png)
*Figure 2: Facial images mapped directly onto their embedded 2D coordinates. Similar faces and poses cluster naturally along smooth, continuous axes (such as left-to-right yaw and up-to-down pitch).*

---

## 🧠 Technical Background

### Linear vs. Non-Linear Dimensionality Reduction

#### Principal Component Analysis (PCA)
**PCA** is a classical linear dimensionality reduction technique that identifies orthogonal axes (principal components) maximizing the variance of the data. Mathematically, it computes the eigenvectors and eigenvalues of the sample covariance matrix:

$$\Sigma = \frac{1}{n} X^T X$$

While PCA is fast and effective for linearly structured data, it relies strictly on **Euclidean distance** in the ambient high-dimensional space. For data lying on a curved surface (such as rotated images of a 3D face), Euclidean distance can "short-circuit" across empty space, mixing together faces with very different poses.

#### Isomap (Isometric Feature Mapping)
**Isomap** extends classical **Multidimensional Scaling (MDS)** by replacing straight-line Euclidean distances with **geodesic distances**—the shortest path distances along the surface of the manifold itself. By doing so, the 2D embedding arranges photos based on the continuous orientation of the faces, keeping visually similar poses closest together.

---

## ⚙️ Algorithm Pipeline

### 1. Neighborhood Graph & Adjacency Matrix
To approximate the manifold, we first construct a weighted neighborhood graph $G = (V, E)$, where each image is a node. Using either **$k$-Nearest Neighbors ($k$-NN)** or an **$\epsilon$-neighborhood**, edges are formed between local neighbors and stored in a sparse **adjacency matrix** $A$:

$$A_{ij} = \begin{cases} d(x_i, x_j) & \text{if } x_j \text{ is a neighbor of } x_i \\ 0 & \text{otherwise} \end{cases}$$

Here, $d(x_i, x_j)$ represents the pairwise Euclidean distance between image vectors in pixel space.

### 2. Verifying Graph Connectivity with the Laplacian Matrix
Before computing shortest paths, the neighborhood graph **must be fully connected**; otherwise, disconnected components will yield infinite geodesic distances, causing the embedding to fail.

We verify connectivity using the **Graph Laplacian** $L$:

$$L = D - A_{unweighted}$$

where $D$ is the diagonal degree matrix ($D_{ii} = \sum_j A_{unweighted, ij}$) and $A_{unweighted}$ is the binary adjacency matrix. A fundamental theorem of spectral graph theory states that the **multiplicity of the eigenvalue $\lambda = 0$** of the Laplacian matrix equals the number of connected components in the graph:

- If there is **exactly one zero eigenvalue** ($\lambda_1 = 0, \lambda_2 > 0$), the graph is fully connected.
- If multiple zero eigenvalues exist, the neighborhood parameter ($k$ or $\epsilon$) must be increased until the manifold forms a single connected component.

### 3. Geodesic Distance Matrix
Once connectivity is confirmed, we run a shortest-path algorithm (such as **Dijkstra's** or **Floyd-Warshall**) over the weighted adjacency matrix to approximate the geodesic distance matrix $D_G$, where $(D_G)_{ij}$ is the length of the shortest path between image $i$ and image $j$ along the graph.

### 4. Manifold Unfolding (Classical MDS)
Finally, we apply **Classical Multidimensional Scaling (MDS)** to the squared geodesic distance matrix $D_G^2$:

1. Apply double centering to obtain the Gram (inner product) matrix:
   $$B = -\frac{1}{2} H D_G^2 H, \quad H = I - \frac{1}{n}\mathbf{1}\mathbf{1}^T$$
2. Compute the top $d = 2$ eigenvalues ($\lambda_1, \lambda_2$) and eigenvectors ($v_1, v_2$) of $B$.
3. Project the data into the 2D space:
   $$Y = V_2 \Lambda_2^{1/2}$$

This yields the final 2D embedding shown in `unfold_plot.png`, smoothly unfolding the intrinsic degrees of freedom of the facial images.

---

## 📁 Repository Structure

```text
.
├── scatter_plot.png   # 2D scatter visualization of the embedded points
├── unfold_plot.png    # 2D manifold with actual face images plotted at their embeddings
└── README.md          # Project documentation
```
