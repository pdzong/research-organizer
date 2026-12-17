# Do separately trained models converge on the same representation of the world?

Status: draft
Last updated: 2026-12-17
Related: [vision encoder](vision-encoder.md) · [JEPAs](jepa.md) ·
[multi-agent communication](multi-agent-communication.md)

## L0 Headline

Only partly, and the training objective matters more than scale. Text and
image models agree on coarse categories, not on fine structure. A 2026 proof
says that JEPAs whose positive pairs are two views of one scene agree up to
a rotation. In its idealized limit the proof is vacuous, but the recipe it
suggests works.

## Core ideas

1. The original evidence for convergence is weaker than its framing. After
   null calibration, global metrics (CKA) stop rising with scale. At fine
   granularity, cross-modal neighbour agreement collapses while unimodal
   agreement holds (arXiv:2602.14486, arXiv:2604.18572) `[empirical]`.
2. For spectral JEPAs, shared positive pairs plus a spectral gap give one
   representation up to rotation. A mismatch of positive pairs bounds the
   misalignment (arXiv:2610.39302, Thm 1–2) `[proven, if injective
   renderings, population optima, spectral gap]`.
3. That premise is hard to meet. If both views render the same world state,
   the pair kernel is the identity, there is no gap, and any whitened function
   is optimal (arXiv:2611.16182). With LeJEPA's Gaussian regularizer, even
   good views can leave nuisance in every optimum (arXiv:2611.12137)
   `[proven]` for the constructions given.
4. The recipe works empirically. Text encoders trained with "good views"
   (other descriptions of the same scene) align with vision far better per
   sample than next-token prediction. The reported gap is 42x, and a 109M
   encoder beats 72B LLMs on the PRH benchmark (arXiv:2610.39302)
   `[empirical]`, one group, self-reported, coarse metric.
5. Next-token prediction can be read as a JEPA with "bad views", a prefix and
   its continuation (arXiv:2610.39302, Prop. 4) `[interpretation]`. The
   algebra is exact; the claim that this explains slow alignment is not
   tested directly.

## L1 Intuition

Analogy: two cartographers who never meet, one working from aerial photos
and one from travellers' letters. Each is told "these two records are of the
same place". If both get the same list of "same place" pairs, they draw the
same map, but one map may be rotated against the other. A single rotation
fixes it. If one of them instead learns from torn halves of a single letter,
their map also records handwriting and paper type. No rotation removes that.

Where the analogy breaks:

- In the proof, "same place" must link *different* states the way
  neighbouring towns are linked. If both records name the exact same point,
  the pair list says nothing about how places relate, and any map fits it.
  The useful signal comes from records that are *lossy*: a caption covers
  many possible photos. The theorem assumes this lossiness away.
- Real maps agree on continents (coarse categories) long before they agree on
  street corners. The measured convergence is mostly continental.
- "One rotation" is a population statement about optimal maps. Trained
  networks only approximate it, and the regularizer used in practice can pick
  a different optimum.

## The seven questions

### 1. Scarce resource

- **Paired cross-modal data.** CLIP-style joint training needs hundreds of
  millions of image–text pairs. Separately trained encoders joined by one
  fitted map need far fewer: 30k Flickr pairs for the captioner in
  arXiv:2610.39302, and about ten for the follow-up's reasoning tasks
  (arXiv:2611.41696).
- **Grouping information.** Good views need to know which texts describe the
  same scene. That signal is a form of weak supervision, and it is scarce
  outside captioned images.
- **Training samples.** Next-token models reach WIT alignment around .15
  only after 15–18T tokens; the good-view JEPA reaches .184 after 116B
  (arXiv:2610.39302) `[empirical]`.

### 2. Trade-off

- Good views exchange modality-specific detail (wording, viewpoint, style)
  for alignment. Theorem 3 in arXiv:2610.39302 makes the cost exact: every
  dimension spent on nuisance raises the best-rotation alignment error
  `[proven]`, gap-free; Li (arXiv:2611.16182) confirms this one survives.
