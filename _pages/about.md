---
layout: about
title: about
permalink: /
description: Askar Tsyganov, HSE University. Numerical linear algebra, optimization, and matrix and tensor methods for machine learning.
profile:
  image: face.png
  role: Master’s student
  institution: HSE University
  institution_url: https://www.hse.ru/en/

# Add assets/pdf/cv.pdf to display the CV link.
# Mark each featured paper selected={true} in papers.bib and use its key below.
highlights:
  parkina2027fast:
    summary: >-
      Our SVD uses polar decomposition and a regularized backward pass.
      On an NVIDIA B200, we saw **up to 2× speedups** over FP32 baselines on medium-sized square matrices.
    links:
      Demo notebook: https://github.com/fallnlove/cans_svd/blob/main/demo.ipynb
      Benchmarks: https://arxiv.org/pdf/2609.32505#page=5
      ICLR blog post: https://iclr-blogposts.github.io/2026/blog/2026/polar-svd/
  tsyganov2026matrix:
    summary: >-
      We estimate the largest Euclidean row or column norm using only matrix-vector products.
      We bound the number of products needed and apply the estimators to neural network Jacobians.
    links:
      Seminar in Russian: https://youtu.be/e9RBvASLrN0
  tsyganov2026lower:
    summary: >-
      Multiplying a 3 × 2 matrix by a 2 × 5 matrix requires **exactly 25 multiplications**
      in an optimal bilinear algorithm over any field. Our AI-assisted lower-bound proof is formally verified in Lean 4.
---

I’m a master’s student in applied mathematics and computer science at HSE University and a research assistant in the [HDI Lab](https://cs.hse.ru/en/iai/hdilab/). My supervisors are [Sergey Samsonov](https://scholar.google.com/citations?user=8BwDmyMAAAAJ) and [Maxim Rakhuba](https://scholar.google.com/citations?user=-WOI9p8AAAAJ).

My research focuses on **numerical linear algebra and optimization** for machine learning. I’m particularly interested in matrix and tensor methods, from proving bounds on their computational cost to building efficient implementations.
