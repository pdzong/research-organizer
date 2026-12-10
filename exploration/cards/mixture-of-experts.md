# When should parameters be reserved for some tokens and not others?

Status: stub
Last updated: 2026-11-30
Related: [vision encoder](vision-encoder.md) ·
[attention efficiency](attention-efficiency.md)

## L0 Headline

Mixture-of-experts layers give each token only some of the model's parameters,
chosen by a router or fixed by token type such as modality. This trades total
parameters for compute per token. In multimodal models it is also a way to
give image tokens dedicated capacity inside a shared model.

## Seed notes (to expand with `/investigate mixture-of-experts`)

- Fixed routing by modality:
  - VLMo's mixture-of-modality-experts shares attention and gives each
    modality its own feed-forward expert (Bao et al. 2021,
    arXiv:2111.02358).
  - BEiT-3 calls this a multiway Transformer (Wang et al. 2022,
    arXiv:2208.10442).
  - Mixture-of-Transformers separates all non-embedding parameters by
    modality (Liang et al. 2024, arXiv:2411.04996).
- `[empirical]` Vision-only parameters in the first 8 layers of a dense
  backbone match a separate vision encoder on VQA. Spreading the same
  parameters over all tokens does worse (Brown, Hoang et al. 2026,
  arXiv:2611.17334). See [vision encoder](vision-encoder.md).
- `[empirical]` In native multimodal models trained from scratch, sparse MoE
  beats dense at equal active parameters. Modality-agnostic routing beats
  modality-aware routing on loss (Shukor et al. 2025, arXiv:2504.07951;
  numbers from alphaXiv's summary, check the PDF).
- `[empirical]` In encoder-free MoE models, routing for visual tokens is more
  concentrated than for text, consistent with visual experts forming (Chen et
  al. 2026, arXiv:2609.35457; from alphaXiv's summary).
- `[empirical]` But those learned vision experts are not needed. In
  Qwen3-VL-30B-A3B, Kimi-VL-A3B and Gemma-4-26B-A4B, removing every
  "vision-exclusive" expert (727, 144 and 123) costs at most about 1 point
  on average, less than a size-matched random set (2.4 on Qwen3-VL).
  Silencing all experts at image positions costs 2–3 points on Qwen3-VL and
  Kimi-VL but 25.5 on Gemma-4; at text positions it costs 37–45. TextVQA is
  the one probe hurt at image positions in every model. Removing Kimi-VL's
  load-balancing bias shrinks its vision-exclusive set from 144 to 53 with
  no change in behaviour (Ge, Li, Geng & Qiu 2026, arXiv:2611.31576).
  `[interpretation]` Much of the visible modality specialisation is a
  load-balancing artifact.
- Experts versus depth: LoopTitan finds that, at matched stored parameters
  and compute, revisiting layers in an MoE buys nothing beyond trading
  experts for depth; one extra visit gains more than doubling the experts
  (Tian et al. 2026, arXiv:2611.34821) `[empirical, below 1e20 FLOPs]`. A
  Meituan looped MoE reinvests the shared parameters as more experts per
  layer and wins at 51B and 69B total parameters (Bai et al. 2026,
  arXiv:2611.34276) `[empirical, self-reported, single runs]`. See
  [looped transformers](looped-transformers.md).

## Open questions

- [ ] Do learned routers discover modality specialisation that matches
      hand-reserved vision parameters on downstream VQA, or does reservation
      still win? (2026-W48: learned vision experts are dispensable at
      inference, arXiv:2611.31576; a training comparison is still missing.)

## Log

- 2026-11-18: stub created from the vision-encoder card.
- 2026-11-30: added the expert-lesion study (2611.31576) and the looped-MoE
  expert-versus-depth results (2611.34821, 2611.34276) from the
  [2026-W48 radar](../radar/2026-W48.md).
