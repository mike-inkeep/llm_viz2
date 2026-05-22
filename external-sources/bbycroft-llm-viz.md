---
title: LLM Visualization by Brendan Bycroft
description: Interactive 3D visualization of a GPT-style language model during inference, walking through every step of the forward pass.
source_url: https://bbycroft.net/llm
media_type: text/html
date_fetched: 2026-05-22
author: Brendan Bycroft
preservation: text-extracted
tags:
  - source
  - immutable
  - layer-ingest
  - text
---

## LLM Visualization

A 3D interactive model of a working implementation of a GPT-style network. This visualization demonstrates the network architecture used in OpenAI's GPT-2 and GPT-3 models.

### Key Features

- **Demo Model**: Uses a minimal network from Andrej Karpathy's minGPT that performs letter sorting tasks on small lists of A, B, and C characters
- **Scalability**: Supports visualization of arbitrary network sizes, including GPT-2 scale (though full weights aren't downloaded due to file size constraints)
- **Educational Purpose**: Provides transparent insight into how foundational language models operate structurally

### Technical Stack

The codebase is predominantly TypeScript (91.8%), with supporting languages including Odin, SCSS, Assembly, JavaScript, and Python.

### Source

GitHub repository: https://github.com/bbycroft/llm-viz
