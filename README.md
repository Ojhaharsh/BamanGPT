# BamanGPT
The simplest way to understand GPT architecture.
A minimalist, character-level GPT implementation.  
This repository contains a complete decoder-only Transformer in just 111 lines of Python.   
It's designed to be a clean-room implementation with no external weights, no complex dependencies beyond PyTorch, and zero hidden boilerplate.

## Core Features
- **Full Transformer Architecture**: Causal Self-Attention, MLP, LayerNorm, and Residuals.
- **Self-Contained Trainer**: Includes a minimal batching loop and AdamW optimizer.
- **Custom Data Support**: Automatically trains on `input.txt` if present.
- **Tiny & Readable**: The entire logic fits on one screen.
