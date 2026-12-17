# Can SAT be solved in subexponential time, and what breaks if it can?

Status: draft
Last updated: 2026-12-07
Related: [attention efficiency](attention-efficiency.md)

## L0 Headline

Two AI-written preprints, one from OpenAI and one from Anthropic, independently
claim that #k-SAT can be counted in `2^{O(n log log n / √log n)}` time. That
would make the Exponential Time Hypothesis (ETH) and SETH false. The results
are not yet refereed. They are purely asymptotic: neither beats brute force
below astronomically large `n`.

## Core ideas

1. If either proof holds, ETH and SETH are false. Lower bounds that rest only
   on them lose their footing, but bounds via Orthogonal Vectors do not
   `[proven, if the preprints are correct]`.
2. Status as of 2026-12-07: both are unrefereed and model-produced. Each has a
   Lean proof of its main statement. OpenAI's is under examination by a group
   led by Impagliazzo, Paturi and Williams, which says this is not
   certification `[empirical: status report]`.
3. The gain is only a `1/√log n` factor in the exponent, so it has no
   practical use. Crossovers against brute force or the best known algorithms
   start at `n` around `2^{10^9}` or more for general 3-SAT `[proven, for the
   bounds as written]`.
4. Both algorithms escape known barriers in the same way. They rewrite one
   hard sum as a signed sum of many easy sums, and each easy sum is evaluated
   in its own order. Single-contraction-order lower bounds do not apply
   `[interpretation]`.
5. Two labs' models found the same open-problem result in the same week, each
   with a machine-checked statement. That signals a new research mode: AI
   discovery plus formal verification, with human review lagging
   `[empirical, n = 2]`.

## L1 Intuition

Analogy: counting satisfying assignments is like adding up a huge spreadsheet.
It has one row per assignment (`2^n` rows), and each row's value is the
product of the clause checks. Brute force reads every row. The new idea splits
the variables into groups that would be independent except for a few shared
"summary numbers". Fix the summaries, count each group on its own, multiply
the group counts, and then sum over all possible summaries. The cost is about
(number of summary values) × (groups × `2^{group size}`). The whole game is to
keep the summaries short while the groups shrink.

Where the analogy breaks:

- The summaries are not an exact cut. Hard SAT formulas behave like expanders
  with no small separator. The trick works because the sum is rewritten
  algebraically, with interpolation in OpenAI's paper and a signed sum of
  tensor networks in Anthropic's. Many terms cancel. No single term is
  meaningful on its own.
- The saving is tiny. "Subexponential" here means the exponent shrinks by a
  `√log n` factor. Even for an `n` of 10^100, that is a factor of about 18
  before constants, and the constants are enormous (see Boundary).
- It says nothing about typical instances. Practical SAT solvers (CDCL) work
  in a different regime and are unaffected.

## The seven questions

### 1. Scarce resource

Worst-case time on `n` variables, measured by the exponent `c` in `2^{cn}`.
ETH says 3-SAT needs `2^{δn}` for some `δ > 0`. SETH says `c → 1` as clause
width `k` grows. The best results before October 2026 were constant-factor
improvements: deterministic 3-SAT in `O(1.328^n)` and randomized in
`O(1.308^n)`, as cited in Anthropic's paper §1. Space is not the bottleneck:
OpenAI's algorithm runs in polynomial space.

### 2. Trade-off

OpenAI's main-text route trades four quantities against each other: the
polynomial degree `R`, the number of interpolation points `Q`, the number of
integer "measurements" (`≤ 2τn`, coefficients bounded by `D`), and the group
size `2n/r`. The three costs are the inclusion–exclusion terms, the
measurement values `(2D+1)^{2τn}`, and the group enumeration `2^{2n/r}`.
Setting `r ≈ √log n` (up to log log factors) balances them.

Anthropic's route trades the number of signed terms against how cheaply each
term contracts. One recursion level squares the number of nodes and cuts the
exponent per edge bit by a constant factor.

This does not move a practical frontier. It moves the asymptotic one, from
`2^{cn}` to `2^{o(n)}`. That is a qualitative change in theory and none in
practice.

### 3. Boundary

- `[proven, if correct]` OpenAI: a deterministic, polynomial-space algorithm
  counts #k-SAT for fixed `k ≥ 2` in `(n+m)^{O_k(1)} 2^{O_k(n log log n/√log n)}`.
  At bounded clause density (`m ≤ Dn`) it runs in `2^{O(n/√log n)}`. The Lean
  statement (`exact_count_and_sat`) states the weaker main-text bound,
  `2^{A·n (log log n)^2/√log n}`, for one multitape machine with polynomial
  visited space. In the files we read, the proof is in a separate checked
  development. An unverified commenter says the step between machine models
  is informal.
