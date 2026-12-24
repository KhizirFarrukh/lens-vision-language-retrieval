# Lens: Vision-Language Retrieval

Train a CLIP-style dual encoder with contrastive loss for bidirectional image-text search. Covers in-batch negatives, temperature scaling, and zero-shot classification transfer.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

A shared embedding space lets people search images with sentences and sentences with images.

| | |
|---|---|
| **Input** | Text or image |
| **Output** | ranked matches from the other modality |
| **Category** | Multimodal |
| **Difficulty** | Expert |

## Planned work

1. **Data loader**
2. **Dual encoder**
3. **Contrastive loss**
4. **Scale study**
5. **Zero-shot**

The end product: a text-to-image search app.

## Data

Flickr30k and a subset of Conceptual Captions (URL list; many links have decayed).

- <https://huggingface.co/datasets/nlphuji/flickr30k>
- <https://github.com/google-research-datasets/conceptual-captions>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd lens-vision-language-retrieval
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, PyTorch, open_clip, FAISS, Gradio

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
