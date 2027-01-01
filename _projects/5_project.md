---
layout: page
title: Machine Learning RGB Compression
description: Perform lossy image compression via color quantization using unsupervised K-means clustering.
img: assets/img/p5.jpg
importance: 5
category: lecture
---

# Image Compression with From-Scratch K-Means & K-Medians Clustering

An unsupervised machine learning project that performs **color quantization (image compression)** directly from first principles using **NumPy**—with **no `scikit-learn` or pre-built clustering libraries**.

This repository demonstrates a foundational understanding of clustering algorithms by manually implementing vectorized distance calculations, centroid updates, convergence checks, and image reconstruction for both **Euclidean ($L_2$)** and **Manhattan ($L_1$)** distance metrics.

### At a Glance: Original vs. Compressed Results

| Original Image (`colorful.png`) | Compressed Comparison (`results.png` — $N = 2, 4, 8, 16$) |
| :---: | :---: |
| ![Original Image](colorful.png) | ![Compressed Results](results.png) |

---

## Visual Results

Below is a full view of the original input image (`colorful.png`) and the compressed outputs (`results.png`) generated with $N = 2, 4, 8,$ and $16$ color clusters using both $L_2$ (K-means) and $L_1$ (K-medians).

### Original Image (`colorful.png`)

![Original Image](colorful.png)

### Compressed Comparison (`results.png`)

![Compressed Results](results.png)

---

## How It Works

An RGB image of shape $(H, W, 3)$ is reshaped into a 2D array of pixel vectors of shape $(H \times W, 3)$, where each pixel represents a point in 3D RGB color space. Pixel values are normalized to floating-point values in $[0.0, 1.0]$.

The algorithm iteratively groups pixels into $K$ clusters using randomly sampled distinct pixels as initial centers, stopping when the centroid shift satisfies $\Vert{}\mathbf{c}_{\text{new}} - \mathbf{c}\Vert{}_2 \le \text{tol}$ or `max_iters` is reached.

### 1. Euclidean Distance ($L_2$ — K-Means)

To assign pixels to the nearest centroid without forming a large 3D distance tensor, the code uses the expanded squared Euclidean distance identity:

$$
\Vert{}x - y\Vert{}_2^2 = \Vert{}x\Vert{}_2^2 + \Vert{}y\Vert{}_2^2 - 2(x \cdot y)
$$

* **Update Rule:** Each new cluster center is computed as the **arithmetic mean** of all pixels assigned to that cluster, which directly minimizes the $L_2$ objective.
* **Empty Clusters:** If any cluster receives zero pixels, it is re-initialized with a randomly chosen pixel from the image.

### 2. Manhattan Distance ($L_1$ — K-Medians)

The $L_1$ distance is computed in memory-friendly chunks (default `50,000` pixels per chunk) to avoid high peak RAM usage on large images:

$$
d_1(x, y) = \sum_{i=1}^{c} \vert{}x_i - y_i\vert{}
$$

* **Update Rule:** Each new cluster center is computed as the **coordinate-wise median** of the pixels assigned to that cluster, which minimizes the $L_1$ objective (making this **K-medians** clustering).

---

## Choosing the Optimal $K$ (Balancing 90% Accuracy & Compression)

Choosing the number of clusters $K$ is a trade-off between **visual fidelity (accuracy)** and **compression ratio**. For an RGB image with $24$ bits per pixel, storing a palette of $K$ colors reduces each pixel index to roughly $\lceil \log_2(K) \rceil$ bits (e.g., $K=16$ uses only $4$ bits/pixel—a theoretical **$6\times$** reduction before lossless entropy coding).

Below are the most common methods for estimating the best $K$:

