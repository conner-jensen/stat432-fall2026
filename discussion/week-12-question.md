---
id: w12-connerj2-kmeans-rings
title: "Why can K-means miss ring-shaped groups?"
author: "Conner Jensen (connerj2)"
---

K-means looks for round groups around a center. Two concentric rings can be well separated along the circle, but each ring has the same center.

Why does K-means usually fail on that shape? What does spectral clustering change by clustering in Laplacian coordinates instead of the original $x$?
