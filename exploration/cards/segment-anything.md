# What do promptable segmentation models like SAM 3 buy, and where do they stop?

Status: draft
Last updated: 2026-12-07
Related: [vision encoder](vision-encoder.md)

## L0 Headline

SAM 3 and SAM 3.1 (Meta, 2025–26) find, cut out and track every instance of
a short concept in images and video. They roughly double the accuracy of
earlier systems, mostly thanks to a human-plus-AI data engine. They stop at
out-of-domain concepts, long queries, and video cost per tracked object.

## Core ideas

1. Each SAM generation widened the task and built a data engine to match:
   clicks to masks (SAM), video memory (SAM 2), and concept prompts (SAM 3).
   Data is the main lever. In SAM 3's ablations, high-quality data adds
   +14.6 cgF1, against +1.5 for the presence head (arXiv:2511.16719)
   `[empirical, self-reported]`.
2. Concepts generalize worse than shapes. SAM 3 reaches about 74% of human
   accuracy on its own benchmark. It reaches 15.2 AP on 100 specialized
   domains, and remote-sensing text prompts get 11.7 mAP where one visual
   example gets 67.4 `[empirical]`.
3. In video, cost grows with the number of tracked objects, because every
   object keeps its own memory. SAM 3.1 batches objects 16 at a time, but
   still runs out of memory at 512 objects on a 48 GiB GPU. A training-free
   windowing method tracks 1,024 objects 13–15× faster `[empirical]`.
4. Specialist versus generalist. An off-the-shelf multimodal LLM with no
   segmentation head now matches or beats SAM 3 on reasoning queries and rare
   domains. SAM 3 still wins on pixel-tight boundaries and costs far less per
   image (one paper, arXiv:2610.29409) `[empirical, one study]`.
5. Video numbers need care. The standard J&F metric rewards empty predictions
   when targets are often absent. The public SAM 3.1 code reproduces 44.5
   J&F on MOSEv2, against 62.3 reported `[empirical, one external group plus a
   public issue]`.

## L1 Intuition

Analogy: SAM 1 and SAM 2 are very good scissors. You point at something and
they cut it out, and in video they keep cutting it out frame after frame.
SAM 3 adds a search clerk in front of the scissors. You say "striped cat", the
clerk first decides whether any striped cat is in the picture at all, then
marks each one, and the scissors cut them out. In video, a note-taker keeps
one card per object so each keeps its identity. SAM 3.1 lets one note-taker
handle 16 cards at once.

Where the analogy breaks:

- Clerk, scissors and note-taker share one image encoder, and are trained
  together on the same features. They are not separate tools.
- The clerk knows only the concepts it was trained on, about 4M noun phrases
  from mostly everyday imagery. Words like "roundabout" seen from a satellite,
  or "pneumonia" on an X-ray, fall outside them.
- Many prompts have no single right answer ("large circular shape"). Even
  three human annotators disagree, so "perfect" is not well defined.
- The scissors do not understand what they cut. A click on a tire can mean
  the tire or the whole bike, so SAM returns several candidate masks.

## The seven questions

### 1. Scarce resource

- **Exhaustive mask labels**, especially "every instance of X, including
  none". SAM 3's engine produced:
  - SA-Co/HQ: 5.2M images, 4M unique noun phrases, 52M masks.
  - A synthetic set: 38M phrases, 1.4B masks.
  - Fine-tuned multimodal LLMs serve as "AI verifiers", which doubles
    annotation throughput (arXiv:2511.16719).
- **Video compute per tracked object.** With SAM 3, about 5 concurrent
  objects run near real time on one H200. 64 objects at 30 FPS need 8 H200s.
- **Training compute:** 172k A100 hours plus 86k H200 hours (model card).

### 2. Trade-off

- **Text versus exemplar prompts.** Text is general but brittle out of
  domain. One boxed example is precise but needs a human in the loop. In
  remote sensing, an exemplar lifts DIOR detection from 11.7 to 67.4 mAP
  (arXiv:2607.09583).
- **Per-object versus shared memory.** SAM 3.1's multiplexing costs about 7%
  at one object, wins from two objects up, and is 5.2× faster at 128 objects
  on an H100 (SAM 3 paper, App. H, self-reported). That moves a cost
  frontier, with small accuracy changes in both directions. Windowed
  tracking (SAM1K) shifts it further for dense scenes (arXiv:2612.01656).
- **Specialist versus multimodal LLM.** SAM 3 runs in about 30 ms per image
  with 100+ objects and gives tight masks. LLMSeg needs up to 18 LLM calls
  per image but handles reasoning queries. At IoU 0.90 it scores 16.4 mask
  AP, against SAM 3's 42.5 on LVIS (arXiv:2610.29409). This is a different
  point on the frontier, not a move of it.

### 3. Boundary

No theorem limits these models. The limits are empirical or follow from the
architecture.

- `[empirical]` Annotators set a ceiling. Human cgF1 on SA-Co/Gold is 72.8,
  measured with three annotators per item. SAM 3 reaches about 74% of human
  performance on that split (self-reported).