| Method | What It Measures | How to Pick $K$ |
| :--- | :--- | :--- |
| **Elbow Method (WCSS / Inertia)** | Within-cluster sum of squared distances: $\text{WCSS} = \sum_{j=1}^{K}\sum_{x \in C_j}\Vert{}x - \mu_j\Vert{}_2^2$ | Plot WCSS vs. $K$ and pick the "elbow" where adding more clusters yields diminishing returns (or where variance explained reaches $\ge 90\%$). |
| **Silhouette Score** | Cohesion vs. separation for each point: $s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))} \in [-1, 1]$ | Choose the $K$ that maximizes the average silhouette score across pixels (often computed on a random subsample for speed). |
| **Davies-Bouldin Index (DBI)** | Average similarity ratio between each cluster and its most similar neighbor. | **Lower is better**; pick the $K$ at the minimum DBI. |
| **Calinski-Harabasz Index (CHI)** | Ratio of between-cluster dispersion to within-cluster dispersion. | **Higher is better**; look for a clear peak as $K$ increases. |
| **Gap Statistic** | Compares observed $\log(\text{WCSS})$ against a uniform random reference dataset. | Pick the smallest $K$ where the gap stabilizes within one standard error of $K+1$. |

### Sample Elbow Method Plot (Targeting ~90% Variance Explained)

In image compression, **accuracy** can be quantified by the percentage of total color variance explained:

$$
R^2(K) = 1 - \frac{\text{WCSS}(K)}{\text{TSS}}
$$

where $\text{TSS}$ is the total sum of squares of all pixels around the global mean color.

```text
WCSS / Inertia (Normalized Error)
1.0 | * (K=1, 0% var explained)
    |  \
0.6 |   * (K=2)
    |    \
0.3 |     * (K=4)
    |      \
0.1 |-------*------------------  <-- ~90% Variance Explained (Error <= 0.10)
    |        \  * (K=16)  * (K=32)  * (K=64)
0.0 +----+----+----+----+----+----> K (Number of Clusters)
    1    2    4    8   16   32   64
              ^
        "Elbow" Zone (K ≈ 8–16)
```

* **At $K = 8$ to $K = 16$:** You typically hit the **elbow zone**, capturing roughly **90% of the image's color variance** while reducing the color palette from tens of thousands of unique RGB colors down to just 8–16 representative colors.

---

## Project Structure

```text
.
├── ml_compress.py      # From-scratch vectorized K-means / K-medians implementation
├── colorful.png        # Original input image
├── results.png         # Side-by-side comparison plot (N = 2, 4, 8, 16)
├── requirements.txt    # Python environment dependencies
└── README.md           # Project documentation
```

---

## Getting Started

### Prerequisites

Although `requirements.txt` contains a full environment freeze, `ml_compress.py` **only imports `time`, `numpy`, and `matplotlib`**.

Install the dependencies with:

```bash
pip install -r requirements.txt
```

### Usage

Run the script directly to compress `colorful.png` across $N = 2, 4, 8,$ and $16$ clusters for both `l2` and `l1` metrics and display the 4×2 comparison grid:

```bash
python ml_compress.py
```

You can also import and use the `compress` function in your own scripts:

```python
from ml_compress import compress

# Compress using Euclidean (L2) distance / K-means
img_l2 = compress("colorful.png", nclusters=8, metric="l2", max_iters=100, tol=1e-4, seed=42)

# Compress using Manhattan (L1) distance / K-medians
img_l1 = compress("colorful.png", nclusters=8, metric="l1", max_iters=100, tol=1e-4, seed=42)
```

---

## Function Parameters

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `filename` | `str` | — | Path to the input image file (PNG/JPG; alpha channel is dropped automatically). |
| `nclusters` | `int` | — | Number of color clusters ($K$). |
| `metric` | `str` | `"l2"` | Distance metric: `"l2"` (Euclidean / K-means) or `"l1"` (Manhattan / K-medians). |
| `max_iters` | `int` | `100` | Maximum number of clustering iterations. |
| `tol` | `float` | `1e-4` | Convergence threshold for the L2 norm of centroid shift. |
| `seed` | `int \| None` | `None` | Optional random seed for reproducible initialization. |

---

## Key Observations

* **$N = 2$ & $N = 4$:** Both metrics heavily abstract the image into dominant color palettes; $L_1$ (K-medians) tends to be less sensitive to extreme color outliers than $L_2$ (K-means).
* **$N = 8$ & $N = 16$:** The vibrant hues of the buildings and sky are well-preserved while using only a tiny fraction of the original image's unique RGB colors.