- `[proven, if correct]` Anthropic: one deterministic machine counts k-CNF in
  `2^{O(min{k² n log log n/√log n, km/√log m})}`. Both `MainTheorem` and
  `ETHIsFalse` are checked in Lean 4 over Mathlib's multi-stack Turing
  machine, by three kernels. Two steps are outside Lean: encoding the formula
  and simulating the machine on a word RAM. The authors note that no person
  has yet checked the Lean development.
- `[proven, if correct]` Consequences claimed by OpenAI's paper and
  Anthropic's paper §7:
  - SETH, Gap-ETH, NSETH and #ETH fall too.
  - Many graph problems (Independent Set, Clique, Vertex Cover, Dominating
    Set) get `2^{δn}` algorithms for every `δ > 0`.
  - `E^NP` lacks linear-size circuits, by Williams's algorithms-to-lower-bounds
    connection.
- `[proven]` The Orthogonal Vectors hypothesis is not refuted. Anthropic's
  paper says so explicitly and finds over 800 papers that rely only on ETH or
  SETH. Lower bounds proved via OV keep their footing under OVH. The
  exact-attention bound of Keles et al. reduces from OV (checked). Alman &
  Song reduce from Rubinstein's approximate nearest neighbour hardness, whose
  base hypothesis is still to check. See
  [attention efficiency](attention-efficiency.md).
- `[proven]` This is not P = NP. Polynomial time means `2^{O(log n)}`, and
  `2^{n/√log n}` is nowhere near. Anthropic §1 says the result "does not
  bear on" P vs NP directly.
- `[proven, for the bounds as written]` No practical gain. Anthropic's
  `m`-bound beats `2^n` only for `n > 10^{10,000}` at `m = 5n`, and its
  `n`-bound only for `n > 10^{10^8}` (self-reported, App. D). Majdoddin
  lowers the `m`-bound crossover against the best known algorithms to about
  `2^{420}` clauses at `m = n`. For general 3-SAT he gets about
  `2^{8.6·10^9}` variables (arXiv:2610.41622). For OpenAI, Dias & Lima find
  no certified speed-up unless `log₂(n+m) > 10^9` (arXiv:2611.00517).
- `[proven, within a model]` These crossovers are not a matter of constants.
  In a "rewrite-and-merge" class containing Anthropic's recursion, every grid
  algorithm has exponent at least `1/log₂ K` per edge bit. None can gain for
  general 3-SAT below about `2^{6000}` variables (arXiv:2610.41622, §4).
  Dias & Lima prove `2^{Ω(√n)}` limits on random 3-CNF for OpenAI's
  clause-product scheme. The preprint's sharper routes escape these limits.
- `[proven]` Resolution and proof-complexity lower bounds stand. They bound
  specific proof systems, not algorithms in general.

### 4. Lineage

- **Polynomial method and split-and-list.** Write the count as a polynomial
  and evaluate it cleverly. This is Williams's route to circuit lower bounds
  and his `2^{ωn/3}` algorithm for 2-CSP (2005), which Anthropic's reduction
  to a sum on a small dense graph follows.
- **Interpolation and multiplicity codes.** OpenAI recovers a value from
  Taylor coefficients by Hermite interpolation, as in multiplicity and
  derivative codes.
- **Tensor networks and contraction order.** Counting as contracting a closed
  tensor network. Austrin, Kaski and Kubjas proved a branchwidth lower bound
  for one contraction tree. Anthropic's algorithm escapes it by contracting
  different signed terms in different orders.
- **Rank decompositions and an 1818 identity.** Anthropic's crossing gadget
  starts from the eight-square identity (Degen 1818, Graves 1843; the
  octonions).
- **Sparsification** (Impagliazzo–Paturi–Zane 2001, in a counting-preserving
  form) reduces general formulas to sparse ones. **Expander/Tanner codes**
  supply OpenAI's parity tests.
- **Earlier doubts.** Williams refuted a Merlin–Arthur SETH (2016). In 2019
  he gave ETH a 70% chance of being true and SETH 25% (both cited in
  Anthropic §1.2).

### 5. Measurement

