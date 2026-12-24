# Vision-Language Retrieval

**Project name:** Lens
**Category:** Multimodal
**Difficulty:** Expert

## Overview

Train a CLIP-style dual encoder with contrastive loss for bidirectional image-text search. Covers in-batch negatives, temperature scaling, and zero-shot classification transfer.

## Motivation

A shared embedding space lets people search images with sentences and sentences with images.

## Problem definition

- **Input:** Text or image
- **Output:** ranked matches from the other modality

## Data

Flickr30k and a subset of Conceptual Captions (URL list; many links have decayed).

- <https://huggingface.co/datasets/nlphuji/flickr30k>
- <https://github.com/google-research-datasets/conceptual-captions>

## Approach

- **Data loader:** Image-caption pairs with deduplication.
- **Dual encoder:** Small image and text encoders with projection heads.
- **Contrastive loss:** Symmetric InfoNCE with learnable temperature.
- **Scale study:** Batch size and pretrained versus scratch encoders.
- **Zero-shot:** Classify with prompt templates.

**Models compared:** Random retrieval, own dual encoder, fine-tuned pretrained CLIP.

## How success is measured

Recall@1/5/10 both directions and zero-shot accuracy.

## Challenges

- Small batches give few negatives.
- Web captions carry bias.

## Deliverable

A text-to-image search app.

## Technology

Python, PyTorch, open_clip, FAISS, Gradio

## Possible extensions

- Hard-negative mining.
