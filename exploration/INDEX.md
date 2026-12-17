# Index

## Cards

| Card | Status | One line |
|---|---|---|
| [How far can attention be cut without losing quality?](cards/attention-efficiency.md) | draft | Cheap layers trade exact recall for cost; hybrids keep a few exact-access layers. |
| [What limits associative memory capacity?](cards/associative-memory.md) | draft | One fixed matrix holds about as many clean associations as its dimension; exact recall needs memory that grows with what is stored. |
| [State space models and control theory](cards/state-space-models.md) | stub | Fixed-state sequence models inherited from linear systems; diagonal ones track only commutative structure. |
| [Learning at test time](cards/test-time-training.md) | stub | Recurrent state as a small model trained online. |
| [Does a multimodal model need a separate, pretrained vision encoder?](cards/vision-encoder.md) | draft | Pretrained prior optional, dedicated vision parameters essential, and they can sit in the first backbone layers. |
| [What do promptable segmentation models like SAM 3 buy, and where do they stop?](cards/segment-anything.md) | draft | Concept prompts plus a data engine roughly double accuracy over earlier systems; limits are out-of-domain concepts, long queries, and video cost per tracked object (SAM 3.1 batches 16; SAM1K windows reach 1,024). |
| [When should parameters be reserved for some tokens?](cards/mixture-of-experts.md) | stub | Mixture of experts and modality-specific parameters. |
| [Do LLM agents reason better together, and does latent talk help?](cards/multi-agent-communication.md) | draft | Voting explains most debate gains (pooled: about 4 points below matched baselines); latent beliefs cut tokens but do not yet beat text debate. |
| [Can a model reason in continuous vectors instead of words?](cards/latent-reasoning.md) | draft | Continuous thoughts can search in parallel in theory, but pretrained models collapse them to one path: pretraining reads inputs as single tokens, the feedback loop amplifies the leader, and answer-only training rewards shortcuts. Models built for it from scratch (BDH-CQ) do use their latent steps. |
| [Can in-context latent reasoners like BDH-CQ scale to frontier models?](cards/latent-reasoning-scaling.md) | draft | Not shown: the 1B–600B claim has no data. Looping adds reasoning per parameter but no knowledge, and grafted latent chains trail written ones above 1B. |
| [What do looped (recurrent-depth) transformers buy?](cards/looped-transformers.md) | draft | Depth without parameters, not without compute: at matched FLOPs plain loops trade memorization for reasoning. Looped MoE now wins at matched budgets, but the best-controlled study traces the gain to shape, residual scale and optimizer, not weight reuse. Running past trained depth collapses knowledge. |
| [Can SAT be solved in subexponential time, and what breaks if it can?](cards/exponential-time-hypothesis.md) | draft | Two unrefereed AI-written preprints (OpenAI, Anthropic) claim #k-SAT in `2^{O(n log log n/√log n)}`, refuting ETH and SETH. Purely asymptotic: no gain below astronomically large `n`. OV-based lower bounds, including attention's, are untouched. |
| [Do separately trained models converge on the same representation of the world?](cards/platonic-representation.md) | draft | Only coarsely: calibrated and dense-gallery tests find shared categories, not fine structure. A JEPA proof gives one-rotation agreement under shared positives and a spectral gap, but its same-state limit is vacuous; the good-view recipe still aligns text with vision 42x more sample-efficiently than next-token prediction (one group). |
| [What do joint-embedding predictive architectures (JEPAs) learn?](cards/jepa.md) | stub | The spectral embedding of the graph their positive pairs draw; view design decides what is kept. |

## Open questions (collected from cards)

The `/radar` skill checks new papers against this list.

- [attention-efficiency] Scaling law for the minimum fraction of exact-access
  layers versus task recall demand. (FlashMorph2 searches per model; no law.)
- [attention-efficiency] At 1M tokens, is recall in no-full-attention models
  carried by sparse attention or by fixed-state layers?
- [attention-efficiency] Any sub-linear-memory architecture that beats the
  Based recall-throughput frontier? (Bilateral log-linear: more recall at
  about 2x state; State Space Attention at matched bytes ties GDN on MQAR,
  loses on RULER.)
- [attention-efficiency] Failure modes of sparse attention selectors. Partly
  answered: block pooling misranks needles in a few heads.
- [attention-efficiency] Do token-level selectors (DeepSeek Sparse Attention)
  have their own blind spots on harder multi-key tasks?
- [attention-efficiency] Does bf16 round-to-nearest recurrent state also hurt
  associative recall? (Sharpened: GDN-2 overflow comes from non-normal
  dynamics; recall itself untested.)
- [attention-efficiency] Does recall-oriented training (repetition plus
  long-context loss) close the recall gap in hybrids, and change how many
  exact-access layers they need?
- [attention-efficiency] Do test-time-training layers change the capacity
  picture?
- [associative-memory] With correlated keys, does delta-rule writing beat
  Hebbian capacity at matched state? (Random keys: both about `S/32`.)
