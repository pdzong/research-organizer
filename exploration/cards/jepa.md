# What do joint-embedding predictive architectures (JEPAs) learn?

Status: stub
Last updated: 2026-12-17
Related: [platonic representations](platonic-representation.md) ·
[vision encoder](vision-encoder.md)

## L0 Headline

A JEPA learns by making the embeddings of two related inputs agree, while an
anti-collapse term keeps the embeddings spread out. It never reconstructs
pixels or tokens. Which inputs count as "related" (the positive pairs, or
views) decides what the embedding keeps.

## Seed notes (to expand with `/investigate jepa`)

- Origin in vision: I-JEPA predicts the embeddings of masked image blocks
  from a context block (Assran et al. 2023, CVPR, arXiv:2301.08243).
- `[proven]` With whitened second-order anti-collapse, the optimum is the
  spectral embedding of the graph that positive pairs draw. Change the pairs
  and you change the embedding (HaoChen et al. 2021, arXiv:2106.04156;
  Balestriero & LeCun 2022, NeurIPS).
- LeJEPA replaces heuristics (stop-gradient, teacher networks) with one
  regularizer, SIGReg, which pushes embeddings toward an isotropic Gaussian
  (Balestriero & LeCun 2025, arXiv:2511.08544).
- `[proven]` for the constructions given: SIGReg can make every optimum keep
  nuisance that the views do not share (Xu 2026, arXiv:2611.12137).
- View design is the main lever for cross-modal alignment. See
  [platonic representations](platonic-representation.md): good-view text
  JEPAs align with vision encoders far better per sample than next-token
  prediction (arXiv:2610.39302) `[empirical]`.
- The type of visual prior decides what a VLM can read: V-JEPA features hold
  object speed that a VLM built on them does not use (arXiv:2611.17831, abstract only).
  See [vision encoder](vision-encoder.md).

## Open questions

- [ ] Which view families (crops, masks, other observations, generated
      rewrites) give the best features for which downstream tasks?

## Log

- 2026-12-17: stub created from the
  [platonic representations](platonic-representation.md) investigation.
  Sources reused from that card; I-JEPA metadata checked with Semantic
  Scholar.
