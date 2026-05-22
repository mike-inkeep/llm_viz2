---
title: Transformer Explainer
description: Interactive browser-based visualization of GPT-2's forward pass, letting users input text and watch the model predict the next token.
source_url: https://poloclub.github.io/transformer-explainer/
media_type: text/html
date_fetched: 2026-05-22
author: Aeree Cho, Grace C. Kim, Alexander Karpekov et al. (Georgia Institute of Technology)
preservation: text-extracted
tags:
  - source
  - immutable
  - layer-ingest
  - text
---

## Transformer Explainer

An interactive visualization tool that demonstrates how LLM Transformer models work, specifically using GPT-2 (small), a 124-million-parameter model. Users can input their own text sequence to see how the model processes it and predicts the next word.

### Core Concepts Explained

**What is a Transformer?**
Transformers are neural network architectures introduced in the 2017 paper "Attention is All You Need." They power models like GPT, Llama, and Gemini. Text-generative transformers work on "next-token prediction": given input text, they determine the most probable following word or subword.

**Architecture Components:**

1. **Embedding**: Text converts into tokens (words/subwords), then into numerical vectors capturing semantic meaning, with positional information added.
2. **Transformer Blocks**: These process data through multi-head self-attention (allowing tokens to communicate and capture relationships) and MLP layers (refining individual token representations). GPT-2 contains 12 such blocks.
3. **Output Probabilities**: Final layers transform embeddings into probability distributions for next-token prediction.

### Interactive Features

- Adjust a temperature slider to control the randomness of the model's predictions
- Experiment with top-k and top-p sampling methods
- Hover over tokens to highlight their attention weights

### Development

Created at Georgia Institute of Technology. Runs GPT-2 directly in browsers using ONNX Runtime, JavaScript, Svelte, and D3.js for visualization.