- `[empirical, broad]` Out-of-domain concepts fail zero-shot. The paper
  cites aircraft types, medical terms and thermal imagery. Evidence:
  - 15.2 AP on RF-100VL's 100 domains.
  - 11.7 mAP text-only on DIOR remote sensing. That still beats OWLv2,
    Grounding DINO, YOLO-World and YOLOE there.
  - Small fine-tuning sets or synthetic data from the engine recover much of
    the loss.
- `[proven, by construction]` In SAM 3, video cost is linear in the number of
  objects `N`, one memory pass each. SAM 3.1 makes it about `⌈N/16⌉` passes,
  still linear. SAM1K's cost is one shared full-frame pass plus a small
  per-object window: linear, but with a much smaller slope.
- `[empirical]` Released SAM 3.1 runs out of memory at 512 objects on a
  48 GiB GPU. SAM 3's tracker does so from 256 (arXiv:2612.01656).
- `[proven]` J&F under low visibility. For an object visible in a fraction
  `τ` of frames, `J&F = τ·p₁·s + (1−τ)·p₀`. Here `p₀` and `p₁` are the true
  negative and true positive rates and `s` is mask quality. An empty
  predictor therefore scores `1 − τ`. On FaVOS-20 it scores 80.0, against
  78.7 for SAM 3 (arXiv:2610.02946).
- `[proven, by construction]` Prompts are limited to short noun phrases with one or two
  attributes. Referring and reasoning queries need an LLM on top.

### 4. Lineage

- **Interactive segmentation** (click to mask) leads to SAM's promptable
  task. SAM 1 (arXiv:2304.02643) trained on 1B+ masks from 11M images.
- **DETR** (Carion et al. 2020, arXiv:2005.12872): set-prediction detection
  with learned queries. SAM 3's detector is a DETR, and the first author is
  the same. Its mask head follows MaskFormer.
- **Open-vocabulary detection** through vision-language encoders (CLIP, OWL,
  GLIP, Grounding DINO). SAM 3 uses Meta's Perception Encoder
  (arXiv:2504.13181) for both image and text.
- **Memory-based video object segmentation** (STM, XMem, Cutie) leads to
  SAM 2's memory bank and SAM 3's tracker. **Data multiplexing networks**
  (Murahari et al. 2022) inspired SAM 3.1's mux and demux steps.
- **Model-in-the-loop labeling**, which is active learning at scale, is the
  real engine of every SAM version.

### 5. Measurement

- **cgF1** counts only predictions with confidence above 0.5. That forces
  calibration, which AP ignores. SA-Co has 207K concepts, over 50× earlier
  benchmarks.
- **What would falsify the claims:** a strong out-of-domain text-only result
  without fine-tuning; a multimodal LLM matching SAM 3's mask AP at IoU 0.9;
  or video results that do not reproduce.
- **Reproducibility.** The SAM1K authors measured 44.5 J&F with the public
  SAM 3.1 code on MOSEv2, against 62.3 reported. A public GitHub issue
  reports a similar value. Treat SAM 3.1's VOS numbers as unconfirmed.
- **Metric choice.** Volumetric J&F (arXiv:2610.02946) removes the
  empty-mask reward. SAM 3 still ranks first under it.

### 6. Adoption

- `facebook/sam3` on Hugging Face has about 25.5M downloads and 100+ demo
  Spaces. `facebook/sam3.1` has about 1.0M downloads. Both checked
  2026-12-07.
- Both are gated and under the SAM License, unlike SAM 2.1's Apache-2.0.
- **Follow-ups within weeks:**
  - Domain ports: medical (MedSAM3), remote sensing (SegEarth-OV3), adapters
    (SAM3-Adapter).
  - Distillation (EfficientSAM3).
  - Tracker fixes: memory selection, RL memory control, SAM1K.
- Meta reports SAM 3.1 on its Model API. That comes from a secondary source
  and is unverified.

### 7. Combination

- **Segmentation as a tool for LLM agents.** SAM 3 Agent lets a multimodal
  LLM propose noun phrases and check the returned masks. With Gemini 2.5 Pro
  it reaches 77.0 gIoU on ReasonSeg val zero-shot. This splits the work:
  the LLM reasons, SAM draws.
- **Vision encoders.** SAM 3 spends about 450M of its 850M parameters on a
  dedicated pretrained Perception Encoder, and its ablations say the
  backbone choice matters. That is the opposite design point from the
  encoder-free question in [vision encoder](vision-encoder.md).
- **Data engines elsewhere** `[speculation]`. SAM 3 + AI verifiers produce
  synthetic labels for a held-out domain, with scaling close to human labels.
  The same loop could label other dense tasks (3D, robotics) without people.

## L2 Mechanism

**Image (detector).**

1. A Perception Encoder backbone embeds the image. A text encoder embeds the
   noun phrase. Optional boxed exemplars (positive or negative) are encoded
   from pooled image features.
