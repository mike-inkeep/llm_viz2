---
title: BertViz
description: Interactive Python/Jupyter tool for visualizing attention mechanisms in Transformer models, with head view, model view, and neuron view.
source_url: https://github.com/jessevig/bertviz
media_type: text/html
date_fetched: 2026-05-22
author: Jesse Vig
preservation: text-extracted
tags:
  - source
  - immutable
  - layer-ingest
  - text
---

## BertViz

BertViz is an interactive visualization tool for examining attention mechanisms in Transformer language models. It operates through a Python API compatible with most Hugging Face models and runs within Jupyter or Colab notebooks.

The tool extends the Tensor2Tensor visualization utility by Llion Jones, offering three distinct visualization perspectives on attention behavior.

### Visualization Types

**Head View**: Displays attention patterns for one or more attention heads within a single layer.

**Model View**: Provides a high-level overview of attention across all layers and heads simultaneously, enabling broad pattern recognition.

**Neuron View**: Reveals individual neurons in query and key vectors, demonstrating their role in computing attention weights.

### Supported Model Types

- Self-attention architectures (BERT, GPT-2, RoBERTa)
- Encoder-decoder models (BART, T5, MarianMT)
- Custom Transformer implementations with available attention weights

### Key Features

- Dark and light display modes
- Layer filtering for improved performance on large models
- Sentence-pair visualization with attention filtering options
- HTML export functionality for standalone viewing

### Limitations

Performance degrades with lengthy inputs or very large models. The neuron view restricts support to modified versions of BERT, GPT-2, and RoBERTa. Attention visualization illuminates architectural properties but doesn't directly explain model predictions.

### License & Attribution

Licensed under Apache 2.0. Academic paper: "A Multiscale Visualization of Attention in the Transformer Model" (ACL 2019).