- **Proof correctness** is the one experiment that matters. Falsifiers: a
  gap in the paper; a Lean statement that does not mean ETH is false (the
  definitions must be read by a person); or a broken machine-model step.
  Watch the Impagliazzo–Paturi–Williams group's report for OpenAI's paper,
  and independent reading of Anthropic's `MainResults.lean`.
- **Crossover `n`** measures practical relevance. It is now computed
  explicitly by Majdoddin, Dias & Lima, Szeider (unverified) and Tulsyan
  (unverified). Lowering it below about `2^{100}` would be news. The class
  barrier above says this needs new ideas.
- **Cross-check.** Two independent algorithms with different mechanisms
  reaching the same exponent is evidence that the result is real, though not
  proof `[interpretation]`.

### 6. Adoption

- **Labs.** OpenAI's preprint (17 Oct, revised 25 Oct 2026) is in
  `openai/math`, whose README says unformalized results "could have issues".
  Anthropic's (26 Oct 2026) is in `anthropics/formal-math`, `eth/`.
  Anthropic says its model found the core algorithm on 16 October using
  14M output tokens with no human input (self-reported).
- **Expert reaction.** Fortnow wrote that he had not verified the proof but
  that "it is safe to assume now that the exponential-time hypothesis is
  toast". He also said it will not beat CDCL solvers. Wikipedia notes no
  academic review as of November 2026.
- **Follow-up wave** (verified unless marked):
  - Exact-One Hitting Set in `2^{o(r)}` (arXiv:2611.00994).
  - `NTIME[t] ⊆ DTIME[2^{O(t log log t/√log t)}]` (arXiv:2611.11832).
  - Crossover and limit analyses (arXiv:2611.00517, 2610.41622).
  - Alphaxiv metadata only: Set Cover Conjecture refuted (2612.05587);
    directed Hamiltonicity in `2^{O(n/log^{1/2−δ} n)}` (2612.06420);
    consequences for quantum-advantage arguments (2611.41566).
- **Practice:** none. No solver, compiler or ML system changes.

### 7. Combination

- **AI as mathematician.** This is the clearest case yet of models producing
  an open-problem result together with a machine-checked statement. The
  bottleneck moves to human review of definitions. The Lean files say a
  person must still judge that the statement means what it should.
- **Fine-grained lower bounds used in ML theory.** The attention lower bounds
  in [attention efficiency](attention-efficiency.md) pass through Orthogonal
  Vectors (Keles et al.) or approximate nearest neighbour search (Alman &
  Song), not 3-SAT directly. Keles et al. survive when re-based on OVH. Alman &
  Song likely do too `[interpretation: the base of Rubinstein 2018 is not
  checked]`. Other ML lower bounds stated "under SETH" should be checked the
  same way.
- **Signed network sums as a model of computation.** Majdoddin shows they beat
  every contraction tree on a 4-node tensor network, if ω = 2. This could
  matter for exact tensor-network contraction (physics, probabilistic
  inference) at small sizes `[speculation]`.

## L2 Mechanism

**OpenAI (main text, interpolation route).**

1. Sparsify the formula so each variable occurs in few clauses, preserving
   the count. The count is `Σ_x Π_e Φ_e(x)`, a sum over assignments of a
   product of clause polynomials.
2. Feed each clause a linear form `⟨P_{e,v}(T), X⟩` in place of its raw
   inputs. `P` is a low-degree polynomial in a new variable `T`, and `T = 0`
   gives back the original formula. The count becomes `H(0)` for a
   polynomial `H(T)`.
3. At `T = 1..Q`, the forms satisfy a "design": the variables split into `r`
   groups that interact only through at most `2τn` small integer
   "measurements". Fixing the measurements `y` makes the product factor over
   groups. Each group is enumerated in `2^{2n/r}` and the results are
   multiplied.
4. That gives `H` at a few points, but `H(0)` is needed. Taylor coefficients
   at those points come from inclusion–exclusion over small clause subsets.
   Hermite interpolation then recovers `H(0)`.
5. The parameters `r ≈ √log n`, `Q ≈ log n/log log n` and `R ≈ √log n`
   balance the three costs to `2^{O(n (log log n)^2/√log n)}`. A tensor
   contraction appendix sharpens this to the headline bound. For general
   `k`, parity tests from expander codes discard assignments that violate
   many clauses.

**Anthropic (tensor-network route).**

1. Sparsify. Turn the formula into a sum of products on a complete graph of
   `K` "nodes". Each edge carries a `λ`-bit string of shared variables: a
   closed tensor network.