2. A fusion encoder conditions image tokens on the prompt tokens.
3. A DETR-style decoder refines a set of object queries. Each query predicts
   a box and a "matches the prompt" score. A MaskFormer-style head turns
   queries into masks, and a semantic head labels every pixel.
4. A separate **presence token** predicts `p(concept in image)`. Each query
   predicts only `p(this is a match | concept present)`, and the final score
   is the product. This decouples "is it here?" (global) from "where?"
   (local). It helps most when training includes hard negatives.

**Video (tracker).**

- Per frame: `propagate` existing masklets with SAM 2's memory attention,
  `detect` new objects with the detector, then `match_and_update`. Temporal
  disambiguation rules handle duplicates, misses and crowded overlaps.
- SAM 3 keeps a memory bank per object, so each object is a separate pass.

**SAM 3.1 Object Multiplex.**

- Objects go into buckets of `M = 16` slots ("mux"). Memory encoding,
  memory attention and mask decoding run once per bucket on a shared spatial
  memory.
- Per-object embeddings keep identities apart. "Demux" maps slot outputs
  back to objects, with three candidate masks per slot.
- It works because objects rarely overlap spatially.

## L3 Math

To fill on request (`/deepen segment-anything L3`). Planned:

- cgF1 = 100 · pmF1 · IL_MCC, and why gating on a 0.5 threshold enforces
  calibration.
- The J&F decomposition `τ·p₁·s + (1−τ)·p₀` and volumetric J&F.
- Cost models: per-object `O(N·F)`, multiplex `O(⌈N/M⌉·F)`, and SAM1K's
  `F + Σ_o c(S_o)` with `c(S) = (S²+K)((m+1)S² + G²) + G²`.

## L4 Sources (reading order)

| # | Source | Why read it | Verified |
|---|---|---|---|
| 1 | Carion et al. 2025, "SAM 3: Segment Anything with Concepts", arXiv:2511.16719 (v2, Mar 2026, App. H = SAM 3.1 Multiplex) | The model, data engine, limits and SAM 3.1 | yes (full text via alphaXiv) |
| 2 | [SAM 3.1 release notes](https://raw.githubusercontent.com/facebookresearch/sam3/main/RELEASE_SAM3p1.md) and [Meta's SAM 3 blog](https://ai.meta.com/blog/segment-anything-model-3/) | Release facts and speed claims | yes (web search summary) |
| 3 | Kirillov et al. 2023, "Segment Anything", arXiv:2304.02643 | The promptable task and SA-1B | yes (metadata) |
| 4 | Ravi et al. 2024, "SAM 2: Segment Anything in Images and Videos", arXiv:2408.00714 | Memory-based video tracking | yes (metadata) |
| 5 | Ying & Ding 2026, "Tracking over a Thousand Objects with Frozen SAM", arXiv:2612.01656 | Object-count scaling, SAM 3.1 out-of-memory and reproduction gap | yes (full text) |
| 6 | Hong et al. 2026, "When Predicting Nothing Beats SAM 3", arXiv:2610.02946 (NeurIPS 2026 D&B) | J&F failure under low visibility | yes (full text) |
| 7 | Hamdi 2026, "LLMSeg: Training-Free Text-Prompted Image Segmentation with B-Splines", arXiv:2610.29409 | Multimodal LLM without a segmentation head versus SAM 3 | yes (full text) |
| 8 | Dabaja & Çelik 2026, "Promptable Concept Segmentation from Above", arXiv:2607.09583 | Out-of-domain text versus exemplar prompts | yes (full text) |
| 9 | Bolya et al. 2025, "Perception Encoder", arXiv:2504.13181 | SAM 3's backbone | yes (metadata) |
| 10 | Carion et al. 2020, "End-to-End Object Detection with Transformers" (DETR), arXiv:2005.12872 | Detector lineage | yes (metadata) |
| 11 | Zeng et al. 2025, "EfficientSAM3", arXiv:2511.15833 | Distillation for edge use | yes (metadata) |

## Open questions

- [ ] Does the released SAM 3.1 code reproduce the reported VOS numbers
  (MOSEv2 62.3 versus 44.5 measured)?
- [ ] Can text-only concept prompts reach exemplar-level accuracy in niche
  domains (remote sensing, medical) without fine-tuning?
- [ ] Will multimodal LLMs close the boundary gap at IoU ≥ 0.9, and at what
  cost per image compared with SAM 3?
- [ ] Can video segmentation keep per-object cost small when objects appear
  mid-video, with a detector in the loop, not only when every object is
  prompted on the first frame?
- [ ] Do rankings on long-video benchmarks (MOSEv2, LVOS) change under
  volumetric J&F?

## Superseded

## Archive

## Log

- 2026-12-07: created. Sources: SAM 3 paper v2 including App. H (SAM 3.1),
  SAM1K, FaVOS, LLMSeg and a remote-sensing evaluation (all read in full via
  alphaXiv); metadata checked with Semantic Scholar; Hugging Face download
  counts. Reported the SAM 3.1 reproduction gap found by SAM1K.
