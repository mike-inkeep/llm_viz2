---
title: The Illustrated Transformer
description: Jay Alammar's widely-referenced illustrated walkthrough of the Transformer architecture, covering self-attention, multi-head attention, and positional encoding.
source_url: https://jalammar.github.io/illustrated-transformer/
media_type: text/html
date_fetched: 2026-05-22
author: Jay Alammar
preservation: text-extracted
tags:
  - source
  - immutable
  - layer-ingest
  - text
---

## The Illustrated Transformer

Jay Alammar's widely-referenced post explains the Transformer architecture through visual illustrations.

### Core Structure

The Transformer consists of encoding and decoding components. The encoding component is a stack of encoders with decoders of matching quantity, creating parallel paths for processing.

### Self-Attention Mechanism

Self-attention enables the model to understand relationships between words. For example, when processing "it" in a sentence like "The animal didn't cross the street because it was too tired," the mechanism associates "it" with "animal" through attention weights.

### Multi-Head Attention

Rather than single attention calculations, the Transformer uses multiple attention heads simultaneously. This "expands the model's ability to focus on different positions" and provides various representation subspaces for improved performance.

### Positional Encoding

Since Transformers process tokens in parallel (unlike sequential RNNs), they require positional information. The architecture adds a vector to each input embedding following specific patterns to help the model understand word order.

### Training Process

During training, the model compares outputs against expected results using a loss function. Training aims to generate probability distributions where each probability distribution is represented by a vector aligned with the vocabulary.

### Impact

The post has been translated into 10+ languages and featured in courses at Stanford, Harvard, MIT, Princeton, and CMU, making it one of the most influential resources in ML education.