- Alignment and prediction may pull apart. In a constructed four-state task,
  a whitened JEPA aligned better to the scene than next-token prediction but
  had 0.29 nats/token higher linear-readout loss (arXiv:2611.12137)
  `[empirical]`, toy only. Nobody has measured this at scale.

Does the work move the frontier? For *alignment per training sample*, yes,
by about 42x in one comparison `[empirical]`. Li flags that the comparison
uses one checkpoint and repeated data. For overall model capability it picks
a different point: the good-view encoder is not a language model.

### 3. Boundary

- `[proven, if injective renderings, shared positives, spectral gap]`
  Separately trained spectral JEPAs learn the same embedding up to one
  rotation. Different positives give misalignment bounded by kernel mismatch
  divided by the eigengap (Davis–Kahan) (arXiv:2610.39302, Thm 1–2,
  Prop. 1).
- `[proven]` In the idealized same-state limit those premises are empty. The
  pair kernel is the identity, so for `k < |Z|−1` the minimizers form a
  Stiefel manifold, not a rotation orbit. For |Z| = 60 and k = 8 that is a
  436-dimensional set against a 28-dimensional orbit. Two optima can be
  maximally misaligned (arXiv:2611.16182). The proof is short and checks out.
  The authors' own follow-up states the same degeneracy (arXiv:2611.41696,
  App. A.5).
- `[proven]` For LeJEPA's Gaussian (SIGReg / Epps–Pulley) regularizer, which
  all the experiments use, good views plus a gap plus exact whitening still
  admit optima that keep nuisance (arXiv:2611.12137). The original paper
  states that its uniqueness result does not cover SIGReg.
- `[empirical]` Cross-modal agreement is coarse. At a 1M gallery,
  mutual-kNN at k=1 drops about 50x across modalities and at most 2x within
  one. Richer captions stall cross-modal RSA at 51–58% of the vision ceiling
  (arXiv:2604.18572). After null calibration, CKA's scaling trend disappears,
  while mutual-kNN keeps it (arXiv:2602.14486).
- `[interpretation]` Which is stronger: the two critiques of the *measurement* are independent
  and use many models. The good-view results use only the coarse WIT-1024
  metric that both critiques question.

### 4. Lineage

- **Laplacian eigenmaps** (Belkin & Niyogi 2003). A whitened JEPA learns the
  top eigenvectors of the graph its positive pairs draw. HaoChen et al. 2021
  (arXiv:2106.04156) and Balestriero & LeCun 2022 (NeurIPS) proved this for
  SSL. Intuition that transfers: change the graph, change the embedding.
- **Canonical correlation analysis** (Hotelling). Li notes that the
  identifiable object is a CCA subspace, and the rotation is a gauge.
- **Word translation without parallel data** (Conneau et al. 2018,
  arXiv:1710.04087). Embeddings of two languages are related by a rotation
  that can be found without pairs. The PRH is the cross-modal version.
- **Redundancy reduction** (Barlow 1961). Keep what is shared, discard what
  is private to one channel.
- **The PRH itself** (Huh, Cheung, Wang & Isola, ICML 2024,
  arXiv:2405.07987). Its supporting argument was an idealized contrastive
  learner converging to pointwise mutual information.

### 5. Measurement

- **Metric granularity.** WIT-1024 mutual 10-NN (k ≈ n/100) reads coarse
  categories (arXiv:2604.18572). A fair test of the good-view claim reruns it
  on a 1M gallery at k=1–10, and with within-class RSA.
- **Null calibration.** Report calibrated scores (arXiv:2602.14486), since
  raw CKA rises with width and with the number of layers searched.
- **Readout.** In the follow-up, the JEPA leads at its [CLS] token (.188).
  At the token mean used for the LLMs, it ties Qwen2.5-72B (.166 against
  .169) (arXiv:2611.41696, App. D).
