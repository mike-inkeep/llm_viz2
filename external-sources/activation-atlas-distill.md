---
title: Activation Atlas
description: Distill publication introducing activation atlases — global maps of what neural network layers have learned, built by collecting and projecting millions of activations.
source_url: https://distill.pub/2019/activation-atlas/
media_type: text/html
date_fetched: 2026-05-22
author: Shan Carter, Zan Armstrong, Ludwig Schubert, Ian Johnson, Nick Cammarata, Gabriel Goh, Chris Olah
preservation: text-extracted
tags:
  - source
  - immutable
  - layer-ingest
  - text
---

## Activation Atlas

Published March 6, 2019. DOI: 10.23915/distill.00015.

### Overview

This research introduces activation atlases, a visualization technique that maps millions of neural network activations to reveal learned features in image classification models like InceptionV1.

### Core Method

1. Collect ~1 million activations from random images
2. Use UMAP/t-SNE to project high-dimensional activation vectors into 2D space
3. Grid the 2D layout and average activations per cell
4. Apply feature inversion to visualize each averaged activation

### Key Findings

**Layer Progression**: "Early layers represent textures and simple patterns, mid layers show individual concepts like eyes and water, and final layers align with output classes."

**Compositional Understanding**: The atlas reveals how networks combine basic visual elements (windows + crane + water) to classify complex objects (fireboat).

**Vulnerability Discovery**: By comparing class-specific activation patterns, researchers identified exploitable features — for example, a baseball patch can shift classification from "grey whale" to "great white shark."

### Advantages

- Global view of network representations beyond single inputs
- Human-interpretable visualization of hidden layer concepts
- Reveals network misconceptions and failure modes

### Limitations

- Sample-dependent (only shows activations within training data distribution)
- Loses compositional structure of activation space
- Computationally expensive
- Sensitive to dimensionality reduction hyperparameters
