# Plan: Lens (Vision-Language Retrieval)

## Objective

**Given:** Text or image.

**Produce:** ranked matches from the other modality.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a text-to-image search app.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: Flickr30k and a subset of Conceptual Captions (URL list; many links have decayed).
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Data loader

Image-caption pairs with deduplication.

### Phase 2: Dual encoder

Small image and text encoders with projection heads.

### Phase 3: Contrastive loss

Symmetric InfoNCE with learnable temperature.

### Phase 4: Scale study

Batch size and pretrained versus scratch encoders.

### Phase 5: Zero-shot

Classify with prompt templates.

### Phase 6: Package and write up

- Build the deliverable: a text-to-image search app.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Random retrieval, own dual encoder, fine-tuned pretrained CLIP.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Recall@1/5/10 both directions and zero-shot accuracy.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Small batches give few negatives | Gradient accumulation does not add negatives, so use a memory bank and compare |
| Web captions carry bias | Document and probe it |

## Tools

Python, PyTorch, open_clip, FAISS, Gradio

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Data loader
- [ ] Phase 2: Dual encoder
- [ ] Phase 3: Contrastive loss
- [ ] Phase 4: Scale study
- [ ] Phase 5: Zero-shot
- [ ] Phase 6: Package and write up