- **Distillation.** Most good views at scale are recaptions by LLaVA, which
  sees images through CLIP. Without them, good views reach .060 on WIT
  against .107 (arXiv:2610.39302, Table 7). Comparisons between view types on
  identical texts do not depend on this.
- **What would falsify the recipe:** good-view alignment collapsing to LLM
  levels at fine granularity, or vanishing when no image–text model touched
  the views.

### 6. Adoption

- Very high attention: 694 votes and 72.6k views on alphaXiv within seven
  weeks; secondary coverage found by web search (discuss.pytorch.kr,
  aiweekly.co; not read).
- Code and a live demo are linked from the paper. alphaXiv indexes no
  repository yet.
- Follow-up from the same authors (arXiv:2611.41696, 30 Nov 2026). A
  text-only LLM *imagines* a photo for each Wikipedia sentence and uses that
  as the view. Imagined views beat human co-captions on Flickr (R@1 .309
  against .246). About ten pairs then let a language model answer questions
  about EEG and physics simulations, better than fine-tuned VLMs
  `[empirical]`, self-reported.
- Two critical notes within two weeks (arXiv:2611.16182, arXiv:2611.12137),
  both single-author, unreviewed, and mathematical.
- No production model uses good-view text JEPAs.

### 7. Combination

- **With the [vision encoder](vision-encoder.md) question.** If frozen
  unimodal encoders can be joined by one rotation, a multimodal system need
  not train its encoders jointly. The captioner reaches CIDEr .838 on COCO
  with only a linear map fitted on pairs `[empirical]`. Captioners built on
  jointly trained CLIP report up to .918, and fine-tuned VLMs stay far ahead
  on photos (arXiv:2611.41696).
- **With [JEPAs](jepa.md).** The result turns view design into the main lever
  for any modality. Platonic View Search scores candidate views against a
  frozen anchor encoder (arXiv:2611.41696).
- **With [multi-agent communication](multi-agent-communication.md).**
  Agents whose encoders agree up to rotation could exchange latent vectors
  after fitting one map `[speculation]`.
- Open problem it touches: identifiability. What extra signal (anchors, three
  views, calibrated noise) fixes the rotation and permutation gauges?
  Li gives a ledger (arXiv:2611.16182, Table 2).

## L2 Mechanism

**Setup.** A world has finitely many states `z` with probabilities `p(z)`.
Each modality sees a state through a rendering `x = g_m(z)`: pixels or
tokens. The theorem assumes `g_m` is injective, so each observation pins down
its state. A JEPA for modality `m` trains an encoder `f` on positive pairs
`(g_m(z), g_m(z'))`. The pairs are drawn from a symmetric distribution
`π(z, z')`. The loss pulls positive pairs together (`ℓ`). An anti-collapse
term `Ω` keeps the embedding spread out, for example by whitening it.

**Step 1: renderings only change coordinates.** Because `g_m` is injective,
training `f` on observations is the same problem as training `h = f ∘ g_m`
directly on world states. If two modalities use the same `π`, they solve the
same problem.

**Step 2: the solution is a spectral embedding.** With a squared loss and
whitening, the optimum is the top-`k` non-constant eigenvectors of the
normalized pair kernel `K_π = D^{-1/2} Π D^{-1/2}`. This is Laplacian
eigenmaps on the graph that positive pairs draw between states. If the
`k`-th and `(k+1)`-th eigenvalues differ, the optimum is unique up to a
rotation `Q`. So each modality learns `Q_m h*`, and the modalities differ by
one rotation (Theorem 1).

**Step 3: different pairs, bounded misalignment.** If modalities use
different `π_1`, `π_2`, the Davis–Kahan theorem bounds how far their top
eigenspaces move apart. The bound is about `‖K_1 − K_2‖` divided by the
eigengap (Theorem 2).

```diagram
{"name": "platonic-representation-mechanism",
 "title": "Platonic Representation Theorem: one world, two JEPAs, one rotation",
 "caption": "Steps 1–3: shared positive pairs plus a spectral gap give one embedding up to rotation (arXiv:2610.39302). Click a box in the interactive view for the assumptions and where they fail."}
```