- [associative-memory] At matched state bytes, does a recursive-least-squares
  write beat the delta rule on MQAR capacity? Does KRA's gain vanish at
  matched state, as most of Toaster's does?
- [associative-memory] Does a zero-temperature or adaptive-β read help
  associative recall in language models, or only on exact algorithmic tasks?
- [associative-memory] Do sparse-addressed memories (SDM, FwPKM) beat dense
  matrix state at equal state bytes, not only equal FLOPs?
- [associative-memory] In hybrids where KV layers carry recall, how small can
  the recurrent state get?
- [state-space-models] Useful control-theory analogues for SSM training or
  capacity. (Partly answered: Hankel singular values, for time-invariant
  filters only.)
- [state-space-models] Where do delta-rule (Householder-like) transitions sit
  in the group-tracking picture?
- [test-time-training] Recall capacity per byte of state for MLP versus matrix
  state. (Perplexity: Toaster keeps a small edge at matched state; recall
  untested.)
- [test-time-training] Why are production recurrent states low-rank: unused
  capacity or no need for more?
- [vision-encoder] Does the ~3x encoder-free penalty hold at native
  resolution, on text-rich data, and beyond 6.4B parameters?
- [vision-encoder] Under one compute accounting, do Chen et al.'s extrapolated
  crossover and Brown–Hoang's constant gap still disagree?
- [vision-encoder] On downstream VQA, does modality-aware vision capacity beat
  modality-agnostic MoE routing? (Learned vision experts are dispensable at
  inference; no training comparison.)
- [vision-encoder] How small can dedicated vision capacity be before VQA drops?
- [vision-encoder] Do encoders pretrained on much more data (SigLIP 2, DINOv3)
  beat a scratch encoder at matched lifetime compute? (V-JEPA-LM: the kind of
  prior matters too.)
- [mixture-of-experts] Do learned routers match hand-reserved vision
  parameters on downstream VQA? (Lesions: learned vision experts are
  dispensable at inference.)
- [multi-agent-communication] Does Stream of Belief beat an `N × K`-sample
  self-consistency vote at equal total compute? (Text methods trail such
  baselines by about 4 points on average.)
- [multi-agent-communication] Does any debate protocol clear the `a/(1−a)`
  selectivity bar in each round?
- [multi-agent-communication] Under a message-replacement audit, how much of
  the gain comes from example-specific belief content? (Answered for
  hidden-state exchange: LatentMAS messages do no better than zero vectors.
  Open for soft-token exchange such as SoB.)
- [multi-agent-communication] Can soft-token exchange or a trained latent
  bridge beat the same scaffold with zero vectors in place of its messages?
- [multi-agent-communication] Can latent belief exchange work across model
  families without a trained bridge?
- [multi-agent-communication] Does latent exchange avoid the interaction tax
  (diversity collapse) better than text? (Text baseline: groups lose 70–86%
  of opinion variance, against 44% alone.)
- [latent-reasoning] In a pretrained model of 1B+ parameters, does a latent
  chain beat a text chain at matched decode steps on a search-heavy task, and
  does deleting it hurt? (No source shows both yet.)
- [latent-reasoning] Does hidden-state feedback that helps pretraining also
  give Coconut-style reasoning gains, and avoid superposition collapse?
  (Partly: a retrofitted carried state helps at 4B and deleting it hurts, at
  2.9x training compute.)
- [latent-reasoning] Can a context-conditioned corrector (at least `K − 1`
  degrees of freedom) keep a `K`-way blend alive in a pretrained model, and
  does it help on search?
- [latent-reasoning] A lower bound that strictly separates discrete from
  continuous chains of thought on graph reachability?
- [latent-reasoning] Does superposition capacity per thought scale with
  width like associative memory (about `d` items)?
- [latent-reasoning] Do latent slots raise the 3–7-step latent planning depth
  ceiling? (Step supervision alone reaches about one step per layer.)
- [latent-reasoning] Can probes read latent chains well enough to keep
  chain-of-thought monitoring viable? (A text-only monitor misses a hidden
  objective computed in the forward pass.)
- [latent-reasoning] Can a hidden-state probe, not trained with the model,
  catch a hidden objective that complete latent reasoning hides from text?
- [latent-reasoning] Does BDH-CQ-style in-context latent reasoning carry to
  language or math, and beat a same-size model that writes its reasoning out
  at matched compute?
- [latent-reasoning-scaling] Will Pathway publish loss and latent-effort
  curves for BDH or BDH-CQ at 1B and above, against a matched transformer?
- [latent-reasoning-scaling] Can BDH-CQ's memory learn tasks from textual
  demonstrations?
- [latent-reasoning-scaling] At matched FLOPs on math or code, does a
  BDH-style latent reasoner beat a same-size transformer writing its chain?
- [latent-reasoning-scaling] How much context can a BDH-CQ memory hold
  before recall fails (MQAR-style)?
- [latent-reasoning-scaling] Does step-grounded latent training (LOTUS) keep
  parity with written chains above 3B?
