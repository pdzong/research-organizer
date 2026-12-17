# NeurIPS 2026

Conference: NeurIPS
Year: 2026
Dates: 2026-12-06 to 2026-12-13
Sites: Sydney (main, Dec 6–12); Paris (Dec 9–13); Atlanta (Dec 9–13)
Status: complete
Last updated: 2026-12-14

## At a glance

- **Main track:** 30,709 valid submissions (+42% on 2025), 7,899 accepted
  (25.7%): 112 orals, 292 spotlights, 7,495 posters.
  ([main-track review post](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-main-track-review-process/))
- **Evaluations & Datasets track** (renamed from Datasets & Benchmarks):
  3,757 submissions, 970 accepted (25.8%), 15 orals.
  ([E&D post](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-evaluations-datasets-track/))
- **Position track:** 1,070 submissions, 137 accepted in the official
  export (5 orals). ([position post](https://blog.neurips.cc/2026/12/04/reflections-on-the-neurips-2026-position-paper-track/))
- **Three sites:** Sydney hosted 48 of 102 workshops; Paris 28, Atlanta 26.
  Invited talks: 6 in Sydney, 4 in Paris, 3 in Atlanta.
  ([dates](https://neurips.cc/Conferences/2026/Dates))
- **Review integrity:** a hidden prompt in every PDF caught 197 reviewers and
  35 area chairs pasting papers into LLMs; 550 of their own submissions were
  desk-rejected (185 would have been accepted). Papers with two or more
  hallucinated citations were rejected. (main-track post)
- **AI-written submissions:** in the E&D track a detector (Pangram) flagged
  31.2% of submissions as at least 80% AI-written, up from 0.8% in 2025;
  single-author submissions rose from 1% to 7.5%. (E&D post)
- **Recordings:** talk pages embed SlidesLive but ask visitors to log in and
  register, so recordings appear to be for registered attendees only.

## How this list was filtered

At most 40 papers, ranked in the viewer by how many independent signals
point at them (award or prize 5, oral 3, spotlight 2, attention 2, each
independent echo 1 up to 3,
touches a vault card 1). The line under each item is the paper's own claim,
quoted from its abstract (award quotes from the neurips.cc pages); it is not
a summary or a verdict.

| Signal | Tag | Meaning |
|---|---|---|
| Recognized | `best-paper`, `runner-up`, `test-of-time`, `prize`, `oral`, `spotlight` | Chosen by the conference. |
| Attention | `alphaxiv-top100`, `alphaxiv-likes`, `hf-upvotes`, `x-likes` | alphaXiv's Top 100 of 2026, counts on alphaXiv's NeurIPS page (unlabelled there; probably likes), Hugging Face upvotes (2026-12-14), X likes (collected about 2026-12-01). |
| Echo | `echo:N` | Named by N independent recaps: Latent Space, TechTimes, dev.to, AI connections, proflead. Vendor posts and low-quality aggregators do not count. |
| Vault | `Cards:` | Bears on an open question or claim in a vault card. |
| Talk | `invited` | An official invited talk; listed separately. |

Known gaps: OpenReview blocked automated reads, so no review scores; no
reception was found for Paris or Atlanta, or for any invited talk; most
independent blogs had not posted a recap by 2026-12-14.

## Picks

### Nemotron-Cascade: Scaling Cascaded Reinforcement Learning for General-Purpose Reasoning Models
- Kind: paper
- Link: arXiv:2512.13607 | https://neurips.cc/virtual/2026/oral/155023
- Authors: B. Wang … W. Ping (NVIDIA); Sydney
- Claim: "Our 14B model, after RL, outperforms its SFT teacher, DeepSeek-R1-0528, on LiveCodeBench v5/v6/Pro and achieves silver-medal performance in the 2025 International Olympiad in Informatics (IOI)."
- Signals: best-paper, oral, hf-upvotes:40, echo:4
- Topics: post-training, reasoning
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Geometry-Aware Similarity Metrics for Neural Representations on Riemannian and Statistical Manifolds
- Kind: paper
- Link: arXiv:2603.28764 | https://neurips.cc/virtual/2026/oral/150841
- Authors: N. A. Cayco-Gajic, A. Pellegrino; Sydney
- Claim: "Here, we introduce metric similarity analysis (MSA), a novel method which leverages tools from Riemannian geometry to compare the intrinsic geometry of neural representations under the manifold hypothesis."
- Signals: best-paper, oral, echo:1
- Topics: interpretability, theory
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Scale-Sensitive Shattering: Learnability and Evaluability at Optimal Scale
- Kind: paper
- Link: arXiv:2605.13684 | https://neurips.cc/virtual/2026/oral/149341
- Authors: S. Aiyer … T. Waknine; Paris
- Claim: "This resolves a question by Anthony and Bartlett (Cambridge Univ. Press ’99) on the precise scales governing learnability, refuting a conjecture attributed there to Phil Long that a multiplicative 2-factor gap is unavoidable"
- Signals: best-paper, oral, echo:1
- Topics: theory
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Targeted Review for AI-Assisted Biodiversity Surveys: Active Continuous-Score Occupancy Modeling
- Kind: paper
- Link: arXiv:2609.25657 | https://neurips.cc/virtual/2026/oral/181156
- Authors: T. Haucke … S. Beery; Atlanta
- Claim: "Across camera-trap and bioacoustic datasets, our method recovers ecological conclusions close to those obtained from fully human-labeled data, while requiring substantially fewer expert reviews than non-targeted review policies."
- Signals: best-paper, oral, echo:1
- Topics: ai-for-science, data
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### MOVEBENCH: A Benchmark for Global-Scale Wildlife Movement Forecasting
- Kind: paper
- Link: arXiv:2609.15780 | https://neurips.cc/virtual/2026/oral/139750
- Authors: J. Kay … S. Beery (31 authors); E&D track, Atlanta
- Claim: "existing predictive methods generalize better to future timepoints than to unseen individuals, (2) deep learning approaches do not consistently outperform simpler baselines"
- Signals: best-paper, oral, echo:1
- Topics: ai-for-science, evaluation
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Prediction Under Imperfect Compression: A Theory of Approximate MDL
- Kind: paper
- Link: arXiv:2606.04834 | https://neurips.cc/virtual/2026/oral/150364
- Authors: Q. Li … G. Yang; Sydney
- Claim: "Our work characterizes when approximate MDL retains this finite-error guarantee, revealing a sharp distinction between additive and multiplicative approximations."
- Signals: runner-up, oral, echo:1
- Topics: theory
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Uniform-in-Time Weak Propagation of Chaos in Shallow Neural Networks
- Kind: paper
- Link: arXiv:2605.22010 | https://neurips.cc/virtual/2026/oral/154795
- Authors: M. Glasgow, J. Bruna; Atlanta
- Claim: "A key implication of our result is that whenever the convergence rate of the mean-field, population-loss dynamics is faster than 1/t², we can attain a loss of ε with only poly(d/ε) neurons, training samples, and GD steps."
- Signals: runner-up, oral, echo:1
- Topics: theory, optimization
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14; formulas in the quote typeset from LaTeX)

### Are Evaluation Outcomes Artifacts of Design Choices? Evidence from 1,134 Counterfactual Resume Screening Studies
- Kind: paper
- Link: arXiv:2612.15599 | https://neurips.cc/virtual/2026/oral/138977
- Authors: N. Meister … S. Barocas; E&D track, Sydney
- Claim: "We find that results are remarkably fragile: a different design choice flips the conclusion of the reproduced evaluations as much as 26% of the time."
- Signals: runner-up, oral, echo:2
- Topics: evaluation, society
- Cards: none
- Verified: yes (official page); the arXiv version has another subtitle ("Lessons from Audit Studies of Generative AI Resume Screening") with the same first and last author

### HABIT: Human-Aware Behavior and Interaction Training Dataset for Robot Manipulation
- Kind: paper
- Link: arXiv:2606.31682 | https://neurips.cc/virtual/2026/oral/139829
- Authors: J. Song … K. Lee; E&D track, Sydney
- Claim: "Our experiments show that training on human-present data elicits human-aware behaviors that robot-only data fails to produce"
- Signals: runner-up, oral, echo:1
- Topics: robotics, data
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Equality of Opportunity in Supervised Learning (NeurIPS 2016)
- Kind: paper
- Link: arXiv:1610.02413 | https://neurips.cc/virtual/2026/test-of-time/180658
- Authors: M. Hardt, E. Price, N. Srebro
- Claim: "We propose a criterion for discrimination against a specified sensitive attribute in supervised learning,"
- Signals: test-of-time, echo:1
- Topics: society
- Cards: none
- Verified: yes (Semantic Scholar, 2026-12-14)

### Overcoming catastrophic forgetting in neural networks (PNAS 2017)
- Kind: paper
- Link: arXiv:1612.00796 | https://neurips.cc/virtual/2026/award/180677
- Authors: J. Kirkpatrick … R. Hadsell (DeepMind); Sejnowski-Hinton Prize
- Claim: "Our approach remembers old tasks by selectively slowing down learning on the weights important for those tasks."
- Signals: prize, echo:1
- Topics: continual-learning
- Cards: none
- Verified: yes (Semantic Scholar, 2026-12-14)

### Generative Modeling via Drifting
- Kind: paper
- Link: arXiv:2602.04770 | https://neurips.cc/virtual/2026/oral/154241
- Authors: M. Deng … K. He; Atlanta
- Claim: "In experiments, our one-step generator achieves state-of-the-art one-step results on ImageNet 256x256, with FID 1.54 in latent space and 1.61 in pixel space."
- Signals: oral, alphaxiv-top100, alphaxiv-likes:677, x-likes:1277, hf-upvotes:10, echo:1
- Topics: generative
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### The Dead Salmons of AI Interpretability
- Kind: paper
- Link: arXiv:2512.18792 | https://neurips.cc/virtual/2026/oral/176361
- Authors: M. Méloux … M. Peyrard; position track, Paris
- Claim: "feature attribution, probing, sparse auto-encoding, and even causal analyses can produce plausible-looking explanations for randomly initialized neural networks."
- Signals: oral, alphaxiv-top100, x-likes:4942, echo:1
- Topics: interpretability, evaluation
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Neural Chameleons: Language Models Can Learn to Hide Their Thoughts from Unseen Activation Monitors
- Kind: paper
- Link: arXiv:2512.11949 | https://neurips.cc/virtual/2026/oral/148242
- Authors: M. McGuinness … S. Emmons; Paris
- Claim: "We demonstrate that finetuning can create Neural Chameleons: models capable of zero-shot evading activation monitors."
- Signals: oral, echo:1
- Topics: safety, interpretability
- Cards: latent-reasoning
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Leaderboard Hacking: Preference-Based Model Evaluations are Vulnerable to Manipulation
- Kind: paper
- Link: arXiv:2611.14769 | https://neurips.cc/virtual/2026/oral/152086
- Authors: E. Fleisig … D. Hovy; Sydney
- Claim: "each attack can boost a model by up to 15-20 places in a ranking and, combined, they can boost a model by up to 45 places."
- Signals: oral, echo:1
- Topics: evaluation
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Computer Use at the Edge of the Statistical Precipice
- Kind: paper
- Link: arXiv:2605.08261 | https://neurips.cc/virtual/2026/oral/151947
- Authors: P. D'Oro … J. Tighe; Sydney
- Claim: "We show that a 1MB replay script that blindly executes a recorded action sequence without ever observing the screen outperforms frontier models on prominent static benchmarks"
- Signals: oral, echo:1
- Topics: evaluation, agents
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Escaping the Cognitive Well: Efficient Competition Math with Off-the-Shelf Models
- Kind: paper
- Link: arXiv:2602.16793 | https://neurips.cc/virtual/2026/oral/150430
- Authors: X. Dang … S. Arora; Atlanta
- Claim: "On IMO-ProofBench Advanced (PB-Adv), our pipeline achieves 67.1 percent performance using Gemini 3.0 Pro with an average cost per question of approximately 31 USD."
- Signals: oral, echo:1
- Topics: reasoning
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### MLS-Bench: A Holistic and Rigorous Assessment of AI Systems on Building Better AI
- Kind: paper
- Link: arXiv:2605.08678 | https://neurips.cc/virtual/2026/oral/139627
- Authors: B. Lyu … C. Jin; E&D track, Atlanta
- Claim: "We find that current agents remain far from reliably surpassing human-designed methods, and that engineering-style tuning is easier for them than genuine method invention."
- Signals: oral, echo:1
- Topics: evaluation, agents
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Agent Security is a Systems Problem
- Kind: paper
- Link: arXiv:2605.18991 | https://neurips.cc/virtual/2026/oral/176365
- Authors: M. Christodorescu … N. Pandya; position track, Sydney
- Claim: "the AI model powering the agent must be treated as an untrusted component, and security invariants must be enforced at the system level."
- Signals: oral, echo:1
- Topics: safety, agents
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Déjà View: Looping Transformers for Multi-View 3D Reconstruction
- Kind: paper
- Link: arXiv:2605.30215 | https://neurips.cc/virtual/2026/oral/154304
- Authors: A. Burzio … H. Turki; Sydney
- Claim: "the same looped block formulation outperforms an otherwise identical variant with independent per-step parameters under matched training data and compute"
- Signals: oral
- Topics: architectures, vision
- Cards: looped-transformers
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Pruning and Distilling Mixture-of-Experts into Dense Language Models
- Kind: paper
- Link: arXiv:2605.28207 | https://neurips.cc/virtual/2026/oral/150473
- Authors: J. Kim … J. Cho; Sydney
- Claim: "Under a controlled comparison at matched parameter count, MoE-to-dense outperforms dense-to-dense pruning by +6.3 pp in average downstream accuracy after ~4B-token distillation at 1.6x faster training wall-clock speed."
- Signals: oral
- Topics: efficiency, architectures
- Cards: mixture-of-experts
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Fractional State Space Transition for Long Sequence Modeling
- Kind: paper
- Link: arXiv:2609.36314 | https://neurips.cc/virtual/2026/oral/150428
- Authors: I. Kobyzev … Y. Cui; Sydney
- Claim: "We introduce FRAC, a selective SSM architecture derived from fractional dynamics that replaces this exponential decay with power-law long memory."
- Signals: oral
- Topics: architectures
- Cards: state-space-models
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### How Much Is One Recurrence Worth? Iso-Depth Scaling Laws for Looped Language Models
- Kind: paper
- Link: arXiv:2604.21106 | https://neurips.cc/virtual/2026/poster/150418
- Authors: K. Schwethelm, D. Rueckert, G. Kaissis
- Claim: "replacing unique blocks with shared recurrences increases validation loss at matched training compute."
- Signals: spotlight, alphaxiv-top100, echo:1
- Topics: architectures
- Cards: looped-transformers
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Continuous Latent Diffusion Language Model
- Kind: paper
- Link: arXiv:2605.06548 | https://neurips.cc/virtual/2026/poster/154716
- Authors: H. Guo … Y. Zeng
- Claim: "the results establish hierarchical continuous latent prior modeling as a principled alternative to strictly token-level language modeling"
- Signals: spotlight, alphaxiv-top100, alphaxiv-likes:335, hf-upvotes:89, echo:1
- Topics: generative, architectures
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Fast-WAM: Do World Action Models Need Test-time Future Imagination?
- Kind: paper
- Link: arXiv:2603.16666 | https://neurips.cc/virtual/2026/poster/149922
- Authors: T. Yuan … H. Zhao
- Claim: "These results suggest that the main value of video prediction in WAMs may lie in improving world representations during training rather than generating future observations at test time."
- Signals: spotlight, alphaxiv-top100, echo:1
- Topics: robotics, world-models
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Recursive Language Models
- Kind: paper
- Link: arXiv:2512.24601 | https://neurips.cc/virtual/2026/poster/154541
- Authors: A. L. Zhang, T. Kraska, O. Khattab
- Claim: "We find that RLMs can successfully process inputs up to two orders of magnitude beyond model context windows"
- Signals: alphaxiv-top100, alphaxiv-likes:847, hf-upvotes:103, x-likes:7277, echo:1
- Topics: agents, reasoning
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning
- Kind: paper
- Link: arXiv:2602.08234 | https://neurips.cc/virtual/2026/poster/156011
- Authors: P. Xia … H. Yao
- Claim: "Experimental results on ALFWorld, WebShop and seven search-augmented tasks demonstrate that SkillRL achieves state-of-the-art performance, outperforming strong baselines over 15.3%"
- Signals: alphaxiv-top100, alphaxiv-likes:580, hf-upvotes:72
- Topics: agents, post-training
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### DINOv3
- Kind: paper
- Link: arXiv:2508.10104 | https://neurips.cc/virtual/2026/poster/156661
- Authors: O. Siméoni … P. Bojanowski (Meta)
- Claim: "we introduce a new method called Gram anchoring, which effectively addresses the known yet unsolved issue of dense feature maps degrading during long training schedules."
- Signals: alphaxiv-likes:546, hf-upvotes:334, echo:1
- Topics: vision
- Cards: vision-encoder
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Chain-of-Thought Is Not Sufficient for Explainability
- Kind: paper
- Link: arXiv:2611.31271 | https://neurips.cc/virtual/2026/poster/140085
- Authors: F. Barez … Y. Bengio; position track
- Claim: "our analysis of 1,000 recent CoT-centric papers finds that approximately 21.7% explicitly treat CoT as a load-bearing interpretability technique"
- Signals: alphaxiv-likes:533
- Topics: interpretability, safety
- Cards: latent-reasoning
- Verified: yes (Semantic Scholar, official export, 2026-12-14); arXiv title is "Chain-of-Thought Is Not Explainability"

### Recursive Multi-Agent Systems
- Kind: paper
- Link: arXiv:2604.25917 | https://neurips.cc/virtual/2026/poster/153292
- Authors: X. Yang … J. Zou
- Claim: "we introduce RecursiveMAS, a recursive multi-agent framework that casts the entire system as a unified latent-space recursive computation."
- Signals: alphaxiv-top100, alphaxiv-likes:387, hf-upvotes:155
- Topics: agents
- Cards: multi-agent-communication
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### LeWorldModel: Stable End-to-End Joint-Embedding Predictive Architecture from Pixels
- Kind: paper
- Link: arXiv:2603.19312 | https://neurips.cc/virtual/2026/poster/150076
- Authors: L. Maes … Y. LeCun, R. Balestriero
- Claim: "we introduce LeWorldModel (LeWM), the first JEPA that trains stably end-to-end from raw pixels using only two loss terms"
- Signals: alphaxiv-top100, alphaxiv-likes:365, hf-upvotes:58, x-likes:3981
- Topics: world-models
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### When does LeJEPA learn a World Model?
- Kind: paper
- Link: arXiv:2605.26379 | https://neurips.cc/virtual/2026/poster/152207
- Authors: D. Klindt, Y. LeCun, R. Balestriero
- Claim: "Our main result is that among all such worlds, the Gaussian is the unique latent distribution for which this guarantee holds."
- Signals: alphaxiv-top100, alphaxiv-likes:426
- Topics: world-models, theory
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Finetuning with Sampling: Make SFT Generalize, Not Forget
- Kind: paper
- Link: arXiv:2610.02140 | https://neurips.cc/virtual/2026/poster/150118
- Authors: A. Karan, S. Chen, Y. Du
- Claim: "our sampling algorithm enables SFT to rival prevailing posttraining techniques, often generalizing better and forgetting less than strong on-policy baselines."
- Signals: alphaxiv-top100, x-likes:2163, hf-upvotes:3, echo:1
- Topics: post-training, continual-learning
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14); arXiv title ends "SFT Learns Better Than You Think"

### Gated DeltaNet-2: Decoupling Erase and Write in Linear Attention
- Kind: paper
- Link: arXiv:2605.22791 | https://neurips.cc/virtual/2026/poster/148191
- Authors: A. Hatamizadeh, Y. Choi, J. Kautz (NVIDIA)
- Claim: "Its advantage is most pronounced on long-context RULER needle-in-a-haystack benchmarks, where it improves the evaluated multi-key retrieval setting and remains strong in both recurrent and hybrid settings."
- Signals: alphaxiv-top100
- Topics: architectures, efficiency
- Cards: attention-efficiency, associative-memory
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers
- Kind: paper
- Link: arXiv:2606.18206 | https://neurips.cc/virtual/2026/poster/148540
- Authors: S. Movahedi … A. Orvieto
- Claim: "We show that fixed-point halting allows FPRM to adapt its compute to the difficulty of the task."
- Signals: alphaxiv-top100, echo:1
- Topics: architectures, reasoning
- Cards: looped-transformers
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Do Language Models Need Sleep? Offline Recurrence for Improved Online Inference
- Kind: paper
- Link: arXiv:2605.26099 | https://neurips.cc/virtual/2026/poster/154950
- Authors: S. Lee … G. Fanti
- Claim: "we study a sleep-like consolidation mechanism in which a model periodically converts recent context into persistent fast weights before clearing its key-value cache."
- Signals: alphaxiv-likes:467
- Topics: architectures, continual-learning
- Cards: test-time-training, state-space-models
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Agents' Last Exam
- Kind: paper
- Link: arXiv:2606.05405 | https://neurips.cc/virtual/2026/poster/139517
- Authors: about 300 authors; E&D track
- Claim: "across mainstream harness and backbone configurations, the average full pass rate is below 1%."
- Signals: alphaxiv-top100, alphaxiv-likes:358, hf-upvotes:274, x-likes:985
- Topics: evaluation, agents
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### HyperAgents
- Kind: paper
- Link: arXiv:2603.19461 | https://neurips.cc/virtual/2026/poster/153670
- Authors: J. Zhang … T. Shavrina
- Claim: "Crucially, the meta-level modification procedure is itself editable, enabling metacognitive self-modification, improving not only the task-solving behavior, but also the mechanism that generates future improvements."
- Signals: alphaxiv-top100, alphaxiv-likes:433, hf-upvotes:51
- Topics: agents
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### Self-Distilled RLVR
- Kind: paper
- Link: arXiv:2604.03128 | https://neurips.cc/virtual/2026/poster/152431
- Authors: C. Yang … N. Duan
- Claim: "This paper demonstrates that learning signals solely derived from the privileged teacher result in severe information leakage and unstable long-term training."
- Signals: alphaxiv-likes:416, hf-upvotes:140
- Topics: post-training
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

### ProgramBench: Can Language Models Rebuild Programs From Scratch?
- Kind: paper
- Link: arXiv:2605.03546 | https://neurips.cc/virtual/2026/poster/139090
- Authors: J. Yang … O. Press; E&D track
- Claim: "We evaluate 9 LMs and find that none fully resolve any task, with the best model passing 95% of tests on only 3% of tasks."
- Signals: alphaxiv-top100, x-likes:4608
- Topics: evaluation, agents
- Cards: none
- Verified: yes (Semantic Scholar, official export, 2026-12-14)

## Talks

### Scaling Experience in the Wild: Building the Industrial Learning Loop
- Kind: talk
- Speaker: Tie-Yan Liu
- Site: Sydney, Dec 8
- Link: https://neurips.cc/virtual/2026/invited-talk/178413
- Claim: "In one deployment, 300 AI agents worked together to post-train a roughly 400-billion-parameter model in two months."
- Signals: invited
- Topics: agents, post-training

### Why and How to Bridge the Growing Divide in the Two Cultures
- Kind: talk
- Speaker: Barbara Engelhardt
- Site: Sydney, Dec 8
- Link: https://neurips.cc/virtual/2026/invited-talk/178414
- Signals: invited
- Topics: ai-for-science
- Verified: yes (official page; it has no abstract, only a bio)

### The Better AIngels of our Future
- Kind: talk
- Speaker: Satinder Singh
- Site: Sydney, Dec 9
- Link: https://neurips.cc/virtual/2026/invited-talk/178415
- Claim: "There is no such thing as reward-hacking, there is only bad reward design and good reward design."
- Signals: invited
- Topics: post-training, safety

### To score or not to score
- Kind: talk
- Speaker: Cheng Soon Ong
- Site: Sydney, Dec 9
- Link: https://neurips.cc/virtual/2026/invited-talk/178416
- Claim: "I argue that it is problematic to convert the diversity of human experience into a single scalar score, and then optimising that score."
- Signals: invited
- Topics: evaluation, society

### The Knowledge Box: AI and Epistemic Dispossession
- Kind: talk
- Speaker: Shannon Vallor
- Site: Sydney, Dec 10
- Link: https://neurips.cc/virtual/2026/invited-talk/178417
- Claim: "The latter refers to the wide-scale removal of knowledge as a good created, enacted and held by human beings"
- Signals: invited
- Topics: society

### The Future of AI Evaluation
- Kind: talk
- Speaker: José Hernández-Orallo
- Site: Sydney, Dec 10
- Link: https://neurips.cc/virtual/2026/invited-talk/178418
- Claim: "AI evaluation is finally shifting from aggregate performance metrics on specialised benchmarks to rich profiles of capabilities and propensities."
- Signals: invited, echo:1
- Topics: evaluation

### Why informative explanations only exist for simple functions and what this means for the European AI Act
- Kind: talk
- Speaker: Ulrike von Luxburg
- Site: Paris, Dec 9
- Link: https://neurips.cc/virtual/2026/invited-talk/178422
- Claim: "Surprisingly, we find that most of the widely used post-hoc explanations are only informative if the underlying decision function is already simple."
- Signals: invited
- Topics: interpretability, theory

### Is Mathematics Solved?
- Kind: talk
- Speaker: Timothy Gowers
- Site: Paris, Dec 10
- Link: https://neurips.cc/virtual/2026/invited-talk/178423
- Claim: "I shall argue that there is an important sense in which mathematics is far from solved, even if we end up with a black box that is quicker than humans at solving any mathematical problem."
- Signals: invited
- Topics: reasoning

### Adventures in AI research for climate change and environmental sustainability
- Kind: talk
- Speaker: Claire Monteleoni
- Site: Paris, Dec 10
- Link: https://neurips.cc/virtual/2026/invited-talk/178424
- Claim: "This has led to an AI revolution in weather forecasting and is drastically accelerating our ability to understand and confront climate change."
- Signals: invited
- Topics: ai-for-science

### What Abundance Hides: Lessons from Building AI Under Constraint
- Kind: talk
- Speaker: Pelonomi Moiloa
- Site: Paris, Dec 11
- Link: https://neurips.cc/virtual/2026/invited-talk/178425
- Claim: "Constraints are not simply obstacles to overcome; they can reveal weaknesses in established methods and open new directions for model development."
- Signals: invited
- Topics: efficiency, society

### Physical AI: Technology, Trust, and How Not to Lose Your Cool
- Kind: talk
- Speaker: Ayanna Howard
- Site: Atlanta, Dec 9
- Link: https://neurips.cc/virtual/2026/invited-talk/178419
- Claim: "She will focus on physical AI as an element in the future of work"
- Signals: invited
- Topics: robotics, society

### Thinking About Neural Algorithms
- Kind: talk
- Speaker: Stefanie Jegelka
- Site: Atlanta, Dec 10
- Link: https://neurips.cc/virtual/2026/invited-talk/178420
- Claim: "These learned neural algorithms -- in a broad sense -- are influenced by an interplay of data and representations, architecture of the learning system, and training procedure."
- Signals: invited
- Topics: reasoning, theory

### Power to the People? Why AI Data Centers Face Growing Resistance, and How We Can Do Better
- Kind: talk
- Speaker: Sasha Luccioni
- Site: Atlanta, Dec 11
- Link: https://neurips.cc/virtual/2026/invited-talk/178421
- Claim: "In my talk, I'll explore why AI data centers have received so much opposition, what we know about their impacts on local communities, energy grids and the environment"
- Signals: invited
- Topics: society, efficiency

## Reception

**Recaps and attention lists** (independent ones feed `echo`):

- [Latent Space: Top 100 Papers of 2026 and NeurIPS 2026 field report](https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/) (2026-12-07; independent, but alphaXiv co-produced the Top 100): Nemotron-Cascade, Finetuning with Sampling, Recursive Language Models, the EWC prize; trends named: diffusion, mid-training, interpretability, continual learning, looped transformers, recursive agents.
- [Latent Space podcast: alphaXiv's Top 100 papers of 2026](https://latent.space/p/neurips_2026_preview_alphaxiv_s_top_100_papers_of_2026/) (2026-12-05; independent): Drifting, Dead Salmons, Continuous Latent Diffusion LM, Fixed-Point Reasoners, How Much Is One Recurrence Worth?, Fast-WAM, self-distillation papers. The list itself: [lspapers.netlify.app](https://lspapers.netlify.app/) (its order is by category, not popularity).
- [alphaXiv NeurIPS 2026 page](https://www.alphaxiv.org/conferences/neurips/2026) (attention source; unlabelled counts, read 2026-12-14).
- [TechTimes: Nemotron-Cascade best paper report](https://www.techtimes.com/articles/332337/20261208/neurips-2026-best-paper-report-nvidia-14b-model-beats-its-671b-teacher-5-14-benchmarks.htm) (2026-12-08; independent, critical): the 14B model beats its 671B teacher on 5 of 14 benchmarks and trails on 9.
- [dev.to: NeurIPS 2026, 10 papers worth your time](https://dev.to/amananandrai/neurips-2026-10-papers-worth-your-time-and-what-the-conference-was-really-about-3mmk) (2026-12-13; independent, formulaic): the nine award papers and the Test of Time paper.
- [AI connections: the 10 papers worth reading](https://aiconnections.substack.com/p/neurips-2026-the-10-papers-worth) (2026-11-23; independent, before the conference): DINOv3, Nemotron-Cascade, Leaderboard Hacking, Neural Chameleons, Computer Use at the Edge of the Statistical Precipice, MLS-Bench, Escaping the Cognitive Well, Agent Security is a Systems Problem.
- [proflead: My first NeurIPS](https://proflead.dev/posts/neurips-2026-sydney-recap/) (2026-12-13; independent attendee): Hernández-Orallo's evaluation talk, the resume-screening runner-up, an Agents in Production panel; complaints about overloaded schedules.
- [Nebius: NeurIPS 2026 papers that matter](https://nebius.science/stories/neurips-papers-that-matter) (2026-12-07; vendor, data-driven): HyperAgents, Recursive Multi-Agent Systems, Self-Programmed Execution; abstract-share trends against ICLR 2026 (coding agents, agent memory and GPU kernels more than doubled; chain-of-thought and test-time scaling down about 40%).
- Vendor showcases: [NVIDIA](https://blogs.nvidia.com/blog/neurips-open-models-research/), [Microsoft Research](https://www.microsoft.com/en-us/research/blog/research-shaping-the-future-of-ai-microsoft-at-neurips-2026/) (7 orals), [Google Research](https://research.google/conferences-and-events/google-at-neurips-2026-sydney/), [Amplify Partners bio guide](https://www.amplifypartners.com/blog-posts/amplify-bio-guide-to-neurips-2026) (VC, before the conference).

**Debates** (both sides where found):

- *Nemotron-Cascade's award.* NVIDIA frames it as beating its teacher on
  coding; TechTimes counts 5 wins and 9 losses against the teacher, four of
  the wins on LiveCodeBench. An [X post](https://x.com/sun_hanchi/status/2129856025012383926)
  calls the cascade an infrastructure workaround already used elsewhere
  (social).
- *The hidden-prompt watermark.* Organizers caught LLM-pasting reviewers;
  reviewers who found the hidden prompts at first suspected authors had
  planted them ([The Transmitter](https://www.thetransmitter.org/publishing/scientists-decry-conferences-use-of-hidden-prompts-to-snare-ai-peer-reviews/),
  [The Scientist](https://www.the-scientist.com/a-trap-for-ai-use-in-peer-reviews-sparks-controversy-74702)).
  The program chairs write that the review process "must fundamentally
  change" and float per-author submission caps.
- *AI-text detection.* The position track desk-rejected 177 papers as
  AI-written and overturned 18 on appeal; users on Digg criticised detector
  false positives ([Digg](https://digg.com/tech/xyagy82s), social).
- *Three sites.* Sydney had 12 of 19 tutorials, 48 of 102 workshops and the
  only Expo day ([Deccan AI](https://www.deccan.ai/blogs/neurips-2026-three-cities),
  vendor); a Reddit thread called site assignment unfair (social). No recap
  from Paris or Atlanta was found.
- *Sanctions.* In March 2026 the handbook's sanctions check was narrowed
  after Chinese professional bodies urged a boycott
  ([Caixin](https://www.caixinglobal.com/2026-03-26/top-ai-conference-tightens-sanctions-compliance-snaring-chinese-tech-giants-102427750.html)).
  No data was found on whether participation changed.

## Log

- 2026-12-14: Created with `/conference`: 40 papers (11 award or prize, 11
  orals, 3 spotlights, 15 posters picked on attention) and 13 invited talks.
  Every paper checked on Semantic Scholar and in the official NeurIPS export;
  quotes from abstracts (award quotes from neurips.cc pages). Corrected the
  circulating title "Chain-of-Thought Is Not Explainability" to the official
  "…Is Not Sufficient for Explainability".