**Step 4: good and bad views.** Add nuisance `ν` (lighting, wording) to the
rendering: `x = g(z, ν)`.

- A *good view* pairs two observations of related states, with independent
  nuisance. Nuisance then has no correlation across the pair, and the
  embedding ignores it.
- A *bad view* corrupts one observation: a crop or a masked span. The
  nuisance survives in both halves. Whenever the nuisance is kept more
  strongly than the world's `k`-th direction, the encoder spends a dimension
  on it, and no rotation can align that dimension with another modality
  (Theorem 3, Prop. 3).

**Step 5: next-token prediction as a bad-view JEPA.** Cross-entropy splits
into a term that pulls a prefix toward its continuation's embedding, and a
log-partition term that acts as anti-collapse. Prefix and continuation come
from one document, so they share its style: a bad view (Prop. 4). The
parameterization differs, so the spectral theorems do not apply directly.

**Where the critiques bite.** Step 2 needs a gap. If good views are two
renderings of the *same* state (`z = z'`), then `Π = diag(p)` and `K_π = I`.
Every eigenvalue is 1, there is no gap, and every whitened function of the
state is optimal (Li, arXiv:2611.16182). The gap, and thus the theorem's
content, only appears when pairs link *different* states. Lossy captions do
that in practice, because one caption fits many scenes, but injectivity rules
it out in the model `[interpretation]`. Separately, the experiments train with
LeJEPA's SIGReg, which matches a whole Gaussian distribution, not only second
moments. Xu (arXiv:2611.12137) shows that this can reward keeping nuisance
even with a gap.

**In practice.** The paper trains BERT-sized text encoders with LeJEPA, where
positives are other captions of the same image. It fits one orthogonal map on
paired examples, or none for mutual-kNN. Alignment is measured against frozen
DINOv2 / DINOv3 / CLIP image encoders.

## L3 Math

Planned outline (fill on `/deepen`):

- Proposition 1: `min L_π = 2 Σ_{i≤k} (1 − μ_i)`, via Ky Fan's maximum
  principle; uniqueness iff `μ_k > μ_{k+1}`.
- Theorem 2: Yu–Wang–Samworth variant of Davis–Kahan,
  `‖V_1 Ô − V_2‖_F ≤ 2^{3/2} min(√k ‖K_1−K_2‖_2, ‖K_1−K_2‖_F) / δ`.
- Theorem 3: `min_Q E‖f_1 − Q f_2‖² ≥ 2k (1 − min_m ρ(f_m))`, with
  scene-explained fraction `ρ(f) = tr(C_f^{1/2}) / k`,
  `C_f = Cov(E[f(X) | Z])`.
- Li's Lemma 1 and Proposition 1: `π = diag(p) ⇒ K_π = I`; an explicit pair
  of optima with best-rotation residual `2k`.
- Proposition 4: cross-entropy = prediction term + log-partition.
- Xu's four-state construction: why Gaussian marginal matching rewards extra
  atoms.

## L4 Sources (reading order)