2. The obstacle is a "crossing", two equality constraints that no cut
   separates cheaply. The eight-square identity rewrites the crossing as a
   signed sum of terms. Each term factors cheaply across either the row cut
   or the column cut.
3. Merge groups of nodes term by term, each term in its own cheap order, and
   recurse. One level squares `K`. The exponent per edge bit falls by a
   constant factor per level, giving `2^{O(km/√log m)}`.

Shared core: rewrite one hard sum as many easy sums, accepting cancellation,
so that no single contraction order has to be cheap.

## L3 Math

To fill on request (`/deepen exponential-time-hypothesis L3`). Planned:

- OpenAI's `(r, τ, D)`-design and why `rank(I − M₀)` controls the number of
  measurements.
- The cost balance that gives `√log n`, and where the log log factors enter.
- The eight-square sign function `σ(p, q)` and why `2[x=v][y=u] = R + C`.
- The `1/log₂ K` per-edge-bit barrier for grid algorithms (Majdoddin §4).

## L4 Sources (reading order)

| # | Source | Why read it | Verified |
|---|---|---|---|
| 1 | Fortnow 2026, [The Exponential-Time Refutation](https://blog.computationalcomplexity.org/2026/10/the-exponential-time-refutation.html) | Expert framing | yes (web) |
| 2 | OpenAI 2026, ["The Exponential Time Hypothesis is False"](https://github.com/openai/math/blob/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf), Lean `ComparatorChallenges/SubexponentialSAT.lean` | Primary source, interpolation route | yes (TeX and Lean read) |
| 3 | Claude (Anthropic) 2026, "A 2^{o(n)} Time Algorithm for 3-SAT", [github.com/anthropics/formal-math/eth](https://github.com/anthropics/formal-math/tree/main/eth) | Primary source, tensor route; Lean appendix E | yes (via alphaXiv) |
| 4 | Majdoddin 2026, "Lowered crossover points of Anthropic's subexponential 3-SAT algorithm", arXiv:2610.41622 | Explicit crossovers and the class barrier | yes (via alphaXiv) |
| 5 | Dias & Lima 2026, "Limits and Constants of OpenAI's Claimed ETH Refutation", arXiv:2611.00517 | Constants and limits for OpenAI's scheme | yes (Asta) |
| 6 | Strassle & Subercaseaux 2026, arXiv:2611.11832 | NTIME simulation consequence | yes (Asta) |
| 7 | Chen, Jiang & Zhu 2026, arXiv:2611.00994 | Exact-One Hitting Set follow-up | yes (Asta) |
| 8 | [Wikipedia: Exponential time hypothesis](https://en.wikipedia.org/wiki/Exponential_time_hypothesis) | Review status (Nov 2026) | yes (web) |
| 9 | Impagliazzo & Paturi 2001, "On the complexity of k-SAT", JCSS 62 | The hypothesis itself | (unverified) |
| 10 | Follow-ups: arXiv:2612.05587 (Set Cover), arXiv:2612.06420 (Hamiltonicity), arXiv:2611.41566 (quantum advantage) | The cascade | (unverified: alphaXiv metadata only) |
| 11 | Szeider 2026, Zenodo doi:10.5281/zenodo.23688832; Tulsyan 2026 crossover note | Independent crossover counts | (unverified: cited in #4) |

## Open questions

- [ ] Does the Impagliazzo–Paturi–Williams group confirm OpenAI's proof, and
  does a person confirm that Anthropic's Lean definitions state ETH
  correctly?
- [ ] Can any algorithm cross over against brute force below about `2^{100}`
  variables? (Grid algorithms in the rewrite-and-merge class cannot below
  about `2^{6000}`.)
- [ ] Does either technique give `2^{n^{1−ε}}`, or is `√log n` a barrier?
  (Majdoddin excludes `2^{n^{1−c}}` for two balanced homogeneous merges.)
- [ ] Does the method touch the Orthogonal Vectors hypothesis, which would
  carry ML lower bounds such as attention with it?
- [ ] Do signed network sums speed up exact tensor-network contraction at
  practical sizes (physics, probabilistic inference)?

## Superseded

## Archive

## Log

- 2026-12-07: created from OpenAI's preprint (TeX and Lean read), Anthropic's
  paper (via alphaXiv), Majdoddin 2610.41622, and Asta-verified follow-ups.
  Checked that the attention lower bounds (Keles et al.; Alman & Song) go
  through OV or approximate nearest neighbour rather than 3-SAT.