- [latent-reasoning-scaling] Does looping stay neutral for knowledge and
  positive for reasoning at 7B and above?
- [looped-transformers] Does the iso-FLOP split (worse memorization,
  better reasoning) hold at 7B+ and on standard math and code benchmarks?
  (At matched total parameters, looped MoE up to 69B gains on knowledge.)
- [looped-transformers] What explains matched-compute looping wins: residual
  design, less sharing or shorter training? (Partly: LoopTitan traces them to
  shape, residual scale and optimizer, below 1e20 FLOPs.)
- [looped-transformers] At matched inference FLOPs, does a looped model beat
  a written chain of thought on math or code? (LoopRes: first, figure-level
  evidence for looping at 1.7B–8B.)
- [looped-transformers] Does learned halting fix collapse past trained depth
  as well as step-size control, and does step control hold far beyond its
  training range?
- [looped-transformers] Do needed loop counts on state tracking grow like
  `log n`, as depth theory predicts?
- [looped-transformers] Do late-entry and early-exit speedups keep accuracy
  on harder benchmarks at 7B+?
- [looped-transformers] Does Meituan's looped-MoE gain survive a same-shape
  non-revisit control and the Muon optimizer at 50B+ total parameters?
- [exponential-time-hypothesis] Does the Impagliazzo–Paturi–Williams group
  confirm OpenAI's proof, and does a person confirm that Anthropic's Lean
  definitions state ETH correctly?
- [exponential-time-hypothesis] Can any algorithm cross over against brute
  force below about `2^{100}` variables? (Grid rewrite-and-merge algorithms
  cannot below about `2^{6000}`.)
- [exponential-time-hypothesis] Does either technique give `2^{n^{1−ε}}`, or
  is `√log n` a barrier?
- [exponential-time-hypothesis] Does the method touch the Orthogonal Vectors
  hypothesis, which would carry attention lower bounds with it?
- [exponential-time-hypothesis] Do signed network sums speed up exact
  tensor-network contraction at practical sizes?
- [segment-anything] Does the released SAM 3.1 code reproduce the reported
  VOS numbers (MOSEv2 62.3 versus 44.5 measured)?
- [segment-anything] Can text-only concept prompts reach exemplar-level
  accuracy in niche domains without fine-tuning?
- [segment-anything] Will multimodal LLMs close the boundary gap at
  IoU ≥ 0.9, and at what cost per image?
- [segment-anything] Can video segmentation stay sublinear in per-object cost
  with objects appearing mid-video?
- [segment-anything] Do long-video rankings change under volumetric J&F?
- [platonic-representation] Does the good-view advantage survive
  fine-grained and calibrated metrics (1M gallery at k=1–10, within-class
  RSA, null calibration)?
- [platonic-representation] A non-vacuous identifiability theorem for lossy
  (non-injective) renderings, where good views link different states?
- [platonic-representation] How much nuisance do real SIGReg-trained
  good-view encoders keep, and does it match Xu's mechanism?
- [platonic-representation] At scale, does good-view training cost
  language-modelling or reasoning quality?
- [platonic-representation] Do imagined views work when no model in the
  pipeline was trained on image–text data?
- [platonic-representation] Independent replication of the 42x
  sample-efficiency gap with deduplicated data and several checkpoints.
- [platonic-representation] Does good-view alignment keep rising with
  text-encoder size beyond 335M, or saturate as LLM alignment does?
- [platonic-representation] Can a good-view term be added to next-token
  pretraining to get both alignment and generation?
- [jepa] Which view families (crops, masks, other observations, generated
  rewrites) give the best features for which downstream tasks?

## Radar reports

- [2026-W47](radar/2026-W47.md): sparse-attention selectors fail in a few
  pooled heads (fixable); proofs that diagonal SSMs track only commutative
  structure; bilateral log-linear attention boosts recall at about 2x state.
  Update 20 Nov: least-squares and MLP-state memory writes win only with a
  bigger state; multi-agent systems trail matched baselines by about 4
  points; zero-temperature attention keeps retrieval exact as item counts
  grow.
- [2026-W48](radar/2026-W48.md): a wave of looped-transformer papers; looped
  MoE wins at matched budgets, but the best-controlled study traces the gain
  to shape, residual scale and optimizer, not weight reuse. Linear attention
  and DeltaNet hold about `S/32` random-key pairs; zero-vector messages match
  real ones in training-free latent multi-agent exchange.

## Conferences

Filtered guides, not summaries: at most 40 tagged papers each, plus the
invited talks and reception sources. Built with `/conference`.

- [NeurIPS 2026](conferences/neurips-2026.md) (Sydney, Paris, Atlanta;
  Dec 6–13): 40 papers, 13 talks. Touches 9 cards: looped transformers
  (3 papers), latent reasoning (2), state space models (2), and one each for
  attention efficiency, associative memory, mixture of experts, multi-agent
  communication, test-time training and vision encoder.