| # | Source | Why read it | Verified |
|---|---|---|---|
| 1 | Huh, Cheung, Wang & Isola 2024, "The Platonic Representation Hypothesis", ICML, arXiv:2405.07987 | The hypothesis and the WIT-1024 benchmark | yes (metadata) |
| 2 | Balestriero & LeCun 2026, "Proving and Improving the Platonic Representation Hypothesis with JEPAs", arXiv:2610.39302 | The theorem, good versus bad views, 42x and 109M results | yes (full text: theory, results, limitations) |
| 3 | Li 2026, "Same-State Pairs Make One JEPA Proof of the Platonic Representation Hypothesis Vacuous", arXiv:2611.16182 | Why the idealized premise is empty; what survives; gauge ledger | yes (full text) |
| 4 | Xu 2026, "Good Views Are Not Enough: Global Counterexamples for Gaussian-Regularized JEPAs", arXiv:2611.12137 | SIGReg can force nuisance into every optimum | yes (full text) |
| 5 | Gröger, Wen & Brbić 2026, "Revisiting the Platonic Representation Hypothesis: An Aristotelian View", ICML 2026, arXiv:2602.14486 | Width and depth confounders; only local agreement survives calibration | yes (full text) |
| 6 | Koepke, Zverev, Ginosar & Efros 2026, "Back into Plato's Cave", arXiv:2604.18572 | Mutual-kNN at k=10 on 1,024 samples reads coarse structure; trend saturates | yes (full text) |
| 7 | Balestriero & LeCun 2026, "Platonic Reasoning", arXiv:2611.41696 | LLM-imagined views; 10-pair reasoning on EEG and simulations; readout caveat | yes (full text, selected sections) |
| 8 | HaoChen, Wei, Gaidon & Ma 2021, "Provable Guarantees for Self-Supervised Deep Learning with Spectral Contrastive Loss", arXiv:2106.04156 | SSL as spectral embedding of the positive-pair graph | yes (metadata) |
| 9 | Balestriero & LeCun 2022, "Contrastive and Non-Contrastive Self-Supervised Learning Recover Global and Local Spectral Embedding Methods", NeurIPS | Same, for VICReg and Barlow Twins | yes (metadata) |
| 10 | Balestriero & LeCun 2025, "LeJEPA", arXiv:2511.08544 | The SIGReg recipe all experiments use | yes (metadata) |
| 11 | Conneau et al. 2018, "Word Translation Without Parallel Data", ICLR, arXiv:1710.04087 | Rotation alignment without pairs, the cross-lingual ancestor | yes (metadata) |
| 12 | Jha, Zhang, Shmatikov & Morris 2025, "Harnessing the Universal Geometry of Embeddings", NeurIPS, arXiv:2505.12540 | Translating between text-embedding spaces without pairs | yes (metadata) |
| 13 | Ziyin & Chuang 2025, "Proof of a perfect platonic representation hypothesis", arXiv:2507.01098 | Earlier proof, for embedded deep linear networks | yes (metadata) |
| 14 | Doshi et al. 2026, "A theory of platonic representations in language models", arXiv:2610.07168 | Theory for shared representations across languages inside LLMs | yes (metadata) |

## Open questions

- [ ] Does the good-view advantage survive fine-grained and calibrated
      metrics: a 1M gallery at k=1–10, within-class RSA, null-calibrated
      scores?
- [ ] Is there a non-vacuous identifiability theorem for lossy
      (non-injective) renderings, where good views link different states?
- [ ] In real SIGReg-trained JEPAs, how much nuisance do good-view encoders
      keep (measured scene-explained fraction), and does it match Xu's
      mechanism?
- [ ] At scale, does good-view training cost language-modelling or reasoning
      quality? Is there an alignment–prediction trade-off?
- [ ] Do imagined views work when no model in the pipeline was trained on
      image–text data? (Recaptions came from LLaVA; the imagining LLM read
      web text that describes images.)
- [ ] Independent replication of the 42x sample-efficiency gap with
      deduplicated data and several checkpoints.
- [ ] Does good-view alignment keep rising with text-encoder size beyond
      335M, or saturate as LLM alignment does?
- [ ] Can a good-view term be added to next-token pretraining to get both
      alignment and generation?

## Superseded

## Archive

## Log

- 2026-12-17: created from arXiv:2610.39302 via `/investigate`. The main
  paper was read in full for theory, results and limitations. Two critique
  notes (2611.16182, 2611.12137) and two measurement critiques (2602.14486,
  2604.18572) were read in full. The same-author follow-up (2611.41696) was
  read in selected sections. Metadata for 14 sources checked with Semantic
  Scholar (Asta) and alphaXiv. No `(unverified)` items carried over; new
  card.
- 2026-12-17: added the L2 mechanism diagram
  (`diagrams/platonic-representation-mechanism`), restating Steps 1–3 and
  the critiques already in the card; screenshot checked.
