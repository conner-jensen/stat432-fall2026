---
name: cluster-analysis
description: >
  Cluster observations with K-means, hierarchical, and
  spectral methods and write a one-page report. Use only
  when the student explicitly asks to use cluster-analysis.
disable-model-invocation: true
---

# Cluster analysis

Use this skill only after an explicit request. The student
supplies the data file, the observation identifier, the
numeric features, and (optionally) a label used only after
selection. Do not assume names or results. Implement in R.

## Methods

Compare exactly these three algorithms in the same
coordinate space:

- K-means, 25 random starts
- complete-linkage hierarchical clustering, Euclidean
  distance, cut at K
- spectral clustering: symmetrized k-nearest-neighbor
  graph with k = max(5, round(log n)), unweighted edges,
  normalized Laplacian I - D^{-1/2} A D^{-1/2}, the first
  K eigenvectors, row-normalized, then K-means with 25
  starts

An embedding is not a clustering method. Do not add extra
algorithms.

## Protocol

1. Set and report a random seed.
2. Center and scale each feature. Compute PCA. Keep the
   first d scores, where d is the minimum of 5, n-1, and
   the number of components needed for 50% of the variance.
   Cluster in that d-dimensional space.
3. Try K = 2, ..., min(4, max(2, floor(n/5))).
4. Discard a candidate if its smallest cluster has fewer
   than max(2, floor(0.1 n)) observations.
5. Score remaining candidates by mean silhouette width in
   the PCA space.
6. Among scores within 0.05 of the maximum, choose the
   smallest K. If several methods share that K, keep the
   larger silhouette. If still tied, prefer K-means, then
   complete linkage, then spectral.
7. Do not use class labels, if any, to choose K or the
   method. Use labels only to interpret the selected
   clustering after it is chosen.

## One-page report

Write at most one printed page, including all text,
figures, and tables. Present clustering results from only
the selected method. Other methods may be named, and their
silhouette scores may be listed, only to justify the
choice. Do not plot or tabulate their cluster assignments.

The page must contain:

- the seed, n, p, d, and the three algorithms
- the selection rule and the chosen method and K
- one figure: the first two principal components, colored
  by the selected clusters
- one table: selected cluster sizes, and label counts only
  if labels were supplied
- a short reading of the groups and the main limitations

Do not exceed one printed page. Do not present clustering
results from more than one method.
