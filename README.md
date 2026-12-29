# Awesome Generative Recommendation System (RecSys)

```
 ██████╗                ██████╗                ███████╗                
██╔════╝  ███╗  ███╗    ██╔══██╗ ███╗   ███╗   ██╔════╝██╗ ██╗ ██████╗ 
██║      ██╔═██╗████╗   ██████╔╝██╔═██╗██╔═██╗ ███████╗╚██╗██║ ██╔═══╝ 
██║  ███╗██████║██╔██╗  ██╔══██╗██████║██║ ╚═╝ ╚════██║ ╚███╔╝ ██████╗ 
██║   ██║██║    ██║╚██╗ ██║  ██║██║    ██║ ██╗      ██║  ██╔╝      ██║
╚██████╔╝╚████╗ ██║ ╚██╗██║  ██║╚████╗ ╚███╔═╝ ███████║  ██║   ██████║
 ╚═════╝  ╚═══╝ ╚═╝  ╚═╝╚═╝  ╚═╝ ╚═══╝  ╚══╝   ╚══════╝  ╚═╝   ╚═════╝
```
---

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

RecSys is starting to adopt LLM for feature extraction, retrieval, and ranking/re-ranking! Although you can get some hands-on materials in either the [classics](#papers-classic-must-read) or some surveys, but since you're already interested in applying generative AI to industrial tasks, you probably wanna stay on the bleeding edge, right? That's exactly what this repo is for — automatically updated daily by agents with the latest generative RecSys papers fresh off arXiv, making sure that you never miss a beat.

> [!IMPORTANT]
> For those who are not familiar with GenRec, or not even the recommendation system, please checkout the kickstart posts [here](docs/kickstart.md).
> These posts are in Chinese, for English simply do your browser's internal translation or turn to __Ask Gemini__ :shipit:

## Quick Indexing
- [By Date](#by-date)
- [By Opensource](#by-opensource)
- [By Keyword](#by-keyword)
- [By Affiliation](#by-affiliation)
- [Papers Classic Must Read](#papers-classic-must-read)
- [Verl-GR: An Awesome RL Toolkit for GenRecSys](#verl-gr-an-awesome-rl-toolkit-for-genrecsys)

```mermaid
mindmap
  root((Awesome Generative RecSys))
    Decision Layer: LLM in Recommendation Chain
      Reasoning & RL
        Rank-GRPO -- Netflix
        SIRIUS -- USTC
        CC-Gittins -- Columbia University / Microsoft
        DynamicPO -- USTC
        CARE -- NUS / USTC
      Ranking & Reranking
        InvariRank -- RMIT
        DealRank -- Mixedbread / NII
        Yuanbao-Reranker -- Yuanbao Search, Tencent
        MAG -- DeepLethe
        Agentic Waterfall -- 2012 Laboratories, Huawei
        Familiarity-Aware -- Tsinghua University
        AGLET -- UESTC / A*STAR
        REDS -- Toronto Metropolitan University
    Representation Layer: Model Training & Optimization
      Frameworks & Benchmarks
        B2B-Parts-Rec -- University of Parma
        MiniOneRec -- USTC
        R2-SFT -- USTC / Kuaishou
        OpenOneRec -- Kuaishou
        RecRM-Bench -- Shenzhen U
        DivCDR -- Hong Kong Baptist University / Shenzhen University
        ReadRec -- University of Chinese Academy of Sciences
        FaithProfileBench -- Hong Kong Polytechnic University / LightSpeed
        DriftSID-Bench -- Atlassian / Afterdays
        ContextGNN-TopK-Reproducibility -- Politecnico di Bari
      Efficient Decoding
        STATIC -- Google
      Optimization & Scaling
        DualSpec -- University of Chinese Academy of Sciences
        Tencent Advertising -- Tencent
        RecScale -- University of Illinois Chicago / Amazon
        NICD -- Beijing University of Technology
    Feature Layer: Item Representation & Tokenization
      Semantic ID & Tokenization
        Latte -- UCSD
        FORGE SID -- Zhejiang U / Alibaba
```

<div align="center">
  <i> Open-source Generative RecSys Map </i>
</div>

---
## `Verl-GR`: An Awesome RL Toolkit for GenRecSys
If you are interested in RFT your own GenRecSys, come check out our `verl`-based implementation called `verl-gr` here:
* [https://github.com/HaFred/verl-GR/tree/main/verl_gr/recipes/openonerec](https://github.com/HaFred/verl-GR/tree/main/verl_gr/recipes/openonerec)
* [https://github.com/HaFred/verl-GR/tree/main/verl_gr/recipes/rankgrpo](https://github.com/HaFred/verl-GR/tree/main/verl_gr/recipes/rankgrpo)

We manage to achieve 22% and 32% boosting for the end-to-end training efficiencies, compared with their respective vanilla implementations.

## By Date

We only keep the last 10 days summary below, for the past records before these, please see [the archive](docs/archive_by_month).

---

### Papers December 29

*Tuesday, December 29, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read "Showing new listings for Tuesday, 29 December 2026" (cs.IR 23 new / 13 cross / 38 replacement; 1,805 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window was live and strongly on-topic. Twelve genuinely new, strictly on-topic recommendation/ranking papers cleared the 5-paper floor with NO fallback / `date_list`; all were verified absent from the 1,418-ID master dedup set (README + both docs indexes + every monthly archive). WebSearch corroborated the gen-rec set; generic RAG, dense-retrieval, agent-memory, document-reranking and non-recommendation ranking work were excluded. **5 are open-source**: SIRIUS / 2612.43339 (9/10, ICML 2026 59-file repo with LICENSE, bundled data, requirements and training/eval code plus Hugging Face LoRA checkpoints and logs) and DriftSID-Bench / 2612.42339 (9/10, CC BY 4.0 87-file strictly-causal benchmark with code harness, Croissant 1.0 metadata, results and Hugging Face / Kaggle datasets), ContextGNN-TopK-Reproducibility / 2612.43341 (8/10, MIT 586-file ECIR 2027 reproduction with bundled data, configs and logs) and NICD / 2612.42006 (8/10, 411-file interest-chain distillation release with baselines, notices and README, no top-level LICENSE), and REDS / 2612.42165 (7/10, 32-file exposure-aware generative ranking repo with infer/train modules and requirements, no LICENSE), so By Opensource goes 340 -> 344 (SIRIUS replaces its earlier bare 3/10 index row with a 9/10 code-backed entry). The 30-leaf mindmap adds SIRIUS under Decision / Reasoning & RL, REDS under Decision / Ranking & Reranking, DriftSID-Bench and ContextGNN-TopK-Reproducibility under Representation / Frameworks & Benchmarks, and NICD under Representation / Optimization & Scaling, and drops Search-Onset Label Audit (8/10), Does a Class Weight Pay? (8/10), Quantize, Repair, Check (8/10), SimTrace (9/10) and Finding the Right Balance (9/10), keeping all three layers (Decision 13 / Representation 15 / Feature 2). BADGER joins the README Beam Search keyword section; GR-MARC and SIRIUS join RL. Four replacement submissions — TDM / 2505.12283, FAERec / 2604.03688, TMGRec / 2612.21865 (bumped to `re-hit: 2`) and FiGen / 2612.22932 — got `[Also published on 2026-12-29]` side notes instead of duplicates; other on-topic replacements already archived or indexed only in the docs indexes were skipped. Housekeeping archives `### Papers December 15` to `docs/archive_by_month/2026_12.md`, leaving Dec 17 - Dec 29 date sections in reverse chronological order.*
1. **Blocking Is Not Enough: Real-Time Item Filtering for Generative Recommendation (BADGER)**
   * Affiliation: Independent Researcher / University of Southern Queensland / RMIT University — *(Jie Li, Dudu Luo, Jiayang Niu, Ke Deng, Yongli Ren)*
   * Link: [arxiv.org/abs/2612.44000](https://arxiv.org/abs/2612.44000)
   * Venue: arXiv preprint, cs.IR (submitted 27 Dec 2026)
   * TL;DR: Repairs unavailable-item beam collapse in generative recommendation with a purchase-frequency lookup table and a demand-aligned SID codebook (BADGER) that needs no retraining.
   * Key techniques:
     - A global table stores purchase frequency per item and multiplies each beam branch's score by the share held by its best available item, recovering 10-23% average Recall@10 across six generative recommenders at 90% unavailability
     - BADGER builds a codebook whose groups contain items wanted by the same users, then attaches a second head on the frozen deployed encoder to write the first two ID digits while the table reads the last digit
     - Any catalog filter is applied without retraining and unfiltered traffic keeps using the original head; cuts decoder positions from 41-101 to 21 and beats 2.5x-wider blocking in 86 of 90 settings
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available for BADGER.
     - **Novelty: 9/10** — reframes the SID codebook around real-time demand groups and a table-read last digit, a genuinely new serving-aware decoding interface.
     - **Fairness: 1/10** — no group-fairness or exposure analysis.
     - **Robustness: 8/10** — 90 catalog/backbone settings, three 100k+ item catalogs, plus an honest negative result on a seventh backbone where blocking already loses little.
     - **Impact: 8/10** — directly solves a production failure mode (sold-out / delisted items) for beam-decoded generative recommenders.

2. **DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs, and Serving Physics in Generative Recommendation**
   * Affiliation: Atlassian / Afterdays — *(Rishabh Misra)*
   * Link: [arxiv.org/abs/2612.42339](https://arxiv.org/abs/2612.42339)
   * Venue: arXiv preprint, cs.IR (submitted 26 Dec 2026)
   * TL;DR: A strictly causal 12-window, 396k-interaction benchmark exposing tokenizer leakage and longitudinal Semantic-ID codebook drift, head-vs-cold trade-offs and decode latency in generative recommendation.
   * Key techniques:
     - Freezes the tokenizer at T4 (57.3% of items arrive later, giving 83,304 Day-0 cold events) across fashion, media and knowledge domains, and evaluates 4 tokenizers × 6 sequential recommenders × 3 seeds
     - Shows scale-aware orthogonal projection (SRQ-VAE) cuts inter-level residual coupling 1.9-6.7× vs Euclidean RQ-VAE, while dense retrieval beats discrete SIDs on Day-0 cold recall and discrete prefix decoding sharpens head memorization
     - Parallel Multi-Token Prediction with joint listwise ranking loss cuts single-query GPU P99 decode latency 1.3-2.3× vs 3-step Trie Beam Search; refitting a codebook at T8 mutates >99% of tuples and collapses frozen-recommender accuracy 34-92%
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — [github.com/rishabhmisra/DriftSID-Bench](https://github.com/rishabhmisra/DriftSID-Bench) (CC BY 4.0, 87 files) ships the causal harness, 4 tokenizers, 6 models, precomputed embeddings, results, paper PDF, Croissant 1.0 metadata and Hugging Face / Kaggle Parquet datasets with a quickstart, though no CI/tests.
     - **Novelty: 8/10** — first longitudinal, leakage-free benchmark treating codebook drift, catalog churn and serving latency jointly.
     - **Fairness: 2/10** — head-vs-cold stratification is a lifecycle equity lens, but no protected-group fairness analysis.
     - **Robustness: 9/10** — strictly causal splits, three permissively licensed domains, 3 seeds and controlled frozen-vs-refit codebook regimes.
     - **Impact: 8/10** — exposes a pervasive evaluation flaw in SID generative recommendation and provides a ready-to-use benchmark for the community.

3. **Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach (SIRIUS)**
   * Affiliation: University of Science and Technology of China — *(Heyu Chen, Junkang Wu, Guoqing Hu, Kexin Huang, Xiang Wang, Jiancan Wu)*
   * Link: [arxiv.org/abs/2612.43339](https://arxiv.org/abs/2612.43339)
   * Venue: ICML 2026
   * TL;DR: Formalizes the ε-insensitive region where DPO-style pairwise updates fail to separate positives from unsampled negatives, and adds pseudo-negatives (SIRIUS) to mitigate reward hacking in LLM-based recommendation.
   * Key techniques:
     - Gradient-level analysis under the Bradley-Terry model shows ε-insensitive regions occupy a substantial fraction of the preference space and inevitably produce misaligned rankings
     - SIRIUS injects pseudo-negative samples to enrich contrastive signals and shrink the ε-insensitive region for DPO / SimPO-without-normalization
     - Consistent ranking-quality gains across LastFM, Goodreads and Steam, with released LoRA checkpoints and logs
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — [github.com/heyucchen/sirius](https://github.com/heyucchen/sirius) (59 files, LICENSE, requirements.txt, `sft.py`/`xdpo.py`/`eval.py`, configs, scripts and bundled LastFM data) plus Hugging Face `ustc-harry/sirius` checkpoints, logs and formatted datasets; clear setup guide, no CI.
     - **Novelty: 8/10** — names and theoretically characterizes the ε-insensitive region behind LLM-rec reward hacking, then targets it directly with pseudo-negatives.
     - **Fairness: 1/10** — no fairness or exposure analysis.
     - **Robustness: 8/10** — theoretical derivation paired with three public benchmarks and two preference-optimization objectives.
     - **Impact: 8/10** — ICML 2026 paper with a complete reproducible release addressing a central failure of post-training LLM recommenders.

4. **Exposure-Aware Generative Creator Ranking (REDS)**
   * Affiliation: Toronto Metropolitan University — *(Niloufar Naeeni, Shayan Alipour, Mehdi Kargar, Morteza Zihayat)*
   * Link: [arxiv.org/abs/2612.42165](https://arxiv.org/abs/2612.42165)
   * Venue: arXiv preprint, cs.IR (submitted 25 Dec 2026)
   * TL;DR: Shapes creator-token distributions in LLM-based generative rankers with KL-based exposure regularizers over visibility-aware groups and individual creators, improving relevance while reducing exposure concentration.
   * Key techniques:
     - Regularizes the project-local creator distribution with KL objectives anchored to visibility-aware group and creator-level exposure targets
     - Preserves relevance as the primary ranking signal while shifting exposure toward less visible yet relevant creators
     - Evaluated on two creator leaderboards, showing simultaneous gains in ranking relevance and reductions in group/individual visibility concentration
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [github.com/HCMI-Lab/exposure-aware-generative-creator-ranking](https://github.com/HCMI-Lab/exposure-aware-generative-creator-ranking) (32 files) provides `train/` and `infer/` modules, builders, eval metrics, requirements.txt and a method table/README, but no LICENSE and no bundled leaderboard data.
     - **Novelty: 7/10** — introduces group- and creator-level exposure distribution shaping directly into Next-Token-Prediction generative ranking.
     - **Fairness: 8/10** — centered on provider-side exposure equity across visibility groups without discarding relevance.
     - **Robustness: 6/10** — validated on two creator leaderboards; no sensitivity analysis across backbone LLMs or shift.
     - **Impact: 6/10** — timely for generative-search creator visibility, with a modest benchmark footprint.

5. **Who Gets Seen? Creator Visibility from Ranking to Generation (EAR)**
   * Affiliation: Toronto Metropolitan University — *(Niloufar Naeeni, Shayan Alipour, Mehdi Kargar, Morteza Zihayat)*
   * Link: [arxiv.org/abs/2612.42157](https://arxiv.org/abs/2612.42157)
   * Venue: arXiv preprint, cs.IR (submitted 25 Dec 2026)
   * TL;DR: Studies how exposure control at the ranking stage propagates through downstream generation in creator search, introducing Exposure-Aware Ranking (EAR) and showing generation is an independent visibility-allocation stage.
   * Key techniques:
     - EAR is a pairwise learning framework conditioning on prior attention relative to query-specific ranking prominence, so prominence is not treated as intrinsically undesirable
     - Preserves relevance as the primary ranking signal while controlling ranking-stage exposure without sacrificing relevance
     - Traces visibility patterns end-to-end from ranking to generated responses, showing generation can reshape upstream exposure effects
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — linked `HCMI-Lab/GSE-Visibility` repo returns 404, so no public code available.
     - **Novelty: 7/10** — full ranking-to-generation visibility pipeline analysis with prominence-relative pairwise exposure control.
     - **Fairness: 9/10** — explicitly disentangles prominence from popularity bias and evaluates provider-side exposure across both stages.
     - **Robustness: 6/10** — controlled creator-search study, limited to one application domain.
     - **Impact: 6/10** — important framing for generative search visibility audits, without industrial-scale deployment.

6. **GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation**
   * Affiliation: Harbin Institute of Technology, Shenzhen — *(Dezhao Yang, Jingnan Bai, Xiping Ni, Yinxiao Yu, Xiaoshuang Chen)*
   * Link: [arxiv.org/abs/2612.41843](https://arxiv.org/abs/2612.41843)
   * Venue: arXiv preprint, cs.IR (submitted 25 Dec 2026)
   * TL;DR: Bridges delayed seven-day revisit labels and real-time short-video policy via multi-attribution reward modeling, group-robust DRO and GRPO-based calibration, with a +0.048% online retention lift.
   * Key techniques:
     - Trains a multi-attribution reward model on delayed-feedback offline streams with mature revisit labels at video, author and cluster levels
     - Uses Gaussian-mixture behavioral user grouping with group-specific Meta parameters, group χ²-DRO to emphasize under-optimized populations, and contrastive teacher-student transfer across related groups
     - Calibrates the online policy with offline long-term rewards through a GRPO-based session-level objective; validated on KuaiRand-1K chronological replay and a production A/B test
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available for GR-MARC.
     - **Novelty: 8/10** — combines delayed multi-attribution reward learning, group-robust χ²-DRO and GRPO calibration for retention.
     - **Fairness: 7/10** — group χ²-DRO explicitly protects under-optimized behavioral groups, though no demographic fairness audit.
     - **Robustness: 8/10** — chronological offline replay plus a production short-video online A/B confirming retention gains.
     - **Impact: 8/10** — deployed industrial retention optimization with measurable online lift.

7. **Guaranteed Adaptive-K in Recommendations (K-Adapt)**
   * Affiliation: University of Technology Sydney / The Education University of Hong Kong — *(Nitin Bisht, Linjiang Guo, Guandong Xu)*
   * Link: [arxiv.org/abs/2612.45122](https://arxiv.org/abs/2612.45122)
   * Venue: arXiv preprint, cs.IR (submitted 28 Dec 2026)
   * TL;DR: Reframes per-user adaptive Top-K recommendation as utility-based risk control, learning a calibrated threshold with a lightweight greedy optimizer and theoretical risk upper bounds instead of searching all K at inference.
   * Key techniques:
     - Replaces exhaustive per-user search over recommendation-set sizes with a calibrated utility threshold determining prediction sets
     - Lightweight greedy optimization learns the threshold efficiently for large catalogs and user populations
     - Proves upper bounds on expected risk plus near-optimality and stability of the learned threshold; outperforms fixed/top-K baselines in accuracy and time efficiency
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available for K-Adapt.
     - **Novelty: 7/10** — casts personalized list length as conformal-style utility risk control with explicit guarantees.
     - **Fairness: 2/10** — adapts list size per user but contains no group-fairness analysis.
     - **Robustness: 8/10** — theoretical risk/near-optimality/stability bounds backed by multi-dataset experiments.
     - **Impact: 7/10** — practical inference-time efficiency win for production Top-K serving.

8. **AMScale-D Technical Report**
   * Affiliation: Tencent — *(AMScale Team; Jiahua Luo, Liangbo Ning, Jushuo Chen, et al.)*
   * Link: [arxiv.org/abs/2612.41739](https://arxiv.org/abs/2612.41739)
   * Venue: arXiv preprint, cs.IR (submitted 25 Dec 2026)
   * TL;DR: Scales industrial advertising teachers along parameters/data/features, scenarios and training epochs, then distills three teachers into a lightweight online student with debiasing and hidden-state supervision for 0.6-4.3% GMV gains.
   * Key techniques:
     - Builds In-Domain, Streaming LFM and Stationary LFM teachers by scaling model/features, cross-scenario data and multi-epoch training, with decoupled teacher/student training and multi-teacher auxiliary towers
     - Adds a teacher-debiasing module to calibrate logits and adaptive Jensen-Shannon divergence (A-JSD) for the distillation objective
     - Uses hidden-state distillation beyond logits; five advertising-scenario online A/B tests raise knowledge transfer 37% -> 73% and student AUC gain 0.344 -> 0.745 pp
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available for AMScale-D.
     - **Novelty: 7/10** — systematic three-axis industrial teacher scaling with debiased multi-teacher logit + hidden-state distillation.
     - **Fairness: 3/10** — includes a teacher-debiasing calibration module but no protected-group fairness evaluation.
     - **Robustness: 8/10** — validated across five distinct advertising scenarios with progressive ablations and online GMV/AUC gains.
     - **Impact: 9/10** — Tencent production advertising system with consistent 0.6-4.3% GMV uplift across five scenarios.

9. **Beyond Two-Tower, Back to Local: Reproducing and Benchmarking ContextGNN for Top-K Recommendation**
   * Affiliation: Politecnico di Bari / LUISS Guido Carli University / University of Barcelona — *(Cosimo Curri, Selma Jawhari Idrissi, Daniele Malitesta, Alejandro Ariza-Casabona, Nikos Kanakaris, Tommaso Di Noia, Fedelucio Narducci)*
   * Link: [arxiv.org/abs/2612.43341](https://arxiv.org/abs/2612.43341)
   * Venue: ECIR 2027
   * TL;DR: Reproduces ContextGNN's static Top-K evaluation across two additional datasets and isolates why local pair-wise re-ranking dominates while the global two-tower branch is substantially weaker.
   * Key techniques:
     - Separately evaluates the full model, local branch and global branch under varied neighbor sampling, GNN depths and input features
     - Ablates four design axes: GNN backbone, local-global fusion, contrastive objective and hard negative mining, plus performance across user interaction-count strata
     - Shows local re-ranking over sampled candidates drives static Top-K performance and learned fusion does not consistently beat the reproduced model
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — MIT-licensed [github.com/sisinflab/ContextGNN-TopK-Reproducibility](https://github.com/sisinflab/ContextGNN-TopK-Reproducibility) (586 files) bundles three datasets, config files, experiment logs, aggregated results and a 24 KB README documenting code origin and reproduction steps; no CI.
     - **Novelty: 4/10** — replication/diagnostic study rather than a new method.
     - **Fairness: 1/10** — no fairness or bias analysis.
     - **Robustness: 9/10** — multi-dataset, multi-axis controlled ablation with bundled data/logs and a documented reproduction.
     - **Impact: 7/10** — ECIR 2027 corrective benchmark clarifying the true source of ContextGNN's Top-K gains.

10. **Noise-tolerant Interest-Chain Distillation from Heterogeneous Evidence for LLM-based Recommendation Systems (NICD)**
    * Affiliation: Beijing University of Technology — *(Jing Gao, Zhi Cai, Ji-ao Zhang, Fangyuan Luo, Heng Deng, Fuzhen Li, Zhixiang Yang, Youru Li)*
    * Link: [arxiv.org/abs/2612.42006](https://arxiv.org/abs/2612.42006)
    * Venue: arXiv preprint, cs.AI (submitted 26 Dec 2026)
    * TL;DR: Organizes heterogeneous user interactions into temporal stages and distills a teacher LLM's interest-chain reasoning into compact state/edge generators with uncertainty-aware noise tolerance.
    * Key techniques:
      - Heterogeneous Evidence Profiling segments interaction histories into temporal stages using temporal, semantic and feedback cues
      - Noise-tolerant Interest-Chain Distillation decouples stage-specific interest inference from inter-stage evolution reasoning, with recommendation-guided assessment and uncertainty-aware local refinement
      - A Lightweight Interest-Chain Reasoning module distills teacher reasoning into compact state and edge generators, avoiding repeated teacher inference; evaluated on MovieLens-1M and Amazon-Book
    * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
      - **Opensource?: 8/10** — [github.com/J-Gao-22/NICD](https://github.com/J-Gao-22/NICD) (411 files) includes the distillation pipeline, baseline implementations (CoLLM, GSASRec, LAVIS etc.), third-party notices and a README, but no top-level LICENSE and no CI.
      - **Novelty: 8/10** — explicit interest-chain state/edge distillation with uncertainty-aware refinement over heterogeneous temporal evidence.
      - **Fairness: 1/10** — no fairness or exposure analysis.
      - **Robustness: 8/10** — noise-tolerant refinement and two standard benchmarks with multiple competitive baselines.
      - **Impact: 7/10** — practical teacher-to-student reasoning distillation for LLM-based recommendation serving.

11. **Pushes in a Burst Share Their Clicks: Randomized Evidence from a Notification Filter**
    * Affiliation: Meta — *(Yufan Liu, Bharath Narasimhan)*
    * Link: [arxiv.org/abs/2612.44087](https://arxiv.org/abs/2612.44087)
    * Venue: arXiv preprint, cs.IR (submitted 26 Dec 2026)
    * TL;DR: A randomized holdout at Meta quantifies click substitution among bursts of push notifications, showing a withheld push loses 94% of its credited clicks overall and that recency/type signals cut offline click loss by 44%.
    * Key techniques:
      - Withholds scored pushes with a small fixed probability for random users to identify substitutions causally rather than from confounded logs
      - Finds 60% of a withheld push's clicks transfer to pushes within the same hour when another candidate arrives within a minute, and a sent push suppresses the next push for only 1-2 hours
      - Adds time-since-last-push and notification-type signals to a coarse filter score, reducing click loss by 44% when removing 10% of delivered pushes in offline evaluation
    * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
      - **Opensource?: 0/10** — no public code available.
      - **Novelty: 7/10** — causal randomized-holdout measurement of candidate substitution in a production notification ranking/filtering system.
      - **Fairness: 1/10** — no group-fairness analysis.
      - **Robustness: 9/10** — randomized experiment at social-network scale exposes the multi-hour confounding of naive log comparisons.
      - **Impact: 7/10** — directly actionable traffic-allocation signal for industrial push-notification filtering at Meta.

12. **Geo-Scenic Affect Coding: A Music Recommendation Method That Estimates the Atmosphere of a Scene from Location and Time**
    * Affiliation: Musashino University — *(Riku Hayashi, Asako Uraki, Yusuke Takahashi)*
    * Link: [arxiv.org/abs/2612.41899](https://arxiv.org/abs/2612.41899)
    * Venue: arXiv preprint, cs.IR (submitted 25 Dec 2026)
    * TL;DR: Maps location and time to a pleasure-arousal affect point and Hevner adjective clusters, then selects the song whose audio-extracted musical elements sit closest to the implied target point.
    * Key techniques:
      - Constructs a scene from landscape, weather, time of day and season using a landscape map and weather data, placing it on the pleasure-arousal plane via place affective quality
      - Computes strengths of Hevner's eight adjective clusters on that plane and generates a target point in Hevner's musical-element space
      - Selects the nearest song among audio-extracted musical-element representations; a 12-participant study shows 61% fit vs 29% for reversed scene direction (not significant vs 51% random)
    * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
      - **Opensource?: 0/10** — no public code available.
      - **Novelty: 6/10** — location/time-to-affect-to-music pipeline attaching dynamic atmospheric semantics to static maps.
      - **Fairness: 1/10** — no fairness analysis.
      - **Robustness: 4/10** — 12-participant user study; difference from random selection is not statistically significant.
      - **Impact: 3/10** — niche context-aware music recommendation with preliminary evaluation.

---

### Papers December 28

*Monday, December 28, 2026. At 00:16 HKT all five `/list/<cat>/new` pages still read "Showing new listings for Friday, 25 December 2026" (cs.IR 10 new / 5 cross / 18 replacement; 771 unique IDs across cs.IR/AI/LG/CL/MM; arXiv localtime confirmed "Sat, 26 Dec 2026 20:05 EST" with the next submission deadline Monday 14:00 EST / announcement Monday 20:00 EST), i.e. the strict 24-hour window was closed over the weekend and identical to the Dec 26 run, which had already mined all 7 on-topic papers from Friday's announcement. The full fallback chain was disclosed: (1) `date_list = [2026-12-16, 2026-12-24, 2026-12-25, 2026-12-27, 2026-12-28]` (missing date sections inside the current README); (2) papers published from the second date-section title (`### Papers December 23`) through today were cross-checked against the cs.IR API (300 most recent entries) and WebSearch, plus the curated personalization daily; (3) a last-three-month title-filtered arXiv API pool plus WebSearch supplied seven on-topic, genuinely-new recommendation/ranking papers absent from the 1,415-ID master dedup set (README + both docs indexes + every monthly archive). **2 are open-source**: BandRank / 2612.36574 (8/10, Apache-2.0 55-file repo with train/rerank/eval/data_gen scripts, bundled qrels/pools, requirements.txt, quick-start README and Hugging Face weights + dataset) and AccessRec / 2612.38365 (7/10, anonymous 4open.science documentation + screening-keyword repo with a 515 MB figshare dataset carrying leave-one-out splits, human accessibility-need annotations, MD5 checksums and a loading snippet, but no model/baseline code), so By Opensource goes 335 -> 337. The 30-leaf mindmap adds BandRank under Decision / Ranking & Reranking and AccessRec under Feature / Feature Quality & Safety, and drops TDM (7/10) and FAERec (8/10) (plus the now-empty Diffusion Generation header), keeping all three layers (Decision 11 / Representation 14 / Feature 5). OSP joins the README RL / Reinforcement Learning bandit subsection. No re-hits: no previously-indexed paper resurfaced as a replacement submission in the closed window. Housekeeping archives `### Papers December 14` to `docs/archive_by_month/2026_12.md`, leaving Dec 15 - Dec 28 date sections in reverse chronological order.*

1. **REFORGE: Rethinking KV Management for Efficient Generative Recommendation Serving (REFORGE)**
   * Affiliation: Shanghai Jiao Tong University / Huawei Technologies Co., Ltd. — *(Ruiyang Chen, Pingyi Huo, Zhuoran Song, Yihan Lu, Xiaolong Lin, Haozhe Jiang, Baolong Cui, Tingkai Wang, Xiaoyao Liang, Yunfei Du, Haibing Guan)*
   * Link: [arxiv.org/abs/2612.40988](https://arxiv.org/abs/2612.40988)
   * Venue: arXiv preprint, cs.OS (submitted 24 Dec 2026)
   * TL;DR: Manages action-KV and item-KV differently — intra-user action-KV reuse plus user-activity-aware hybrid item-KV caching/recomputation and NPU config co-search — for 3.035× GR serving throughput.
   * Key techniques:
     - Reuses highly similar action-KV within local history windows, exploiting the small action space to cut redundant storage and memory traffic while preserving recommendation quality
     - Combines user-activity-aware KV placement with cost-guided selective item-KV recomputation to balance remote KV access against NPU compute for the large item space
     - Introduces an area-normalized Cube/Vector cycle metric and searches area- and power-constrained NPU configurations matched to GR execution; averages 3.035× throughput over full KV caching with negligible accuracy loss
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available for REFORGE.
     - **Novelty: 8/10** — first to exploit the action-KV / item-KV asymmetry for GR history caching rather than porting LLM-prefix KV tricks.
     - **Fairness: 1/10** — systems/serving focus with no group-fairness or exposure analysis.
     - **Robustness: 8/10** — evaluated on real-world recommendation datasets with accuracy-loss checks against full-recompute and full-KV-caching baselines.
     - **Impact: 8/10** — directly targets the production bottleneck of long-history generative recommendation serving from SJTU / Huawei.

2. **Adaptive Calibration for Reliable Recommendations (CARE)**
   * Affiliation: University of Technology Sydney / The Education University of Hong Kong / Wuhan University — *(Nitin Bisht, Huan Huo, Xiuwen Gong, Guandong Xu)*
   * Link: [arxiv.org/abs/2612.38501](https://arxiv.org/abs/2612.38501)
   * Venue: ICML 2026 (PMLR 306)
   * TL;DR: Plug-and-play adaptive calibration wrapper monitors backbone loss drift and outputs variable-size recommendation sets with finite-sample performance guarantees between periodic refreshes.
   * Key techniques:
     - Loss-based monitoring module localizes behavioral shifts and triggers threshold recalibration without retraining the backbone recommender
     - Online aggregation rule dynamically reweights candidate set predictors to promote compact recommendation sets while controlling utility-based risk
     - Theoretical finite-sample guarantees on risk control and expected set size relative to the best constituent predictor; ≤1.5 min extra calibration overhead
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repo link in the paper or PDF).
     - **Novelty: 7/10** — finite-sample conformal-style risk control over interaction streams applied to variable-size recommendation sets.
     - **Fairness: 3/10** — distribution-free reliability across drift, but no explicit group-fairness or exposure parity analysis.
     - **Robustness: 9/10** — formal finite-sample guarantees plus multi-dataset/multi-backbone drift experiments maintaining target coverage where fixed thresholds fail.
     - **Impact: 7/10** — ICML 2026; immediately deployable safety layer for periodically refreshed production recommenders.

3. **Do Recommender Systems Serve Users with Accessibility Needs? Introducing the AccessRec Benchmark (AccessRec)**
   * Affiliation: The University of Queensland — *(Van Quoc Chuong Nguyen, Tong Chen, Hung Vinh Tran, Shazia Sadiq, Jie Wang)*
   * Link: [arxiv.org/abs/2612.38365](https://arxiv.org/abs/2612.38365)
   * Venue: arXiv preprint, cs.IR (submitted 23 Dec 2026)
   * TL;DR: Human-annotated POI benchmark of 5,522 users with accessibility needs showing 17 CF, sequential and generative models consistently under-serve this minority group despite their longer histories.
   * Key techniques:
     - Keyword screening (899 terms) plus manual review of Yelp/TripAdvisor reviews builds three leave-one-out next-item datasets (Yelp PA/FL, TripAdvisor AU) with verified group labels and highlighted evidence spans
     - Evaluates 17 collaborative-filtering, sequential and generative models, revealing accessibility-need users have longer histories yet lower accuracy and lower shared-transition hit rates
     - Benchmarks 5 plug-in debiasing methods, finding no consistent solution for intra-group utility vs inter-group parity; reranking closes the gap mainly by degrading general-user utility
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — anonymous 4open.science repo (`anonymous.4open.science/r/AccessRec`) with README and screening keywords plus 515 MB figshare dataset (`AccessRec_github.zip`) containing splits, catalogs and human annotations with MD5 checksums and a loading snippet; documentation/data only, no model or baseline training code.
     - **Novelty: 8/10** — first benchmark defining accessibility-need user groups from human-verified review spans rather than demographic proxies.
     - **Fairness: 10/10** — entire paper is a group-fairness audit of an overlooked, high-activity minority with debiasing evaluation.
     - **Robustness: 6/10** — three regional datasets and manual verification, but negative result that existing debiasing methods are unstable across settings.
     - **Impact: 7/10** — foundational fairness resource highlighting a systematic blind spot in CF, sequential and generative recommenders.

4. **Robust Causal Predict-Then-Optimize: Linking Short-Term and Long-Term Metrics in E-Commerce for Cost-Aware Impression Allocation (RC-PTO)**
   * Affiliation: Walmart Global Tech — *(Keerthi Gopalakrishnan, Yiming Che, Parisa Kaghazgaran, Yokila Arora, Sushant Kumar, Kannan Achan)*
   * Link: [arxiv.org/abs/2612.38114](https://arxiv.org/abs/2612.38114)
   * Venue: arXiv preprint, cs.LG (submitted 23 Dec 2026)
   * TL;DR: Treats short-term usage as a continuous causal dose on the impressions→usage→long-term-value chain and solves a mean–CVaR knapsack LP whose budget dual becomes a serving-time arbitration score.
   * Key techniques:
     - Cross-fitted doubly robust estimator of segment-level average dose-response functions (ADRFs) capturing saturation and fatiguing (negative) responses from confounded logs
     - Dose-space discretization into a multiple-choice knapsack LP whose relaxation is exact for randomized traffic splitting, with a proven sparsity bound and estimation-to-regret bound explaining local-linearization failure
     - Hierarchical correlation-preserving scenario generator feeding a mean–CVaR objective; the LP budget dual ν⋆ acts as a causal return-on-spend threshold in an online Arbitration Engine; +54% GMV uplift over engagement maximization and +39% over correlational PTO
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; semi-synthetic benchmark built in-house.
     - **Novelty: 7/10** — continuous-treatment causal PTO with exact LP relaxation and distributionally robust tail layer for impression allocation.
     - **Fairness: 3/10** — minimum-exposure and share-cap business constraints are supported, but no explicit group-fairness analysis.
     - **Robustness: 9/10** — mean–CVaR robustness improves CVaR@5% by +5% and cuts shortfall probability by 64% at essentially unchanged mean uplift, with theoretical regret bounds.
     - **Impact: 7/10** — deployed-motivated Walmart Global Tech framework directly integrable into existing CTR/CVR serving scores without retraining.

5. **Optimal Spend Perturbation for Campaign Budget Allocation (OSP)**
   * Affiliation: NAVER Corporation — *(Eunseok Yang, Gibeom Kwon, Kyung-Min Kim)*
   * Link: [arxiv.org/abs/2612.38547](https://arxiv.org/abs/2612.38547)
   * Venue: arXiv preprint, cs.AI (submitted 23 Dec 2026)
   * TL;DR: Adds zero-sum random spend perturbations whose variances balance exploration cost against marginal-return estimation error for drifting campaign response curves, requiring no exploration hyperparameters.
   * Key techniques:
     - Perturbs daily budgets by zero-sum random amounts and characterizes optimal variances under a local loss approximation for a shared budget
     - Shows Thompson sampling overexplores when its prior is informative (5.3× the theoretical-optimal exploration variance in drifting-curve simulations)
     - Uses convex optimization to set perturbation variance, achieving 19%–35% lower steady-state daily regret than Thompson sampling and also beating UCB
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available.
     - **Novelty: 7/10** — ties bandit exploration magnitude directly to curvature and estimation error via calibrated zero-sum spend perturbations rather than posterior spread.
     - **Fairness: 2/10** — advertiser/budget optimization focus with no fairness analysis.
     - **Robustness: 7/10** — evaluated under drifting click-response curves with consistent regret reductions against TS and UCB, though simulation-based.
     - **Impact: 6/10** — practical, hyperparameter-free exploration fix for production ad-budget allocators at NAVER.

6. **BandRank: Interval-Anchored ListMLE for Threshold-Transferable Pointwise Reranking (BandRank)**
   * Affiliation: Tencent PCG / The University of Hong Kong / Tencent CSIG — *(Yixin Qin, Shi-Zhe Chen, Zhiqi Yu, Siyuan Cheng, Jinwen Luo, Zheng Wei)*
   * Link: [arxiv.org/abs/2612.36574](https://arxiv.org/abs/2612.36574)
   * Venue: ICLR 2027
   * TL;DR: Couples Plackett–Luce ListMLE with a query-shared softplus score-band anchor so O(N) pointwise rerankers retain cross-query threshold transferability.
   * Key techniques:
     - Smooth two-sided softplus penalty over query-shared grade-specific score bands anchors absolute score scale while ListMLE governs within-query relative ordering
     - Introduces transferred balanced accuracy (tr.BA) under frozen validation cuts to evaluate cross-query score reliability
     - MultiVENT 2.0 +7.6 nDCG@5 and +5.1 Recall@5 over prior SOTA, +2.1/+6.1 tr.BA over a controlled pointwise BCE baseline, transferring to MMDocIR and TREC DL
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — Apache-2.0 55-file repo `github.com/qyx1121/BandRank` with `train/`, `rerank/`, `eval/`, `data_gen/`, `prompts/`, requirements.txt, quick-start README, bundled qrels/pools and Hugging Face model `yixin1121/BandRank-8B` + dataset `yixin1121/BandRank_Data`; complete and reproducible.
     - **Novelty: 7/10** — clean interval-anchored ListMLE objective reconciling within-query discrimination with cross-query threshold transfer for pointwise rerankers.
     - **Fairness: 2/10** — calibration/threshold transfer is studied, but no demographic or exposure-fairness audit.
     - **Robustness: 8/10** — stable threshold transfer under calibration-data scarcity and consistent gains across three reranking benchmarks/modalities.
     - **Impact: 7/10** — ICLR 2027; O(N) deployment-friendly reranker training objective with full code, weights and data release.

7. **RevLLM: Training LLMs as Judges for Web-Scale Search Relevance (RevLLM)**
   * Affiliation: Microsoft AI — *(Zhaoqiong Huang, Shenyang Huang, Xiaodi Sun, Izzie Lau, Arpita Das, Thomas Reeves, Michelle Chang, Dongrong Xu, Xiaolong Huang, Siyue Huang, Zhaotai Pan, Shijie Zhou, Ming Li, Anbang Hu, Ethan C. Chau, Jingwen Lu)*
   * Link: [arxiv.org/abs/2612.37843](https://arxiv.org/abs/2612.37843)
   * Venue: arXiv preprint, cs.IR (submitted 22 Dec 2026)
   * TL;DR: Two-stage curriculum-trained LLM relevance judge that progresses from large-scale LLM-generated supervision to challenging human-annotated samples for industrial web-scale search.
   * Key techniques:
     - Curriculum learning from noisy large-scale LLM-generated labels to guideline-grounded human annotations under established relevance-judgment standards
     - Systematic prompt-design and training-strategy study targeting noisy supervision, heterogeneous content, uneven coverage and strict inference latency
     - Production analyses showing consistent gains in relevance accuracy, stability and discriminative power over encoder-based models, frontier APIs and vanilla SFT LLMs
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code or model release (proprietary Microsoft AI system).
     - **Novelty: 6/10** — industrial two-stage curriculum recipe for LLM relevance judges; components are incremental but the scale/validation is notable.
     - **Fairness: 2/10** — coverage and stability are discussed, but no explicit group-fairness or bias audit.
     - **Robustness: 8/10** — extensive in-production accuracy, stability and discriminative-power analyses over heterogeneous web content and strong baselines.
     - **Impact: 7/10** — directly relevant to web-scale search relevance monitoring from Microsoft AI, where online A/B testing is impractical.

*Second pass, Monday, December 28, 2026 at 23:05 HKT: all five `/list/<cat>/new` pages still read "Showing new listings for Friday, 25 December 2026" (cs.IR 10 new / 5 cross / 18 replacement; 771 unique IDs across cs.IR/AI/LG/CL/MM; arXiv API confirms the latest cs.IR submission is 2612.41137 on 24 Dec, with no new announcement since the 00:16 pass), so the strict 24-hour window remained closed and identical to the earlier run. The full fallback chain was disclosed: (1) `date_list = [2026-12-16, 2026-12-24, 2026-12-25, 2026-12-27, 2026-12-28]` (missing date sections inside the current README); (2) papers from the second date-section title (`### Papers December 23`) through today cross-checked against the cs.IR API (300 most recent entries), WebSearch and paper-daily personalization digests; (3) a last-three-month title-filtered arXiv API pool plus WebSearch supplied nine on-topic, genuinely-new recommendation/ranking papers absent from the 1,418-ID master dedup set. **3 are open-source**: MAG / 2612.37124 (9/10, Apache-2.0 116-file repo with Rust gateway, vLLM engine, MuSiQue eval data/scripts and Hugging Face MAG-4B weights), Quantize, Repair, Check / 2612.39298 (8/10, MIT 165-file end-to-end quantization artifact with configs, scoring/stats/plot scripts and stored per-query results) and Does a Class Weight Pay? / 2612.20772 (8/10, 801-file repo with `oddslip` library, registered plans, canonical JSON results, bootstrap draws, CI and Zenodo DOI), so By Opensource goes 337 -> 340. The 30-leaf mindmap adds MAG under Decision / Ranking & Reranking, Quantize, Repair, Check under Representation / Optimization & Scaling and Does a Class Weight Pay? under Feature / Feature Quality & Safety, and drops AccessRec (7/10), BandRank (8/10) and CVGR2 (8/10), keeping all three layers (Decision 11 / Representation 15 / Feature 4). Rank-R1 Repro joins the README RL / Reinforcement Learning subsection. No re-hits: no previously-indexed paper resurfaced in the closed window. Housekeeping needs no archive move (README still holds the last 10 date sections, Dec 15 - Dec 28).*

8. **Quantize, Repair, Check: How Far LLM Embedders and Rerankers Can Go Below 16 Bits (Quantize, Repair, Check)**
   * Affiliation: TH Deggendorf / Universität Passau — *(Lorenz Wendlinger, Wissal Messikh, Michael Dinzinger, Florian Wahl)*
   * Link: [arxiv.org/abs/2612.39298](https://arxiv.org/abs/2612.39298)
   * Venue: WSDM 2027 (short paper)
   * TL;DR: Stress-tests GGUF weight quantization across 16 LLM embedders and rerankers on deeply judged TREC DL pools, mapping safe levels, cheap repairs and a judgment-free equivalence check.
   * Key techniques:
     - Equivalence-tests 16 rerankers and embedders from Q8_0 to Q2_K against 16-bit baselines within ±0.01 nDCG@10 on deeply judged lists, with full-corpus and out-of-domain checks, finding safe levels from Q8_0 down to Q3_K_M (median 61% smaller file)
     - Uses llama.cpp's importance matrix (imatrix) computed from MS MARCO text as a free repair removing up to nine tenths of the Q3_K_M loss, plus a small low-rank adapter where needed so 12 models hold at Q3_K_M
     - Validates a label-free top-10 overlap check against the 16-bit model on 87 calibration and 133 unseen configurations, and transfers it to TREC-COVID, BEIR, NeuCLIR and MIRACL-de
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — MIT-licensed 165-file `github.com/wendli01/p2026-retrieval-quant` with configs, GGUF/imatrix/adapter build pipeline, llama.cpp scoring scripts, statistics and figure/table generators, stored per-query results and a README mapping every artifact to a paper number; complete and reproducible.
     - **Novelty: 7/10** — first systematic equivalence study of GGUF quantization levels and repairs for LLM embedders/rerankers on deeply judged pools rather than shallow benchmarks.
     - **Fairness: 1/10** — retrieval efficiency/quality focus with no group-fairness or exposure analysis.
     - **Robustness: 9/10** — 16 models, deeply judged TREC DL pools, out-of-domain imatrix and transfer tests across five additional collections.
     - **Impact: 7/10** — WSDM 2027 short paper giving deployment-ready quantization guidance for retrieval pipelines combining embedders, rerankers and generators.

9. **MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters (MAG)**
   * Affiliation: DeepLethe / The Hong Kong University of Science and Technology (Guangzhou) / Shanghai Jiao Tong University / Tsinghua University / Beihang University — *(Dongxu Yang, Yuyu Luo, Youmin Chen, Ying Zhao, Xiaojian Liao)*
   * Link: [arxiv.org/abs/2612.37124](https://arxiv.org/abs/2612.37124)
   * Venue: arXiv preprint, cs.CL (submitted 22 Dec 2026)
   * TL;DR: Shows a single 4B model's weights can specialize by depth and input into retrieval, early-exit reranking and multi-hop search planning, replacing a three-model RAG stack.
   * Key techniques:
     - Specializes one weight set across stages via computational depth and input context: early layers retrieve, a middle-layer exit reranks given both question and current query, and the full model plans subsequent search steps
     - On identical MuSiQue later-hop candidate sets, a 12-layer reranker conditioned on question plus bridging-entity query beats a 32-layer question-only reranker (54.0% vs 50.0% recall@10 on previously uncited evidence); masking the entity drops it to 43.5%
     - A shallow early-exit filter lets the reranker rescore just 20 of 100 passages; released as MAG-4B running on one 24 GB GPU with a Rust gateway and vLLM engine, tested up to a 3.7M-passage company collection
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — Apache-2.0 116-file `github.com/deeplethe/mag` with API.md, MODEL_CARD.md, MuSiQue evaluation scripts/records/questions/corpus, examples, Rust gateway, quick-start and Hugging Face weights `DeepLethe/MAG-4B` built on Qwen3.5-4B; complete and runnable.
     - **Novelty: 8/10** — clean demonstration that shared weights can specialize into retrieval, reranking and planning by depth and query conditioning rather than separate models.
     - **Fairness: 2/10** — efficiency/effectiveness focus with no demographic or exposure-fairness audit.
     - **Robustness: 7/10** — entity-masking ablations and transfer from Wikipedia training to news, legal and company documents, though mainly evaluated on multi-hop QA.
     - **Impact: 7/10** — one-model, one-GPU RAG stack with full code and weights release, directly relevant to industrial retrieval/reranking serving.

10. **Does a Class Weight Pay? A Matched-Twin Audit of Weighted Configurations in Boosted One-vs-Rest Top-K Ranking (Does a Class Weight Pay?)**
   * Affiliation: Shiga University — *(Akifumi Goto)*
   * Link: [arxiv.org/abs/2612.20772](https://arxiv.org/abs/2612.20772)
   * Venue: arXiv preprint, cs.IR (submitted 13 Dec 2026)
   * TL;DR: A pre-registered matched-twin audit finds per-label class weights usually fail to improve boosted one-vs-rest top-K ranking once start, leaf-step cap and tree count are tuned equally.
   * Key techniques:
     - Decomposes a class weight's configuration into start (default prior log-odds vs weighted prior adding ln w_j), leaf-step cap and tree count, comparing each weighted ranker to an unweighted twin tuned and calibrated alike
     - Applies a pre-registered keep rule across MAP@7 and rare-tercile recall@7 in seven settings plus an untuned Instacart cell: from the default start the weight is dropped in all eight settings (twin median MAP@7 lead 0.0102–0.0234, Instacart 0.0315); from the weighted prior it is kept only on bibtex and Instacart yet still loses to a same-start unweighted control
     - Releases canonical results, draws and a 54-page supplement documenting the registered plan and post-results analyses, distinguishing stability from significance
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — 801-file `github.com/souldrive7/odds-shift-slippage` (Zenodo concept DOI 10.5281/zenodo.22719148) with `oddslip` library, pre-registration files, canonical JSON results, bootstrap draws, `.zenodo.json`, CITATION.cff, CI workflow and LaTeX sources; README is centered on the companion paper so paper-2 reproduction is less turnkey.
     - **Novelty: 6/10** — careful configuration-matched audit of a textbook imbalance remedy rather than a new algorithm.
     - **Fairness: 6/10** — targets rare-label utility and class imbalance in top-K ranking, with rare-tercile recall as a registered criterion.
     - **Robustness: 8/10** — pre-registered rule, matched twins, five overlapping subsamples, bootstrap draws and full supplementary analyses.
     - **Impact: 5/10** — practical negative result discouraging reflexive class weighting in imbalanced top-K rankers, from a single-author study.

11. **Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1 (Rank-R1 Repro)**
   * Affiliation: Independent Researcher, United States — *(Anpu Li, Wenlan Wei, Wenhe Li)*
   * Link: [arxiv.org/abs/2612.36112](https://arxiv.org/abs/2612.36112)
   * Venue: ECIR 2027 (Reproducibility Track)
   * TL;DR: Reproduces Rank-R1's GRPO-vs-SFT setwise LLM reranker comparisons on one 24 GB GPU and finds the claimed RL generalization advantage vanishes on new temporal and conversational benchmarks.
   * Key techniques:
     - Replicates released Rank-R1 code and checkpoints while auditing undocumented variation: document order inside comparisons, code revisions, inference-server defaults and first-stage settings
     - Reproduces the in-domain parity (within 0.03 nDCG@10) and BRIGHT 14B GRPO gain (+0.040 vs reported +0.038), but notes the original zero-shot results attribute only a third of that gap to RL training
     - At 7B the leader flips with shuffle seed and between paper versions (43 and 54 test queries unresolved over ten seeds); on TEMPO and RECOR's new conversational domains GRPO shows no advantage over SFT
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — reproducibility study built on Rank-R1's released code and checkpoints; no new repository released.
     - **Novelty: 5/10** — replication and variance audit rather than a new method, but surfaces seed/revision sensitivity the original omitted.
     - **Fairness: 2/10** — no group-fairness or exposure analysis.
     - **Robustness: 9/10** — multi-seed, multi-version, multi-benchmark replication on a single consumer GPU with explicit sensitivity diagnostics.
     - **Impact: 7/10** — ECIR 2027 reproducibility-track negative result tempering claims of GRPO superiority for reasoning-intensive reranking.

12. **Knowing How to Profile: Difficulty-Adaptive Inference for Reliable User Profiling (DAUPI)**
   * Affiliation: University of Chinese Academy of Sciences / Institute of Computing Technology, Chinese Academy of Sciences — *(Xinchi Wei, Yinghan Shen, Huawei Shen)*
   * Link: [arxiv.org/abs/2612.36552](https://arxiv.org/abs/2612.36552)
   * Venue: arXiv preprint, cs.CL (submitted 22 Dec 2026)
   * TL;DR: DAUPI diagnoses per-attribute evidence states and routes each to direct extraction, evidence aggregation or conflict verification, accepting only traceable, calibrated predictions and leaving the rest Unknown.
   * Key techniques:
     - Classifies evidence for each user attribute as direct, distributed, conflicting or insufficient instead of applying a single terminal confidence threshold that trades away coverage
     - Routes each attribute to direct extraction, multi-message evidence aggregation or conflict verification; unresolved attributes are abstained as Unknown
     - Requires both traceable evidence support and calibrated confidence for final acceptance, achieving the highest harmonic mean of selective accuracy and coverage (78.75%) and highest effective correct rate among evaluated systems
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available.
     - **Novelty: 7/10** — evidence-state diagnosis and per-attribute routing replaces post-hoc confidence thresholding for LLM user profiling.
     - **Fairness: 3/10** — reduces plausible-but-unsupported profile attributions, but no demographic fairness analysis.
     - **Robustness: 8/10** — 26-page study with 31 tables covering conflicting, distributed and insufficient evidence states, with selective-prediction coverage/risk evaluation.
     - **Impact: 6/10** — reliability layer relevant to personalized systems that consume LLM-inferred user profiles.

13. **JevRerank: Typed Decision Models as Reranking Agents in Information Retrieval (JevRerank)**
   * Affiliation: University of Toronto — *(Yifan Simon Liu, Qianfeng Wen, Zexi Jin, Xin Liu, Difan Jiao, Zhenwei Tang)*
   * Link: [arxiv.org/abs/2612.33328](https://arxiv.org/abs/2612.33328)
   * Venue: arXiv preprint, cs.IR (submitted 20 Dec 2026)
   * TL;DR: Formalizes pointwise, pairwise and windowed-listwise formulations that turn a typed decision model's answer probabilities into reranking scores, showing Jev 1.13 beats BM25/BGE baselines at lower API cost.
   * Key techniques:
     - Maps probability distributions over a specified answer set into three ranking formulations: pointwise relevance scoring, pairwise document comparison and listwise ranking through windowed candidate selection
     - Pointwise Jev shows a clear advantage over evaluated proprietary pointwise LLMs on reasoning-intensive retrieval tasks
     - Achieves competitive ranking quality at substantially lower standardized reranking API cost than proprietary LLMs, with effectiveness shown to depend on both formulation and retrieval scenario
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; uses the proprietary Jev 1.13 decision model via API.
     - **Novelty: 6/10** — systematic formulation of typed decision models as rerankers, building on the emergent JEV-as-ranker line.
     - **Fairness: 2/10** — no fairness or exposure analysis.
     - **Robustness: 7/10** — evaluates multiple formulations against BM25 and BGE-base-en-v1.5 baselines with standardized cost accounting, though limited to one decision model.
     - **Impact: 6/10** — practical low-cost reranking alternative for reasoning-intensive retrieval from University of Toronto.

14. **J2List: Two-Level Listwise Scoring with JEV for Long-Document Reranking (J2List)**
   * Affiliation: Soochow University / Univ. Grenoble Alpes, CNRS, Grenoble INP, LIG — *(Minghan Li, Eric Gaussier)*
   * Link: [arxiv.org/abs/2612.29110](https://arxiv.org/abs/2612.29110)
   * Venue: ECIR 2027
   * TL;DR: Training-free two-level listwise reranker uses the JEV decision model's expected relevance to score blocks within each document and then compare documents through their selected evidence.
   * Key techniques:
     - Inner stage jointly scores blocks within a document and selects original evidence by expected relevance (ER); outer stage uses the same model to compare documents via their evidence without propagating inner scores
     - Reaches nDCG@10 of 0.759 and 0.481 on TREC DL19 and DL23 document ranking, significantly beating leading-block and Qwen3-based selection
     - Cuts requests by 97.4% and input tokens by 57.3% on DL19 versus independent block scoring; ablations identify outer listwise comparison as the larger gain and support ER over most-likely-grade scoring
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (training-free method using the JEV decision model).
     - **Novelty: 7/10** — two-level listwise evidence selection and document comparison via expected relevance under a decision model.
     - **Fairness: 2/10** — no group-fairness or exposure analysis.
     - **Robustness: 7/10** — significant gains on two TREC DL collections with ablations, but relies on JEV API availability.
     - **Impact: 6/10** — ECIR 2027 training-free reranker with a 97.4% request reduction over independent block scoring.

15. **"I Don't Like That, Show Me Less": Why Adolescent's Attempts to Manage Personalization on Social Media Backfire, and How Design and Policy Can Support Them Better (Adolescent Personalization Controls)**
   * Affiliation: University of St. Gallen / University of Lausanne — *(Luka Bekavac, Alice Palmieri, Jannis Strecker-Bischoff, Simon Mayer, Aurelia Tamò-Larrieux)*
   * Link: [arxiv.org/abs/2612.30589](https://arxiv.org/abs/2612.30589)
   * Venue: CHI 2027
   * TL;DR: A mixed-methods workshop with 30 Swiss adolescents shows that raising algorithmic awareness does not yield effective feed diversification because explicit controls are hard to find and ordinary actions are read as engagement.
   * Key techniques:
     - 18 children (10–14) and 12 older adolescents (16–20) drew and discussed their filter bubbles, attempted to diversify preconfigured Instagram feeds, and took an algorithmic awareness scale before and after
     - Finds awareness rises on all dimensions yet children cannot locate explicit personalization controls and use actions such as commenting that recommenders read as engagement, inadvertently reinforcing the patterns they try to remove
     - Derives five design requirements and policy implications, arguing platforms should assess the practical usability of controls rather than mere availability
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code or dataset release; qualitative human-subjects study.
     - **Novelty: 7/10** — links increased algorithmic awareness to counterproductive control behavior in minors on live feeds.
     - **Fairness: 8/10** — centers user agency, filter bubbles and harmful exposure for a vulnerable minor group.
     - **Robustness: 6/10** — mixed-methods design with 30 participants, limited to one country and platform.
     - **Impact: 7/10** — CHI 2027 paper with direct implications for regulator-mandated personalization controls.

16. **Is it Explanation or Control? An Experimental Study of Counterfactual Explanations and User Control in News Recommender Systems (Explanation or Control)**
   * Affiliation: Jheronimus Academy of Data Science / Eindhoven University of Technology / University of Amsterdam — *(Fehmican Aydemir, Jasmin Kareem, Martijn C. Willemsen)*
   * Link: [arxiv.org/abs/2612.17106](https://arxiv.org/abs/2612.17106)
   * Venue: IUI 2027 (conditionally accepted)
   * TL;DR: A 2×2 user study with a custom NewsFlow news recommender disentangles counterfactual explanations from reading-history control to identify which drives user agency and satisfaction.
   * Key techniques:
     - Builds NewsFlow, a custom news recommender interface varying counterfactual explanations and reading-history control in a 2×2 between-subjects design
     - Evaluates individual and joint effects on user satisfaction, agency and perceived understanding with structural equation modelling
     - Isolates whether transparency or control drives better user outcomes and whether counterfactual explanations specifically support agency
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code or data available.
     - **Novelty: 6/10** — clean factorial separation of explanation and control mechanisms in a news recommender.
     - **Fairness: 5/10** — addresses transparency, user agency and filter-bubble concerns, but no demographic fairness audit.
     - **Robustness: 6/10** — controlled between-subjects user study with 18 pages plus 14-page appendix, bounded to a custom interface and one domain.
     - **Impact: 6/10** — IUI 2027 design guidance for explainable and controllable recommenders.

---

### Papers December 26

*Saturday, December 26, 2026. At 23:46 HKT all five `/list/<cat>/new` pages read "Showing new listings for Friday, 25 December 2026" (cs.IR 10 new / 5 cross / 18 replacement; 768 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window was live and on-topic. Seven genuinely new, strictly on-topic recommendation papers cleared the 5-paper floor with NO fallback / `date_list`; all were verified absent from the 1,395-ID master dedup set (README + both docs indexes + every monthly archive). WebSearch corroborated the gen-rec set; generic RAG, dense-retrieval, agent-memory, document-reranking and non-recommendation ranking work were excluded. **2 are open-source**: TDM / 2505.12283 (7/10, 61-file SIGIR 2025 repo with bundled data, logs and one-command scripts, no LICENSE) and FAERec / 2604.03688 (8/10, Apache-2.0 73-file SIGIR 2026 release with preprocessing, backbone and method code, bundled data and pretrained outputs), so By Opensource goes 333 -> 335. The 30-leaf mindmap adds TDM under Representation / Diffusion Generation and FAERec under Representation / Optimization & Scaling, and drops S2T-PO and AdaptTour (both 8/10), keeping all three layers (Decision 10 / Representation 16 / Feature 4). GenGR joins the README Beam Search keyword section and SARAF (DPO-tuned sequence augmentation) joins RL. Three replacement submissions — AgentApp / 2612.14827, TMGRec / 2612.21865 and UniMixer-V2 / 2612.34300 (bumped to `re-hit: 2`) — got `[Also published on 2026-12-26]` side notes instead of duplicates; other on-topic replacements already archived were skipped. Housekeeping archives `### Papers December 13`, leaving Dec 14 - Dec 26 date sections in reverse chronological order.*

1. **Generalizable Generative Recommendation with Relationship-Aware Code Indices (GenGR)**
   * Affiliation: Leiden University / National University of Singapore — *(Jujia Zhao, Xinyu Lin, Suzan Verberne, Zhaochun Ren)*
   * Link: [arxiv.org/abs/2612.40566](https://arxiv.org/abs/2612.40566)
   * Venue: arXiv preprint, cs.IR (submitted 24 Dec 2026)
   * TL;DR: Relationship-aware code indices order codebook entries by embedding proximity so neighborhood supervision and adaptive beam decoding share signal across related codes.
   * Key techniques:
     - Geometry-guided reindexing orders codes within each codebook so that index differences serve as a local proxy for embedding proximity, enabling efficient neighborhood construction
     - Neighborhood supervision assigns distance-based target weights to related codes while retaining the exact code as the primary target
     - Adaptive neighborhood decoding uses the same indices to redistribute next-code probabilities before beam expansion, with stronger adjustments when predictions are uncertain; yields consistent gains on unseen transitions between training-observed items
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available for GenGR; `github.com/westlake-repl/MicroLens` is only the benchmark dataset used in experiments
     - **Novelty: 8/10** — reframes codebook index ordering as a local proximity proxy shared by both supervision and beam decoding
     - **Fairness: 1/10** — no fairness or exposure analysis
     - **Robustness: 7/10** — unseen-transition evaluation plus three public benchmarks against multiple generative baselines
     - **Impact: 7/10** — clean SID decoding fix with direct relevance to beam-search generative recommendation

2. **Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation (LARS-NTB)**
   * Affiliation: East China Normal University / Anhui Normal University — *(Fengshi Zhang, Cong Xu, Xiyan Ding, Wei Zhang)*
   * Link: [arxiv.org/abs/2612.41137](https://arxiv.org/abs/2612.41137)
   * Venue: arXiv preprint, cs.IR/cs.AI (submitted 24 Dec 2026)
   * TL;DR: Separates token selection from token ordering via a Lasso-based shared-codebook sparse tokenizer (LARS) and Near-Tie Branch Balancing (NTB) to reduce prefix concentration.
   * Key techniques:
     - LARS tokenizer represents each item embedding as a sparse linear combination of vectors from one shared codebook, jointly estimating coefficients with Lasso so one of several highly correlated vectors is selected and complementary attributes remain available
     - All positions share one codebook, so each token denotes the same vector wherever it appears, enabling token reuse across positions in both autoregressive and parallel decoding
     - Near-Tie Branch Balancing (NTB) reorders selected vectors with their coefficients, preserving reconstruction while reducing concentration of frequent items under a few prefixes; +5.08% to +7.91% NDCG@10 in autoregressive and best mean NDCG@10 in parallel recommendation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 8/10** — decouples sparse token selection from prefix-determining token ordering over a single shared codebook
     - **Fairness: 2/10** — NTB mitigates head-item prefix concentration, though without an explicit fairness audit
     - **Robustness: 7/10** — evaluated across three datasets under both autoregressive and parallel decoding with category-transfer analysis
     - **Impact: 7/10** — principled shared-codebook SID design applicable to both sequential and parallel generative recommenders

3. **The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao Search (Scalpel Edit)**
   * Affiliation: Yuanbao Team, Tencent — *(Ganglin Bao, Dezhi Ye, Jiahao Cao, Aiting Liu, Chao Deng, Jie Liu, Haijin Liang, Haibo Shi, Jin Ma)*
   * Link: [arxiv.org/abs/2612.40698](https://arxiv.org/abs/2612.40698)
   * Venue: arXiv preprint, cs.IR (submitted 24 Dec 2026)
   * TL;DR: Regularized least-squares weight editing modifies a tiny fraction of an LLM ranker's weights to specialize on vertical queries while preserving general-query scores.
   * Key techniques:
     - Specifies which score gaps to change and which to preserve, fitting a regularized least-squares update to margins from satisfaction grades on vertical queries while penalizing changes to relative scores on separate reference queries
     - Leaves the inference-time document scoring procedure unchanged; in Vertical 1 edits only 0.158% of values in a 1.32B-parameter ranker for +4.90% PNR on target queries, -0.36% on general queries and 87.5% fewer estimated GPU-hours than full fine-tuning
     - Vertical 2 edits only the scoring head with candidate screening on four replay panels; a two-week online A/B test lifts expert-rated Good/Same/Bad by 14.4% and reduces the bad-case rate by 18.2%
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; proprietary Tencent Yuanbao Search ranker
     - **Novelty: 8/10** — margin-constrained sparse weight editing as an efficient alternative to full fine-tuning for LLM rankers
     - **Fairness: 1/10** — no fairness or exposure analysis; preservation is measured only against general-query score drift
     - **Robustness: 8/10** — two checkpoints, four replay panels, offline PNR and a two-week online A/B test with explicit general-query guardrails
     - **Impact: 8/10** — deployed vertical specialization in Tencent Yuanbao Search with large compute savings and online quality gains

4. **SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback (SARAF)**
   * Affiliation: National University of Singapore / Singapore Management University — *(Zixuan Li, Yunshan Ma, Lizi Liao, Tat-Seng Chua)*
   * Link: [arxiv.org/abs/2612.40880](https://arxiv.org/abs/2612.40880)
   * Venue: arXiv preprint, cs.IR (submitted 24 Dec 2026)
   * TL;DR: Model-agnostic LLM reasoning augmentation for short user sequences, with an AI labeler building a preference dataset that DPO uses to rank augmentation candidates.
   * Key techniques:
     - Extracts user and item features from textual context and generates augmented pseudo-interaction sequences through LLM reasoning
     - AI-based labeler ranks augmentation candidates for each raw sequence, forming a preference dataset used to improve augmentation quality via Direct Preference Optimization (DPO)
     - Aligns synthetic sequences with the downstream task signal; boosts state-of-the-art sequential recommendation models across multiple public datasets without modifying the target backbone
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 7/10** — task-aligned reasoning augmentation with DPO-tuned candidate selection rather than blind reverse-order pseudo interactions
     - **Fairness: 1/10** — no fairness or bias analysis
     - **Robustness: 7/10** — model-agnostic gains validated on multiple public datasets against existing augmentation baselines
     - **Impact: 7/10** — data-centric fix for short behavior sequences with clean integration into sequential recommenders

5. **RSE: Reasoning-Snapshot Multi-Embedding for E-Commerce Ad Video Representation (RSE)**
   * Affiliation: Zhejiang University / Alimama Tech, Taobao & Tmall Group of Alibaba — *(Jiajun Chen, Congcong Li, Liang Wu, Yiman Hu, Jian Xu, Bo Zheng, Yangyang Wu, Xiaoye Miao)*
   * Link: [arxiv.org/abs/2612.39830](https://arxiv.org/abs/2612.39830)
   * Venue: arXiv preprint, cs.IR/cs.AI (submitted 16 Nov 2026; announced 25 Dec 2026)
   * TL;DR: Reads snapshot embeddings at reasoning-chain boundaries as multi-granular ad-video retrieval vectors, merged by an instruction-only router and aligned with retrieval reward.
   * Key techniques:
     - Constructs EAV-Bench, a domain-specific e-commerce advertising video retrieval benchmark spanning four capability axes, nine sub-tasks and eleven dimensions
     - RSE reads snapshot embeddings at the boundaries of a structured reasoning chain, supervises each directly for retrieval, and lets an instruction-only router merge them into a single retrieval vector
     - Supervised routed snapshot training followed by reward-driven retrieval-reward alignment; +45.6% relative mean R@1 over Qwen3-VL-Embedding-8B on EAV-Bench, +4.6% search-tag HitRate@5 and +14.3% clicks on newly added tags in an industrial short-video advertising system
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — code and data stated to be released upon publication; no public repository yet
     - **Novelty: 7/10** — multi-granular snapshot supervision over a reasoning chain plus retrieval-reward alignment for ad-video embedders
     - **Fairness: 1/10** — no fairness or exposure analysis
     - **Robustness: 7/10** — nine-subtask benchmark plus offline and online industrial short-video advertising tests
     - **Impact: 7/10** — Alibaba industrial e-commerce ad retrieval resource and benchmark with deployed hit-rate and click gains

6. **Addressing Missing Data Issue for Diffusion-based Recommendation (TDM)**
   * Affiliation: University of Science and Technology of China / The Hong Kong Polytechnic University — *(Wenyu Mao, Zhengyi Yang, Jiancan Wu, Haozhe Liu, Yancheng Yuan, Xiang Wang, Xiangnan He)*
   * Link: [arxiv.org/abs/2505.12283](https://arxiv.org/abs/2505.12283)
   * [Also published on 2026-12-29] — re-hit: 1
   * Venue: SIGIR 2025; arXiv preprint, cs.IR (v2 announced 24 Dec 2026)
   * TL;DR: Simulates extra missing interactions via dual-side Thompson sampling so diffusion recommenders learn to extrapolate through genuinely missing data under consistency regularization.
   * Key techniques:
     - Dual-side Thompson Sampling draws from two probability models exploiting item continuity and sequence stability to strategically remove additional items from observed sequences
     - Edited sequences serve as guidance for the diffusion model, with consistency regularization teaching the model to handle unpredictable missing data by extrapolation rather than error-prone imputation
     - Implemented under denoising diffusion implicit models (DDIM) to accelerate the reverse process; supported by extensive experiments and theoretical analysis
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [github.com/maowenyu-11/TDM](https://github.com/maowenyu-11/TDM) with 61 files, 5 Python sources (TDM.py, diffusion.py, Modules.py), bundled npz datasets for three benchmarks, training/eval logs and requirements.txt with one-command launch, but a 4-line README, no LICENSE and no tests
     - **Novelty: 7/10** — turns missing-data uncertainty into a controllable data-augmentation signal for diffusion recommendation
     - **Fairness: 1/10** — no fairness or bias analysis
     - **Robustness: 8/10** — explicitly targets missing-data robustness with consistency regularization, theory and multi-dataset experiments
     - **Impact: 7/10** — SIGIR 2025 diffusion-recommendation paper with reproducible public code

7. **Fusion and Alignment Enhancement with Large Language Models for Tail-item Sequential Recommendation (FAERec)**
   * Affiliation: Northeastern University, China / The Hong Kong University of Science and Technology / Singapore University of Technology and Design — *(Zhifu Wei, Yizhou Dang, Guibing Guo, Chuang Zhao, Zhu Sun)*
   * Link: [arxiv.org/abs/2604.03688](https://arxiv.org/abs/2604.03688)
   * [Also published on 2026-12-29] — re-hit: 1
   * Venue: SIGIR 2026; arXiv preprint, cs.IR/cs.AI (v2 announced 24 Dec 2026)
   * TL;DR: Adaptive gating plus dual-level item/feature alignment fuses LLM semantics with ID collaborative signals under a curriculum scheduler to improve tail-item sequential recommendation.
   * Key techniques:
     - Adaptive gating mechanism dynamically fuses ID and LLM-derived item embeddings to enrich sparsely interacted tail items
     - Dual-level alignment combines item-level contrastive correspondences with feature-level correlation constraints between the ID and LLM embedding spaces to resolve structural inconsistency
     - Curriculum learning scheduler delays the harder feature-level objective; validated across three datasets and multiple SR backbones (SASRec, FMLP-Rec, LRURec)
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — Apache-2.0 [github.com/ZhifuWei/FAERec](https://github.com/ZhifuWei/FAERec) with 73 files, 17 Python sources across preprocessing, backbone and FAERec, bundled datasets, pretrained weights and logs, plus a detailed Readme.md with run commands and hosted LLM embeddings (no CI/tests)
     - **Novelty: 7/10** — couples adaptive ID/LLM gating with item- and feature-level structural alignment for long-tail items
     - **Fairness: 2/10** — targets long-tail item exposure implicitly, without a formal fairness audit
     - **Robustness: 7/10** — three datasets and three SR backbones; v2 corrects LLMInit Table 2 and Beauty group-wise Hit@10 Figure 4
     - **Impact: 7/10** — SIGIR 2026 accepted paper with a complete licensed reproduction package

---

### Papers December 23

*Wednesday, December 23, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read "Showing new listings for Wednesday, 23 December 2026" (cs.IR 12 new / 14 cross / 27 replacement; 906 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window was live and on-topic. Seven genuinely new, strictly on-topic recommendation papers cleared the 5-paper floor with NO fallback / `date_list`; all were verified absent from the 1,312-ID master dedup set (README + both docs indexes + every monthly archive). WebSearch corroborated the gen-rec set; generic RAG, dense-retrieval, agent-memory, document-reranking and non-recommendation ranking work were excluded. **1 is open-source**: B2B-Parts-Rec / 2612.36801 (9/10, GPL-3.0 licensed 2,987-file KDD 2027 dataset-and-benchmark release with 56 Python sources, nine sequential-rec baseline suites, HPO and stability scripts, FASER hybrid re-ranking, the anonymized dataset bundled in-repo plus a Zenodo DOI and a detailed README mapping paper sections to scripts), so By Opensource goes 332 -> 333. The 30-leaf mindmap adds B2B-Parts-Rec under Representation / Frameworks & Benchmarks and drops Old Histories New Catalogs (8/10), keeping all three layers (Decision 12 / Representation 14 / Feature 4). One replacement submission — UniMixer-V2 / 2612.34300 — got a `[Also published on 2026-12-23]` side note with `re-hit: 1` instead of a duplicate; other on-topic replacements already archived (2510.21242, 2507.06121, 2609.02062, 2601.20199, 2606.27684) were skipped. Housekeeping archives `### Papers December 12`, leaving Dec 13 - Dec 23 date sections in reverse chronological order.*

1. **SIGER: Scale-aware Identifiers for Generative Recommendation (SIGER)**
   * Affiliation: University at Buffalo / Amazon — *(Peiyao Xiao, Juan Zha, Zheng Li, Huiyuan Chen, Chaosheng Dong, Xiaoyu Lu, Kaiyi Ji, Haiyang Zhang)*
   * Link: [arxiv.org/abs/2612.36146](https://arxiv.org/abs/2612.36146)
   * Venue: arXiv preprint, cs.IR/cs.AI/cs.LG (submitted 22 Dec 2026)
   * TL;DR: Scale-aware residual quantization subtracts each codeword with its projection magnitude to yield orthogonal minimum-norm residuals, and quantile magnitude tokens cut SID collisions from 5.26% to 0.04%.
   * Key techniques:
     - Scale-aware Residual Quantization (SRQ) computes projection magnitudes along the selected codeword and subtracts the codeword scaled accordingly, producing orthogonal, minimum-norm residuals and avoiding redundant decomposition across hierarchical levels
     - Quantile-based discretization of the continuous magnitudes into magnitude tokens, combined with codeword tokens into Scale-aware Identifiers (SIGER) for autoregressive generation
     - Compatible with two-stage training, unified tokenizer-recommender training and LLM-based post-training; improves two-stage baselines by up to 9.6% Recall@5 and 9.9% NDCG@5, unified baselines by up to 8.0% Recall@10 on Pet, and best Office performance in the LLM-based setting
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 8/10** — reframes residual quantization as scale-aware orthogonal projection and adds discretized magnitude tokens to the SID vocabulary
     - **Fairness: 1/10** — no fairness or exposure analysis
     - **Robustness: 7/10** — collision analysis plus 2-level and code-only ablations across Beauty, Pet and Office under three training regimes
     - **Impact: 8/10** — Amazon-authored tokenizer fix with direct applicability to production generative recommendation SID construction

2. **PMFlow: Personalized Flow Matching with Dual Preference Dynamics for Sequential Recommendation (PMFlow)**
   * Affiliation: Texas A&M University — *(Chengkai Liu, Jianling Wang, Kai Yin, Lingfeng Shi, James Caverlee)*
   * Link: [arxiv.org/abs/2612.37739](https://arxiv.org/abs/2612.37739)
   * Venue: arXiv preprint, cs.IR (submitted 22 Dec 2026)
   * TL;DR: Flow-matching sequential recommender initialized from a history-derived personalized prior and split into separate long-term and short-term preference flows.
   * Key techniques:
     - Personalized Prior derived from the user's interaction history replaces random-noise initialization, shortening the probability-transport trajectory
     - Multi-Flow Architecture disentangles conflicting preference dynamics into a Global Preference Flow for stable long-term taste and an Instant Interest Flow for volatile context-driven transitions
     - Inference-time fusion of the two flows balances historical consistency with immediate context; beats discriminative, diffusion-based and flow-based baselines on four benchmarks
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 8/10** — history-anchored flow prior plus explicit dual-flow decomposition of stable vs. volatile preferences
     - **Fairness: 1/10** — no fairness or bias analysis
     - **Robustness: 7/10** — consistent gains over three baseline families on four benchmark datasets
     - **Impact: 7/10** — clean generative-rec formulation with strong academic grounding, though no industrial deployment evidence

3. **MINT: Improving Both Active and New Shopping Mission Engagement with Lightweight Interest Modeling (MINT)**
   * Affiliation: Etsy Inc. — *(Hao Xu, Siyun Wang, Yuqing Pan, Harshal Chaudhari, Kailin Weng)*
   * Link: [arxiv.org/abs/2612.35836](https://arxiv.org/abs/2612.35836)
   * Venue: WSDM 2027; arXiv preprint, cs.IR/cs.LG (submitted 22 Dec 2026)
   * TL;DR: A lightweight DIN-based mission-aware interest network grows new shopping interests and boosts active-mission engagement without expensive sequential ranking components.
   * Key techniques:
     - Taxonomy-level multi-head interest representation captures diverse user interests, with time-aware interest evolution via recency embeddings
     - Parallel interest towers over heterogeneous user activity histories and gated active- and new-mission engagement heads
     - Deployed in production at Etsy; lifts both active and new mission engagement at serving latency and cost comparable to a Wide&Deep baseline with last-N interaction embeddings
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; proprietary Etsy production system
     - **Novelty: 6/10** — practical multi-mission extension of DIN with taxonomy-level and recency-aware interest towers
     - **Fairness: 2/10** — no fairness analysis; novelty/inspiration is framed around customer lifetime value
     - **Robustness: 8/10** — offline and online experiments plus production deployment with latency/cost parity
     - **Impact: 8/10** — WSDM 2027 industrial paper deployed at Etsy with dual engagement gains at no extra serving cost

4. **Large Decision Model and JEV as Recommender System: A Diagnostic Perspective (LDM-as-Rec)**
   * Affiliation: UC San Diego / Adobe Research — *(Sheldon Yu, Junda Wu, Hanling Wang, Zhouhang Xie, Zhendong Chu, Zhenwei Tang, Sizhe Zhou, Qianqian Tong, Sungchul Kim, Julian McAuley, Jiawei Han, Tong Yu)*
   * Link: [arxiv.org/abs/2612.36042](https://arxiv.org/abs/2612.36042)
   * Venue: arXiv preprint, cs.AI (submitted 22 Dec 2026)
   * TL;DR: Diagnoses three Large Decision Models including Jev as zero-shot answer-probability rankers for sequential, conversational and generative recommendation, mapping where to trust them and where they break.
   * Key techniques:
     - Reads answer probabilities instead of generating text, making Large Decision Models fast zero-shot rankers across sequential, conversational and generative recommendation
     - Compares three decision interfaces against trained recommenders, text retrievers and LLM prompting, then ablates item popularity, candidate order, context, item titles and stated dislikes
     - Beats baselines on all three dialogue datasets but exhibits known-title reliance, first-candidate listwise bias and only partial obedience to stated dislikes
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; diagnostic study of third-party/proprietary decision models
     - **Novelty: 7/10** — systematic decision-interface diagnosis of probability-scoring decision LLMs as zero-shot recommenders
     - **Fairness: 4/10** — diagnoses popularity dependence and stated-dislike compliance, though without a mitigation method
     - **Robustness: 7/10** — controlled ablations over popularity, order, context, titles and dislikes expose concrete failure modes
     - **Impact: 7/10** — actionable reliability guidance from UC San Diego and Adobe Research for deploying decision models in recommendation pipelines

5. **CoRePo: Co-optimized Refinement Poisoning Attacks on Sequential Recommenders (CoRePo)**
   * Affiliation: Zhejiang University of Technology / RMIT University — *(Tao Jin, Guohao Wang, Zhengwei Gu, Zeyu Wang, Songtao Peng, Shanqing Yu, Qi Xuan, Xin Zheng)*
   * Link: [arxiv.org/abs/2612.36097](https://arxiv.org/abs/2612.36097)
   * Venue: arXiv preprint, cs.LG (submitted 22 Dec 2026)
   * TL;DR: Co-optimizes surrogate generator training and controlled candidate refinement to craft realistic, diverse poisoning profiles that lift target-item HR@10 by 48.81% with only 10% observable users.
   * Key techniques:
     - Preference-Constrained Target Generation Optimization jointly trains the generator with the recommendation objective and a relaxed band-constrained attack objective, avoiding distorted preference structure
     - Controlled Candidate Refinement combines inter-sequence frequency penalization, representation-distance reranking and target-aware validity filtering to prevent homogeneous poisoning profiles
     - With 10% of user sequences observable, achieves a 48.81% average relative improvement in target-item HR@10 over the strongest baseline across three real-world datasets with marginal impact on genuine users
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 7/10** — co-optimized attack generator with band-constrained objectives and diversity-aware candidate refinement
     - **Fairness: 2/10** — adversarial attack whose goal is to manipulate recommendations, despite measuring low collateral damage
     - **Robustness: 8/10** — evaluates attack stealthiness and genuine-user impact across three real-world datasets under a realistic 10% observability budget
     - **Impact: 6/10** — raises the bar for sequential-recommender poisoning threats, useful for red-teaming but without a proposed defense

6. **B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems (B2B-Parts-Rec)**
   * Affiliation: University of Parma / University of Klagenfurt — *(Francesca Stefano, Francesco Zanichelli, Dietmar Jannach)*
   * Link: [arxiv.org/abs/2612.36801](https://arxiv.org/abs/2612.36801)
   * Venue: KDD 2027, Datasets and Benchmarks Track; arXiv preprint, cs.IR (submitted 22 Dec 2026)
   * TL;DR: First public large-scale B2B industrial procurement recommendation dataset (24,512 orders, 285,919 order lines over six years) with an analysis pipeline, reproducible sequential-rec evaluation and an opensource FASER hybrid re-ranker.
   * Key techniques:
     - Anonymized six-year B2B transaction dataset from industrial food-and-beverage manufacturing, characterized by strong popularity skew, seasonality and 74.47% repeat purchases, archived on Zenodo (DOI 10.5281/zenodo.19492687)
     - Reproducible evaluation framework for sequential recommendation with a repeat-aware baseline and two complementary protocols, plus nine baseline model suites (BERT4Rec, FDSA, FPMC, GRU4Rec, NARM, NextItNet, POPULARITY, RepeatNet, SASRec)
     - FASER (Feature-Augmented Sequential Ranking) proof-of-concept two-stage SASRec + LightGBM re-ranker encoding B2B-specific machine compatibility and purchase recency
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — GPL-3.0 licensed [github.com/Infraste03/B2B-Parts-Rec](https://github.com/Infraste03/B2B-Parts-Rec) with 2,987 files, 56 Python sources, the bundled dataset, graph preprocessing, analysis scripts, nine baseline/HPO/stability suites, FASER re-ranking, requirements.txt and a detailed README mapping paper sections to scripts (no CI/tests)
     - **Novelty: 7/10** — first public real-world B2B procurement benchmark that surfaces repeat-dominance and machine-compatibility structure absent from B2C data
     - **Fairness: 2/10** — no fairness analysis; focus is domain characterization and benchmark reproducibility
     - **Robustness: 8/10** — two evaluation protocols, repeat-aware baseline, HPO and stability checks across nine sequential models with fully public data and code
     - **Impact: 8/10** — KDD 2027 Datasets and Benchmarks paper that opens an underexplored B2B recommendation domain with a complete public resource

7. **Community-Grounded Memory: Cold-Start Personalization for LLM Assistants from User Attributes (CGM)**
   * Affiliation: University of Illinois Urbana-Champaign / Amazon.com — *(Miri Liu, Aditya Agrawal, Aman Singh Thakur, Alwarappan Nakkiran, Huilin Lu)*
   * Link: [arxiv.org/abs/2612.36431](https://arxiv.org/abs/2612.36431)
   * Venue: arXiv preprint, cs.CL (submitted 22 Dec 2026)
   * TL;DR: Predicts a cold-start user's opinions from first-contact attributes via a decoupled community prior and injects them as short natural-language memory into an e-commerce assistant.
   * Key techniques:
     - Community-grounded prior learns attribute-to-opinion mappings from a separate community that already expresses those opinions, decoupled from the assistant so the recipe ports across assistants and corpora
     - Injects the predicted opinion as a short natural-language memory conditioning the reply from the very first interaction, with a label-free heuristic flagging in advance where the prior helps
     - Blinded LLM-judge panel prefers CGM over a no-memory baseline 93% of the time and significantly over a strong attribute-only baseline on real first-turn production e-commerce assistant questions, behind a group-privacy floor
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 7/10** — decoupled community-grounded opinion prior turned into portable cold-start natural-language memory
     - **Fairness: 5/10** — explicitly enforces a group-privacy floor and a label-free applicability check, though no distributional fairness audit
     - **Robustness: 7/10** — blinded LLM-judge evaluation against no-memory and attribute-only baselines on real production first-turn questions
     - **Impact: 7/10** — UIUC/Amazon cold-start personalization recipe with concrete production e-commerce assistant evidence

---
### Papers December 22

*Tuesday, December 22, 2026. At 23:47 HKT all five `/list/<cat>/new` pages read "Showing new listings for Tuesday, 22 December 2026" (cs.IR 28 new / 19 cross / 18 replacement; 1,774 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window was live and strongly on-topic. Sixteen genuinely new, strictly on-topic recommendation papers cleared the 5-paper floor with NO fallback / `date_list`; all were verified absent from the 1,383-ID master dedup set (README + both docs indexes + every monthly archive). WebSearch corroborated the gen-rec set; generic RAG, dense-retrieval, agent-memory and non-recommendation ranking work were excluded. **6 are open-source**: DualSpec / 2612.34193 (9/10, MIT-licensed 139-file RecBole implementation with 82 Python sources, three model backbones, configs and scripts), S2T-PO / 2612.35210 (8/10, MIT 42-file KDD 2027 release with 31 Python sources, configs, docs and Zenodo artifact), CVGR2 / 2612.35385 (8/10, MIT 53-file PyTorch reference with 37 Python sources and ten configs), Old Histories, New Catalogs / 2612.34130, When Historical Labels Are Still Pending / 2612.33828 and AdaptTour / 2612.34647 (all 8/10, complete licensed reproduction packages), so By Opensource goes 326 -> 332. The advertised `happystander/DG-HCA--official` repo is a two-file 'code will be released shortly' placeholder and scores 0/10. The 30-leaf mindmap adds DualSpec, S2T-PO, CVGR2, Old Histories New Catalogs, Search-Onset Label Audit and AdaptTour, and drops DEGET (7/10), MosaicRec and GReCF (both 8/10) plus RPCBench, AlignGPR and RecUQ (all 9/10), with all three layers surviving (Decision 12 / Representation 13 / Feature 5). DiffROS joins the README Beam Search keyword section; DG-HCA, S2T-PO and Preference Optimization for LLM-Native Music Recommendation join RL. One replacement submission — FaithProfile-Bench / 2612.28814 — got a `[Also published on 2026-12-22]` side note with `re-hit: 1` instead of a duplicate; other on-topic replacements already archived were skipped. Housekeeping archives `### Papers December 11`, leaving Dec 12 - Dec 22 date sections in reverse chronological order.*

1. **DG-HCA: Dual-Granularity Hierarchical Credit Assignment for Generative Recommendation (DG-HCA)**
   * Affiliation: Harbin Institute of Technology, Shenzhen — *(Yuqi Lu, Jiayuan Ma, Jiajun Sun, Chenrui Wang, Jianrui Shi, Jing Li)*
   * Link: [arxiv.org/abs/2612.34367](https://arxiv.org/abs/2612.34367)
   * Venue: ICLR 2027; arXiv preprint, cs.IR/cs.AI/cs.CL (submitted 21 Dec 2026)
   * TL;DR: Hierarchical credit assignment grounds RL in constrained beam-search retrieval feedback and splits credit between reasoning trajectories and individual SID-action decisions.
   * Key techniques:
     - Ranking-Driven Reasoning Credit evaluates each explicit reasoning trajectory by the retrieval quality of its Constrained Beam Search output
     - Target-Path SID Credit performs relative credit assignment over hierarchical decisions along the ground-truth SID path, avoiding the prefix/suffix credit conflicts of sequence-level advantages
     - Target-Path Recovery adds supervision when beam search deviates from the target SID; best NDCG@10 on all three Amazon datasets
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available — `github.com/happystander/DG-HCA--official` is a two-file LICENSE + README placeholder reading 'The code will be released shortly'
     - **Novelty: 8/10** — dual-granularity credit that aligns RL signal with hierarchical SID structure and constrained beam-search feedback
     - **Fairness: 1/10** — no demographic or exposure-fairness analysis
     - **Robustness: 7/10** — three public Amazon datasets with ablations on SID-level credit and Target-Path Recovery
     - **Impact: 8/10** — accepted at ICLR 2027; addresses a core RL credit-assignment failure in reasoning-based generative recommendation

2. **From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation (S2T-PO)**
   * Affiliation: City University of Hong Kong / Kuaishou Technology — *(Kaifeng Guo, Yu Rong, Yukang Liang, Jingtong Gao, Wenlin Zhang, Xialong Liu, Peng Jiang, Qingpeng Cai, Xiangyu Zhao)*
   * Link: [arxiv.org/abs/2612.35210](https://arxiv.org/abs/2612.35210)
   * Venue: KDD 2027; arXiv preprint, cs.IR (submitted 21 Dec 2026)
   * TL;DR: Session-to-Token Policy Optimization traces each SID token's contribution to long-term page value, replacing uniform outcome rewards with pathwise token credit and deploying at Kuaishou ads.
   * Key techniques:
     - Pathwise credit assignment traces how each token in an item's Semantic ID contributes to the estimated long-term value of a page, preserving page-level advantage while separating token decisions
     - Post-training framework S2T-PO lifts Total Reward by 2.38%–3.94% on three KuaiSim benchmarks and Exit Page by 1.69%–3.46% on two Agent4Rec benchmarks
     - Seven-day Kuaishou A/B raised advertiser value +2.56% (mini-games) and +9.36% (novel reader); fully deployed since Sep 2026 serving 300M+ ad retrieval requests/day
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — MIT-licensed 42-file `github.com/Applied-Machine-Learning-Lab/KDD2027-S2TPO` with 31 Python sources, paper configs, agent4rec integration, data contract docs, requirements and Zenodo 25488510 artifact; datasets not bundled
     - **Novelty: 8/10** — pathwise session-to-token credit assignment tailored to hierarchical SID token decisions
     - **Fairness: 1/10** — no demographic or exposure-fairness study
     - **Robustness: 8/10** — five simulator benchmarks plus a seven-day production A/B and full-scale deployment
     - **Impact: 9/10** — accepted at KDD 2027 and fully deployed at Kuaishou across 300M+ daily ad retrieval requests

3. **Exploiting Complementary Item Information for Generative Recommendation (CVGR²)**
   * Affiliation: Central South University / Independent Researcher — *(Zhongjin Zhang, Cong Fu, Jiazhi Xia)*
   * Link: [arxiv.org/abs/2612.35385](https://arxiv.org/abs/2612.35385)
   * Venue: arXiv preprint, cs.IR (submitted 21 Dec 2026)
   * TL;DR: CVGR² combines multiple independently built SID views with dense item features and a history-aware re-ranker, trained with Learn-Before-Fuse to prevent easy signals from crowding out complementary pathways.
   * Key techniques:
     - Multiple independently constructed Semantic ID views (behavior, text, transition graph) plus dense representations to recover quantization loss
     - Interleaved Temporal-View (ITV) encoder with separate prediction spaces and decoders, followed by a history-aware re-ranker fusing generation evidence with learned item-level relevance
     - Learn-Before-Fuse (LBF) establishes complementary predictive capabilities before introducing readily exploitable signals; +23.06% mean Recall@10 across ten public datasets
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — MIT-licensed 53-file `github.com/FuCongResearchSquad/CVGR2` with 37 Python sources, ten per-dataset configs, framework diagram, dataset README and Hugging Face ReSID dataset; code released with paper
     - **Novelty: 8/10** — multi-view SID generation with interleaved temporal-view interaction plus a Learn-Before-Fuse curriculum
     - **Fairness: 1/10** — no fairness or bias analysis
     - **Robustness: 8/10** — controlled experiments across ten public datasets with component ablations
     - **Impact: 7/10** — clean, reproducible multi-view SID recipe with strong average Recall@10 gains

4. **Diffusion Generative Retrieval of Ordered Slates (DiffROS)**
   * Affiliation: Meta — *(Saeid Allahdadian)*
   * Link: [arxiv.org/abs/2612.31790](https://arxiv.org/abs/2612.31790)
   * Venue: arXiv preprint, cs.LG (submitted 19 Dec 2026)
   * TL;DR: DiffROS transposes the diffusion axis from identifier levels of one item to slate positions, denoising a full-slate canvas in parallel at each SID level with constant decoding depth.
   * Key techniques:
     - Denoises a full-slate canvas with one slot per position, predicting all slots in parallel at each identifier level conditioned on the request and lower levels of all slots
     - Shows standard modular offline objectives are additive in expectation, so ranking by marginals already maximizes them; diagnoses where beam-searched autoregressive decoding is suboptimal
     - With duplicate handling on a 100-item slate, recovers more targets than the strongest autoregressive decoder with no-repeat mask in 12 forward passes instead of 300 (3 passes vs 300 without duplicate prevention)
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available
     - **Novelty: 9/10** — transposes diffusion from within-item SID levels to cross-slot slate generation with constant decoding depth
     - **Fairness: 1/10** — no fairness analysis
     - **Robustness: 6/10** — extensive decoder comparisons and duplicate-handling analysis, but limited to controlled generative-retrieval settings
     - **Impact: 7/10** — Meta work offering a principled alternative to autoregressive beam decoding for whole-slate generative retrieval

5. **Preference Optimization for LLM-Native Music Recommendation**
   * Affiliation: Meta Platforms — *(Yihan Wu, Longfei Yun, Zhuosheng Liu, Ziyun Xu, Fei Liu, Xuexin Ren, Yiting Kong, Mingze Gao, Guohao Xiao, Pengfei Wang, Xiangjun Fan, Wenjie Fu, Hong Yan, Haoran Liu, Junfeng Pan)*
   * Link: [arxiv.org/abs/2612.34227](https://arxiv.org/abs/2612.34227)
   * Venue: arXiv preprint, cs.AI (submitted 21 Dec 2026)
   * TL;DR: Under extreme reward sparsity in industrial SID-based music recommendation, DPO outperforms GRPO and SDPO from a shared SFT anchor at 7–16x lower training cost, with entropy/rollout diagnostics explaining the on-policy failure.
   * Key techniques:
     - Casts next-music recommendation for content creation as autoregressive generation over discrete Semantic IDs with a Llama-3.2-3B backbone
     - Compares DPO, GRPO and SDPO from a shared SFT anchor on an industrial platform with hundreds of millions of users; only DPO improves at the decision-critical end, holding under an alternate SID codebook
     - Direct entropy and rollout-diversity measurements show the low-entropy SFT anchor samples distinct but reward-indistinguishable rollouts, collapsing GRPO group advantages and SDPO teacher separation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available
     - **Novelty: 7/10** — controlled industrial comparison of preference-optimization recipes with a mechanistic rollout-diversity diagnosis
     - **Fairness: 1/10** — no fairness analysis
     - **Robustness: 8/10** — hundreds-of-millions-of-users platform and two independent SID codebooks
     - **Impact: 8/10** — actionable Meta production finding that simple DPO is a stronger default than on-policy RL for sparse-reward generative recommendation

6. **MemVista: Domain-Adaptive User Memory Evolution for LLM Recommendation Agents (MemVista)**
   * Affiliation: Institute of Automation, Chinese Academy of Sciences / JD.com — *(Ziyi Ni, Wangzi Yao, Zhiyu Pan, Zhiwei Fang, Changping Peng, Ching Law)*
   * Link: [arxiv.org/abs/2612.34311](https://arxiv.org/abs/2612.34311)
   * Venue: arXiv preprint, cs.CL/cs.IR (submitted 21 Dec 2026)
   * TL;DR: MemVista learns domain-specific memory facets from recommendation errors so compact user memories retain the distinctions that actually matter for downstream recommendations.
   * Key techniques:
     - Memory facets configure evidence extraction and profile synthesis while the recommendation prompt stays fixed and never sees the facets
     - Learns facets automatically from target-aware recommendation errors across twelve domains and six backbones, matched on profile token budget and total facet-bank size
     - With GLM, beats pooled-error facets by +4.4pp and shuffled facets by +5.8pp; target-aware diagnosis gains +10.7pp over correctness-only and +9.0pp over target-ablated adaptive facets
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available
     - **Novelty: 8/10** — treats domain-adaptive memory content selection as a recommendation-learning target rather than a fixed summarization prior
     - **Fairness: 3/10** — improves representation fidelity of user histories, but no demographic fairness evaluation
     - **Robustness: 8/10** — twelve domains, six backbones, storage-matched controls and a blinded length-controlled memory exchange
     - **Impact: 7/10** — practical memory-evolution layer for LLM recommendation agents

7. **Scaling Sequential Recommendation to Large Catalogs via Importance-Resampled Negatives**
   * Affiliation: Amazon — *(Gezheng Wen, Michael Cancino, Raviteja Anantha, Melissa Cha, Layne C. Price)*
   * Link: [arxiv.org/abs/2612.31943](https://arxiv.org/abs/2612.31943)
   * Venue: arXiv preprint, cs.IR (submitted 19 Dec 2026)
   * TL;DR: Pool-and-resample scores a large candidate pool without backpropagation and draws importance-resampled hard negatives, approximating full-softmax training at under a quarter of its time.
   * Key techniques:
     - At each step scores a large candidate pool without backpropagating through it, then samples negatives via importance resampling to form an importance-weighted full-softmax approximation
     - Rank-band proposal blends broad pool coverage with a small mass of hard negatives, matching the Recall@20 of score-proportional resampling while staying stable across learning rates
     - On OTTO (1.86M items) and MegaMarket (1.66M items), improves Recall@20 by 18% and 32% over tuned gBCE and by 4–5% over full softmax with <1/4 training time
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available
     - **Novelty: 7/10** — pool-and-resample importance-weighted negative sampling with a rank-band proposal for million-item catalogs
     - **Fairness: 1/10** — no fairness analysis
     - **Robustness: 8/10** — two million-scale e-commerce catalogs compared against tuned gBCE, top-k selection and full softmax
     - **Impact: 7/10** — Amazon engineering recipe that makes near-full-softmax quality practical at large catalog scale

8. **DualSpec: Joint Spectral Inversion and Distillation for LLM-enhanced Sequential Recommendation (DualSpec)**
   * Affiliation: University of Chinese Academy of Sciences — *(Zesheng Li, Yudian Wang, Chengchang Pan, Honggang Qi)*
   * Link: [arxiv.org/abs/2612.34193](https://arxiv.org/abs/2612.34193)
   * Venue: arXiv preprint, cs.IR (submitted 21 Dec 2026)
   * TL;DR: A linear teacher jointly predicts the next item and reconstructs full-rank frozen LLM embeddings before compression, then distills its context-dependent rankings into a compact sequential student.
   * Key techniques:
     - Closed-form zero-diagonal linear teacher shares coefficients for recency-weighted next-item prediction and full-rank text reconstruction, scaled via matrix-free streaming Woodbury-PCG
     - K-fold out-of-fold ranking distillation into a compact neural student (SASRec/GRU4Rec/BERT4Rec) with catalog-covering synthetic two-item histories; DualSpec-Lite needs no teacher neighbor table at inference
     - Restricting the teacher to the leading 128 of 3,072 principal components cuts long-tail NDCG@10 by 11.3% (Beauty) and 5.4% (Toys); combined scores improve NDCG@10 by 71.6%–89.5% over strongest baselines
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — MIT-licensed 139-file `github.com/LIZESHENG13/DualSpec` with 82 Python sources, full RecBole integration (three DualSpec backbones and configs), scae_solver Woodbury-PCG, eval diagnostics, scripts and full result tables
     - **Novelty: 8/10** — joint spectral inversion before dimensionality reduction plus out-of-fold ranking distillation for LLM-enhanced sequential rec
     - **Fairness: 2/10** — long-tail and rare-item analysis, but no demographic fairness evaluation
     - **Robustness: 8/10** — three Amazon categories plus Yelp, three independent seeds with NDCG@10 std ≤ 0.0005, and student/teacher ablations
     - **Impact: 8/10** — large, well-diagnosed gains with a complete reproducible release

9. **UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders**
   * Affiliation: Kuaishou Technology — *(Mingming Ha, Jianxi Feng, Linxun Chen, Lei Liang, Guanchen Wang, Zhaojie Liu, BaoLin Ye, Xiao Liang, Yanan Niu, Han Li, Wenwu Ou)*
   * Link: [arxiv.org/abs/2612.34300](https://arxiv.org/abs/2612.34300)
   * [Also published on 2026-12-26] — re-hit: 2

   * Venue: arXiv preprint, cs.IR (submitted 21 Dec 2026)
   * TL;DR: UniMixer-V2 unifies feature interaction and sequence modeling inside a single relaxed mixer module with user-side computation sharing, co-scaling both axes at production traffic.
   * Key techniques:
     - Normalized UniMixer (nUniMixer) relaxes constraints on global and local mixing matrices; nUniMixer-Seq co-scales feature interaction and sequence modeling within one module
     - UI-nUniMixer-Seq shares user-side computation, delivering 4–5x higher QPS per machine than nUniMixer-Seq, alongside a Dual-Axis Heterogeneous Mixer (DAHM) for global element-wise mixing
     - Kuaishou online A/B: ad delivery cumulative active days +4.775% with no extra inference GPUs; push notification DAU +0.063% with only +9% inference resources
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available for UniMixer-V2 (`github.com/salmon1802/UniRank` is a separate prior benchmark)
     - **Novelty: 7/10** — unified normalized mixer co-scaling sequential and non-sequential feature axes with user-side sharing
     - **Fairness: 1/10** — no fairness analysis
     - **Robustness: 8/10** — multiple offline tasks and online A/B scenarios at Kuaishou
     - **Impact: 8/10** — deployed across Kuaishou ads and push with large efficiency and engagement gains

10. **Beyond the Click Path: Cross-Entry Order Supervision for Conversion Rate Prediction (CEOS)**
   * Affiliation: Meituan — *(Shuli Wang, Yinhua Zhu, Haitao Wang, Xingxing Wang)*
   * Link: [arxiv.org/abs/2612.33820](https://arxiv.org/abs/2612.33820)
   * Venue: WSDM 2027 Short Paper; arXiv preprint, cs.IR (submitted 21 Dec 2026)
   * TL;DR: CEOS turns un-clicked cross-entry orders into positive CVR supervision via an auxiliary head coupled by a decomposition-consistency loss, then drops the head to keep serving unchanged.
   * Key techniques:
     - Auxiliary head trained on un-clicked exposures captures cross-entry orders that click-space losses truncate to negatives, coupled to the click path by a decomposition-consistency loss
     - Head is discarded at inference so serving score stays inside the click space with zero added serving cost
     - On business A (HoME), pCVR AUC rises 0.7812 → 0.7874 and calibration deviation falls 2.43% → 1.48%; one-week online A/B lifts revenue 2.3–4.1% and attributed GMV 3.8–6.6% across three businesses
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available
     - **Novelty: 7/10** — cross-entry order supervision that expands the training label space without changing the serving score
     - **Fairness: 1/10** — no fairness analysis
     - **Robustness: 8/10** — three business lines, calibration diagnostics and a one-week online A/B
     - **Impact: 7/10** — accepted at WSDM 2027 and directly applicable to multi-entry industrial ranking and billing

11. **Old Histories, New Catalogs: Diagnosing Target Reachability in Dormant Recommendation**
   * Affiliation: Fudan University — *(Jiandong Ding)*
   * Link: [arxiv.org/abs/2612.34130](https://arxiv.org/abs/2612.34130)
   * Venue: WSDM 2027 Short Paper; arXiv preprint, cs.IR (submitted 21 Dec 2026)
   * TL;DR: A dominance test shows 92–94% of targets for year-plus dormant shoppers are unreachable by any monotone fusion of similarity and popularity, so weight tuning alone cannot recover them.
   * Key techniques:
     - Compares each purchased item with the full catalog on centroid similarity, density similarity and pre-return popularity; targets dominated by ten items under all strictly increasing fusions are labelled blocked, others reachable
     - Across three H&M windows, 91.91–93.80% of dormant targets are blocked; among 19,444 held-out September shoppers, 203 of 1,040 equal-weight misses enter the top ten under at least one alternative
     - Updating item representations lifts Hit@10 by +0.737pp (kNN-popularity) and +0.209pp (equal fusion), with 95% CI including zero for equal fusion under pre-return counts
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — 86-file `github.com/jdding/old-histories-new-catalogs` with 48 Python/C++ sources, CITATION.cff, LICENSE, REPRODUCING.md, data-prep pipeline and per-experiment analyses
     - **Novelty: 8/10** — dominance-based blocked/reachable target diagnostic that bounds what any monotone weight fusion can achieve
     - **Fairness: 3/10** — diagnoses structural disadvantage for returning dormant users, without demographic fairness analysis
     - **Robustness: 7/10** — three fixed-catalog H&M windows, 19,444 held-out shoppers and confidence intervals
     - **Impact: 7/10** — accepted at WSDM 2027; gives a principled stopping criterion for similarity/popularity reweighting

12. **Search-Budget Parity Auditing for AutoResearch in Recommender Systems (Tare)**
   * Affiliation: Independent Researcher / Mohamed bin Zayed University of Artificial Intelligence — *(Zhimei Chen, Mu Chen)*
   * Link: [arxiv.org/abs/2612.31572](https://arxiv.org/abs/2612.31572)
   * Venue: WSDM 2027 AutoR2 Oral Presentation; arXiv preprint, cs.CL/cs.IR (submitted 19 Dec 2026)
   * TL;DR: Tare reads each side's search budget from an AutoResearch trace and re-scores baselines at the method's budget, decomposing claimed gains into audited gain, tuning deficit and reporting gap.
   * Key techniques:
     - Estimates a reference tuning curve once per benchmark and re-scores the baseline at the method's trial budget, splitting every claimed gain into an audited gain, a tuning deficit and a reporting gap
     - Under a scripted keep-if-better searcher on MovieLens-1M, search asymmetry alone lets each of four recommenders beat its own default by 2.48–3.20 NDCG@10 points after 20 trials
     - Audit brings placebo gains within 0.17 points of zero and only 4 of 12 positive cross-family claims survive; smaller inflation on Gowalla marks the limit of a random-search reference
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available yet — paper states code and raw results will be made publicly available
     - **Novelty: 8/10** — first budget-parity audit separating search effort from genuine methodological gain in AutoResearch for recsys
     - **Fairness: 5/10** — audit targets fair experimental comparison of methods and baselines rather than user-group fairness
     - **Robustness: 7/10** — controlled placebo study plus two benchmarks, with explicit discussion of random-search reference limits
     - **Impact: 8/10** — WSDM 2027 AutoR2 oral addressing a validity threat in automated recommender research

13. **How Many Training Runs Are Enough? Certifying Group-Disparity Decisions in Stochastic Recommenders**
   * Affiliation: The University of Hong Kong — *(Xianghui Meng, Jionghao Lin)*
   * Link: [arxiv.org/abs/2612.32797](https://arxiv.org/abs/2612.32797)
   * Venue: arXiv preprint, cs.LG (submitted 20 Dec 2026)
   * TL;DR: A simultaneous-confidence-region audit certifies group-disparity conclusions across random seeds and quantifies how many retrainings are needed, exposing when privacy budgets make certification infeasible.
   * Key techniques:
     - Compares user groups within each training run and certifies a prespecified disparity conclusion only when every mean risk vector in a simultaneous confidence region supports it
     - Identifies the required run count as driven by the variance of within-run risk differences relative to squared distance from the decision boundary; pilot runs plan Certified (finite-sample guarantee) vs Guarded (empirical calibration) audits
     - Across 6,400 controlled trials, certified 0 decisions at 50 runs and 4,683 at 5,000 runs; across 30 configurations from four recommender families, Guarded issued 20 plans all confirmed by independent audits; none of 24 private-training workflows met an illustrative ε ≤ 16 limit
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available
     - **Novelty: 8/10** — finite-sample certification of group-disparity decisions across stochastic retrainings with run-count planning
     - **Fairness: 9/10** — core contribution is rigorous, certified group-disparity auditing under seed variance
     - **Robustness: 9/10** — 6,400 controlled trials, 30 configurations across four recommender families and zero observed planning failures
     - **Impact: 8/10** — sets evidence standards for fair recommender retraining and quantifies tension with differential privacy

14. **When Historical Labels Are Still Pending: Auditing Search-Onset Prediction at Feed Impressions**
   * Affiliation: Fudan University — *(Jiandong Ding)*
   * Link: [arxiv.org/abs/2612.33828](https://arxiv.org/abs/2612.33828)
   * Venue: WSDM 2027 Short Paper; arXiv preprint, cs.IR (submitted 21 Dec 2026)
   * TL;DR: Auditing event-time versus resolution-gated label access reveals that pending historical labels leak the future search target and reverse model rankings on feed-impression benchmarks.
   * Key techniques:
     - Holds observed events fixed and compares immediate event-time label access against resolution-gated access where pending labels are withheld until outcomes are known
     - On dense Qilin impressions, gating drops NHP-OAM three-seed mean AP from 0.571 to 0.252, reversing its ranking against a timing baseline (0.302 AP) in every seed
     - All 8,522 pending positive history slots point to the search determining the current target; early access still helps with six-hour Qilin histories (+0.334 AP) and a fixed 30-minute KuaiSAR window (+0.714 AP)
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — 69-file `github.com/jdding/onsetprediction` with 25 Python sources, 24 JSON manifests, CITATION.cff, LICENSE, reproduction docs and replay configurations
     - **Novelty: 7/10** — formal event-time vs resolution-gated audit exposing label-availability leakage in temporal feed prediction
     - **Fairness: 2/10** — evaluation-validity focus, no demographic fairness analysis
     - **Robustness: 8/10** — three seeds, two platforms (Qilin/KuaiSAR), multiple history windows and a session-start control
     - **Impact: 7/10** — accepted at WSDM 2027 with concrete benchmark-design checks for target resolution and label availability

15. **WIRE: Enriching Knowledge-Aware Recommenders with an Externally Sourced LLM Channel**
   * Affiliation: Boğaziçi University — *(Fatma Nur Dumlupınar Keşir, Mustafa Taha Koçyiğit)*
   * Link: [arxiv.org/abs/2612.31426](https://arxiv.org/abs/2612.31426)
   * Venue: arXiv preprint, cs.IR (submitted 3 Nov 2026; announced 22 Dec 2026)
   * TL;DR: WIRE builds an LLM item channel from six external Web services and VLM-captioned covers rather than in-system data, measuring gains against a per-dataset noise floor.
   * Key techniques:
     - Resolves each catalogue item against six public Web services across three catalogues and uses a vision-language model to describe covers or posters, adding facts absent from the knowledge graph
     - Feeds the channel into two GNN backbones (knowledge-aware multi-view contrastive and knowledge-graph-free) with entry point treated as a variable, judged against a per-dataset noise floor
     - Both backbones exceed the noise floor on the two sparser datasets but fall within it on the densest; imagery adds signal alone but nothing once rich text is present, and the cold-start gain is a population prior
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available
     - **Novelty: 7/10** — externally sourced web+VLM item channel with a noise-floor discipline for evaluating LLM augmentation
     - **Fairness: 2/10** — decomposes the apparent cold-start gain into a population prior rather than personalization, but no demographic fairness study
     - **Robustness: 7/10** — three catalogues, two GNN backbones, variable entry points and per-dataset noise floors
     - **Impact: 6/10** — sober empirical boundary on how much external LLM text actually helps knowledge-aware recommendation

16. **Real-Time Adaptive Tour Recommendation with Agentic AI (AdaptTour)**
   * Affiliation: Singapore University of Social Sciences / Singapore Management University — *(Kwan Hui Lim, Aldy Gunawan, Carmen Kar Hang Lee)*
   * Link: [arxiv.org/abs/2612.34647](https://arxiv.org/abs/2612.34647)
   * Venue: CIKM 2026 Demonstration Track; arXiv preprint, cs.AI/cs.IR (submitted 21 Dec 2026)
   * TL;DR: AdaptTour keeps replanning after trip departure: a debounced trigger registry fuses mid-trip signals and a replanner locks the executed prefix while deterministically re-optimizing the tail.
   * Key techniques:
     - Fuses weather, queue length, transit disruption, user fatigue and free-text feedback into one context snapshot; typed triggers pass through a debounced registry
     - Replanner locks the executed prefix and re-optimizes the tail, re-enforcing money budget, accessibility, per-member vetoes/boosts and carbon preference at every pass
     - LLM only scores candidates (with deterministic fallback) and writes rationales; selection, sequencing, routing and constraint checks stay deterministic, with OSRM-routed five-city POI catalogue
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — MIT-licensed 126-file `github.com/kwanhui/public-adaptiveTourAgent-CIKM2026` with 84 Python sources, Dockerfile, Makefile, CITATION.cff, tests, docs and JSONL scenario traces
     - **Novelty: 7/10** — control architecture for continuous post-departure replanning with prefix locking and debounced trigger registry
     - **Fairness: 2/10** — supports accessibility and per-member veto constraints, but no group-fairness study
     - **Robustness: 7/10** — deterministic fallback and constraint re-enforcement, though crowd/transit/fatigue are simulated in the demo
     - **Impact: 6/10** — CIKM 2026 demo with a complete reproducible agentic tour-replanning system

### Papers December 21

*Monday, December 21, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read "Showing new listings for Monday, 21 December 2026" (cs.IR 13 new / 5 cross / 8 replacement; cs.AI 105/163/131, cs.LG 143/121/158, cs.CL 67/45/49, cs.MM 2/6/3; 783 unique IDs across the five categories), so the strict 24-hour window was live and strongly on-topic. Twelve genuinely new, strictly on-topic recommendation papers cleared the 5-paper floor with NO fallback / `date_list`; all were verified absent from the 1,284-ID master dedup set (README + both docs indexes + every monthly archive). WebSearch corroborated the gen-rec set; generic RAG, dense-retrieval, agent-memory and non-recommendation ranking work were excluded. **3 are open-source**: DEGET / 2612.29601 (7/10, 50-file staged train/eval package with 22 Python sources, README, requirements and stage configs, no LICENSE, pushed Sep 2026), GReCF / 2612.30575 (8/10, 71-file anonymous release with 67 Python sources, full method-plus-baselines pipeline and requirements, no LICENSE, pushed 20 Dec) and MosaicRec / 2612.31020 (8/10, MIT-licensed 7,065-file ICLR 2027 benchmark with 56 Python sources, configs, data and docs), so By Opensource goes 323 -> 326. The advertised `Turtle707/SPA` repo is a two-file "code will be released soon" placeholder and scores 0/10. The 30-leaf mindmap adds DEGET, GReCF and MosaicRec and drops the three lowest-scored leaves (Trust-Aware Bandits 6/10, NGIE and AKGC both 8/10), with all three layers surviving (Decision 10 / Representation 18 / Feature 2). ReqSteer joins the README Beam Search keyword section (descendant look-ahead over the SID trie before beam pruning) and LLM2VM joins RL (RankDAgger plus RL on user-feedback rewards). Two replacement submissions — GCR / 2612.25623 and N-best Verifier / 2612.27573 — got `[Also published on 2026-12-21]` side notes with `re-hit: 1` instead of duplicates. Housekeeping archives `### Papers December 10`, leaving Dec 11 - Dec 21 date sections in reverse chronological order.*

1. **DEGET: Internalizing Dense Recommendation Knowledge for Generative Recommendation via Progressive Transfer**
   * Affiliation: University of Electronic Science and Technology of China — *(Yuxi Huang, Silin Zhou, Chenhao Wang, Rui Zhang, Shen Gao, Shuo Shang)*
   * Link: [arxiv.org/abs/2612.29601](https://arxiv.org/abs/2612.29601)
   * Venue: arXiv preprint, cs.IR/cs.AI/cs.LG (submitted 17 Dec 2026; announced 21 Dec 2026)
   * TL;DR: DEGET progressively transfers dense-retrieval preference knowledge into a generative recommender's encoder-decoder, closing the accuracy gap between the two paradigms without changing the SID tokenizer.
   * Key techniques:
     - Jointly optimizes the semantic projector and encoder with full-catalog dense matching to capture user-preference knowledge from dense recommendation
     - Freezes encoder and dense item representations, quantizes items into SIDs with the learned projector, then trains the decoder to express dense knowledge through SID generation
     - Combines frozen dense item representations with SID embeddings for SID-based history encoding and applies joint encoder-decoder adaptation to internalize the transferred knowledge
     - Plug-and-play: preserves baseline SID tokenizers and yields consistent gains across existing GR methods
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [github.com/yxhuang-Jade/DEGET](https://github.com/yxhuang-Jade/DEGET): 50 files, 22 Python sources, staged train/test shell scripts, config YAMLs and `requirement.txt`, a complete three-stage pipeline, but no LICENSE and last push Sep 2026 (before the paper)
     - **Novelty: 7/10** — progressive dense-to-generative transfer into the GR encoder-decoder is a fresh take on the DR/GR connection, though it builds on prior GR-as-multi-vector-DR analyses
     - **Fairness: 0/10** — no bias, exposure or demographic fairness analysis
     - **Robustness: 7/10** — real-world datasets, strong baselines and tokenizer-agnostic gains, but many staged components and no analysis under dense-matching drift
     - **Impact: 7/10** — directly targets the GR-versus-DR accuracy gap for the generative recommendation community

2. **Say What You Want, Skip What You Don't: Steering Generative Recommenders via Decoupled Reading and Descendant Look-Ahead (ReqSteer)**
   * Affiliation: City University of Hong Kong / Shenzhen Technology University / The Hong Kong Polytechnic University — *(Kairan Zhang, Haoran Wang, Xiongfeng Shan, Hanchong Chen, Xing Tang, Xiuqiang He)*
   * Link: [arxiv.org/abs/2612.29876](https://arxiv.org/abs/2612.29876)
   * Venue: arXiv preprint, cs.IR (submitted 18 Dec 2026; announced 21 Dec 2026)
   * TL;DR: ReqSteer steers a frozen generative recommender with natural-language requests including negations and mixed constraints, using a compositional request reader and descendant look-ahead over the finite SID trie.
   * Key techniques:
     - Keeps the recommender frozen; a Compositional Request Reader scores attributes and constraint count via textual entailment, avoiding the request-misreading drop (67.6% to 40.0% polarity accuracy) caused by fine-tuning
     - Cumulative Descendant Look-Ahead aggregates over real descendant items in the finite catalog trie so compliant candidates survive early beam pruning
     - Co-Visitation History Support addresses user-agnostic tie-breaking
     - Cross-annotation and dual-threshold evaluation on MIND, Beauty and ML-25M; transfers across five backbones and two domains without retraining
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — decoupling request parsing from a frozen SID decoder and exploiting the finite catalog trie for constraint look-ahead is a distinct steering formulation
     - **Fairness: 1/10** — no explicit fairness objective; request compliance may reduce systematic misreading of negation idioms
     - **Robustness: 8/10** — cross-annotation, dual-threshold evaluation on three domains, five backbones and two transfer domains
     - **Impact: 7/10** — practical inference-time control for generative recommenders, with strong empirical compliance gains

3. **Generative Recommendation Is Not Language Processing: Decoupling Item Sequences from Discrete Tokens in Generative Retrieval (CRISP)**
   * Affiliation: Meta / Stony Brook University — *(Wenhan Gao, Jiarui Feng, Alvin Chen, Jian Luo, Ruichen Xu, Wenyu Wang, et al.)*
   * Link: [arxiv.org/abs/2612.29693](https://arxiv.org/abs/2612.29693)
   * Venue: arXiv preprint, cs.AI (submitted 17 Dec 2026; announced 21 Dec 2026)
   * TL;DR: CRISP proves a core equivalence between generative retrieval and sequential embedding-based retrieval, then decouples item-sequence modeling from discrete SID generation for ANN-free retrieval at over 4x faster inference.
   * Key techniques:
     - Establishes an equivalence between GR and Sequential EBR (SASRec/HSTU), arguing input SID tokenization is unnecessary to predict SID targets
     - Span-isolated attention, a hierarchical history pointer (HHP) and an SID output head keep inference on a compact item-embedding sequence
     - Retains ANN-free generative retrieval and in-context-learning behavior while avoiding the O(N^2 L^2) attention cost over flattened SID tokens
     - Reports +33.8% average Recall@32 on RecIF-Bench, a >4x inference speedup and +9.6% HR@10 on Amazon over OneRec
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository link in abstract, PDF or GitHub search)
     - **Novelty: 9/10** — a formal GR/Seq-EBR equivalence plus a concrete architecture that decouples input and output tokenization is a strong conceptual contribution
     - **Fairness: 0/10** — no bias, exposure or demographic fairness analysis
     - **Robustness: 8/10** — benchmark plus Amazon evaluation with a theoretical argument, though the speedup depends on the serving stack
     - **Impact: 9/10** — a Meta result that reframes generative retrieval architecture and directly targets serving cost

4. **Beyond Codebook Uniformity: Triplet-Level Metrics and Triplet-Driven Semantic IDs for Generative Retrieval (DSOL)**
   * Affiliation: South China University of Technology / Tencent / The University of Hong Kong — *(Xiang Tan, Dongliang Liao, Junwu Du, Haijun Wu, Run He, Shuquan Man, et al.)*
   * Link: [arxiv.org/abs/2612.30455](https://arxiv.org/abs/2612.30455)
   * Venue: EMNLP 2026; arXiv preprint, cs.AI (submitted 18 Dec 2026; announced 21 Dec 2026)
   * TL;DR: DSOL replaces global codebook-uniformity metrics with query-centered triplet metrics that track downstream hit rate, and optimizes the SID codebook directly with a differentiable soft-overlap loss.
   * Key techniques:
     - Builds a query-centered triplet dataset (q, a, p, n) from large-scale user behavior
     - Defines Overlap (a prefix-based distance between SIDs) and Pairwise Overlap Ranking (POR), both strongly correlated with downstream Hit Rate
     - Introduces the Differentiable Soft Overlap Loss (DSOL) to incorporate both metrics into training and optimize the codebook directly
     - Evaluated on the public ESCI-us e-commerce benchmark and a large-scale industrial video-search dataset
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository link in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — per-SID triplet metrics that correlate with retrieval quality go beyond codebook uniformity, paired with a matching differentiable objective
     - **Fairness: 0/10** — no bias, exposure or demographic fairness analysis
     - **Robustness: 7/10** — a public benchmark plus an industrial dataset, but limited detail on sensitivity to triplet mining choices
     - **Impact: 8/10** — EMNLP 2026 acceptance and a codebook diagnostic relevant to all SID-based generative retrievers

5. **GReCF: Generative Recommendation via Continuous-Space Collaborative Filtering (GReCF)**
   * Affiliation: Harbin Institute of Technology / Tianjin University / Beijing Zhongguancun Academy / Zhongguancun Institute of AI / Tsinghua University — *(Zhongzheng Wang, Zhewei Li, Yuanhe Tian, Quanming Yao, Shuxin Zheng)*
   * Link: [arxiv.org/abs/2612.30575](https://arxiv.org/abs/2612.30575)
   * Venue: arXiv preprint, cs.IR (submitted 18 Dec 2026; announced 21 Dec 2026)
   * TL;DR: GReCF formulates beyond-catalog generative recommendation as collaborative preference-field completion in continuous item space, generating novel image items grounded in user and item CF evidence.
   * Key techniques:
     - User-based and item-based collaborative filtering act as two preference-field completion mechanisms in continuous item space
     - Adaptive multi-interest themes anchor each generation; residual preference attention injects user and theme conditions into a pretrained diffusion model
     - Shared training transfers evidence across users; masked-interest training learns relations among co-occurring themes to support extrapolation
     - Introduces CIGR, a synthetic million-interaction dataset, and an extrapolation-focused protocol covering ranking, personalization, image quality, coverage and preference-source attribution
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/ConstMatador/GReCF](https://github.com/ConstMatador/GReCF): 71 files with 67 Python sources, README, requirements and a complete method-plus-baselines pipeline (GNR, NaviGen, REBECA), anonymous with no LICENSE, pushed 20 Dec 2026
     - **Novelty: 8/10** — reference-free image generative recommendation via CF preference-field completion with diffusion is a distinct formulation
     - **Fairness: 0/10** — no demographic or exposure fairness analysis; multi-interest coverage is evaluated as a quality metric
     - **Robustness: 7/10** — three datasets, cold-start generation and an extrapolation-focused protocol, but reliance on a synthetic dataset and image modality
     - **Impact: 7/10** — a concrete reference implementation for the beyond-catalog generative recommendation setting

6. **LLM2VM: Constrained Distillation of LLM Recommenders into Value Models (LLM2VM)**
   * Affiliation: Meta — *(Luoshu Wang, Yukang Yang, Yihong Hu, Qicheng Huang, Jintao Liu, Liwei Wang, et al.)*
   * Link: [arxiv.org/abs/2612.30726](https://arxiv.org/abs/2612.30726)
   * Venue: arXiv preprint, cs.IR/cs.AI (submitted 4 Nov 2026; announced 21 Dec 2026)
   * TL;DR: LLM2VM post-trains an LLM recommender teacher with listwise SFT and on-rollout RankDAgger/RL, then distills it into a microsecond-CPU value model that recovers over 90% of the teacher's ranking gain.
   * Key techniques:
     - Two-stage teacher post-training: supervised fine-tuning for listwise candidate ranking, then on-policy rollouts with RankDAgger or reinforcement learning on user-feedback rewards
     - RankDAgger reaches states that oracle demonstrations never visit, reducing exposure bias in the teacher
     - GuardedDistillation fits a lightweight student to per-request rankings while keeping guardrail metrics no worse than baseline
     - Seven-day online A/B tests on three surfaces serving billions of users (watch time +0.96%/+0.93%, sharing +1.42%/+3.17%); several launches now serve live traffic
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository link in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — combining RankDAgger, RL-on-feedback and constraint-guarded distillation into an industrial value model is a fresh end-to-end recipe
     - **Fairness: 2/10** — guardrail metrics constrain degradation but there is no explicit bias or exposure fairness analysis
     - **Robustness: 9/10** — three large surfaces, seven-day A/B tests, guardrail constraints and multiple live launches
     - **Impact: 10/10** — deployed at Meta scale on billions of users with significant engagement gains

7. **SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation (SPA)**
   * Affiliation: University of Science and Technology of China / Nanjing University of Aeronautics and Astronautics — *(Yuxiang Li, Yixin Song, Dazhong Shen, Chao Wang)*
   * Link: [arxiv.org/abs/2612.30909](https://arxiv.org/abs/2612.30909)
   * Venue: arXiv preprint, cs.IR (submitted 18 Dec 2026; announced 21 Dec 2026)
   * TL;DR: SPA generates structured preference factors and uses Shapley attribution to select decision-aligned evidence, so LLM explanations reflect the cues that actually drove each recommendation.
   * Key techniques:
     - Structured preference factors preserve fine-grained aspect, opinion, polarity and contextual information
     - A lightweight factor-conditioned scorer plus Shapley attribution quantifies each factor's interaction-specific support for the prediction
     - Feeds selected factors, signed attribution signals and scorer-derived representations into the LLM via continuous and textual conditioning
     - Improves both recommendation and explanation quality on two review-based datasets with supporting ablations
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — [github.com/Turtle707/SPA](https://github.com/Turtle707/SPA) exists but is a two-file placeholder whose README says "code will be released soon"; no implementation, so 0/10
     - **Novelty: 7/10** — Shapley attribution over structured preference factors for decision-aligned LLM explanations is a reasonable extension of explainable rec
     - **Fairness: 0/10** — no bias, exposure or demographic fairness analysis
     - **Robustness: 6/10** — two review datasets with ablations, but no cross-domain or production validation
     - **Impact: 6/10** — useful explainability contribution without reported deployment

8. **MosaicRec: Diagnosing Specification Grounding and Set Construction in Recommendation Agents (MosaicRec)**
   * Affiliation: Harvard University / University of Illinois at Urbana-Champaign / Rutgers University / TikTok Inc. — *(Zhiyi Shi, Xi Zhu, Kwan Kin Chan, Weijing Cheng, Ze Chen, Colin Zhuge-Mao, et al.)*
   * Link: [arxiv.org/abs/2612.31020](https://arxiv.org/abs/2612.31020)
   * Venue: ICLR 2027; arXiv preprint, cs.IR (submitted 18 Dec 2026; announced 21 Dec 2026)
   * TL;DR: MosaicRec is an ICLR 2027 benchmark that splits the post-retrieval recommendation pipeline into specification grounding and set construction to diagnose where LLM agents fail complex requests.
   * Key techniques:
     - Separates specification grounding from set construction, enabling per-stage evaluation and diagnosis of their interaction
     - Held-out Goodreads tasks and an independently constructed Amazon split, each with solver-certified feasible specifications and personalized predicates over user history and catalog metadata
     - Crosses predicted and gold specifications with language-model and exact constructors, checking specification safety via counterexample search
     - Finds Gemma 4 31B beats a similar-sized Qwen3-32B at constrained set construction, and that GPT-5.6-sol can return valid items even from an unsafe spec when the constructor retains the request and tools
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/zhiyiscs/MosaicRec](https://github.com/zhiyiscs/MosaicRec): MIT-licensed 7,065-file release with 56 Python sources, configs, data, assets, README and requirements, pushed 18 Dec 2026; large but complete benchmark package
     - **Novelty: 8/10** — stage-wise diagnosis of specification grounding versus set construction for recommendation agents is a distinct benchmark design
     - **Fairness: 1/10** — compliance with explicit requests is measured, but no demographic or exposure fairness analysis
     - **Robustness: 8/10** — two datasets, solver-certified specs, counterexample safety checks and multiple model/constructor combinations
     - **Impact: 9/10** — ICLR 2027 acceptance with a Harvard/UIUC/Rutgers/TikTok team and a reusable agent-evaluation harness

9. **Multi-Relational Dependency Recovery via Dual-Level Graph Expansion for Federated Bundle Recommendation (FedBRIDGE)**
   * Affiliation: National University of Defense Technology / Tsinghua University — *(Wenchuan Yang, Bo Yan, Suoyi Tan, Xin Lu)*
   * Link: [arxiv.org/abs/2612.30311](https://arxiv.org/abs/2612.30311)
   * Venue: arXiv preprint, cs.IR (submitted 18 Dec 2026; announced 21 Dec 2026)
   * TL;DR: FedBRIDGE recovers high-order multi-relational dependencies in federated bundle recommendation via dual-level graph expansion without transmitting raw interactions or explicit user embeddings.
   * Key techniques:
     - At the collaborative level, each client aggregates interacted bundles and items into preference proxies and uses fuzzy membership matching to identify cross-client collaborative neighbors
     - At the composition level, structurally related neighbors are identified from bundle-item affiliations
     - Bundle-level contrastive alignment preserves semantic consistency during graph expansion
     - Reports up to 47.2% relative improvement over the strongest federated baselines on three public datasets
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository link in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — dual-level graph expansion over preference proxies for federated bundle recommendation is a solid extension of FedRec
     - **Fairness: 8/10** — privacy-aware by construction: no raw interactions or explicit user embeddings leave a client
     - **Robustness: 7/10** — three public datasets and all-metric wins, but no analysis under heterogeneous or adversarial clients
     - **Impact: 6/10** — a useful privacy-preserving bundle-rec method without reported production deployment

10. **Degree-Corrected Motif Closure for Graph Contrastive Recommendation (DNMSC)**
   * Affiliation: Auckland University of Technology / United Arab Emirates University / Yantai University / North China University of Technology — *(Muhammad Naeem, Jian Yu, Zardad Khan, Pola Wang, Zhizhong Liu, Guiling Wang)*
   * Link: [arxiv.org/abs/2612.30399](https://arxiv.org/abs/2612.30399)
   * Venue: arXiv preprint, cs.IR (submitted 18 Dec 2026; announced 21 Dec 2026)
   * TL;DR: DNMSC retains only motif closures surprising beyond a degree-preserving null model, filtering popularity-driven noise before graph contrastive recommendation.
   * Key techniques:
     - Degree-Null Motif Surprisal Closure evaluates motif closures against a degree-preserving null expectation and keeps only those surprising beyond popularity effects
     - Forms a sparse motif-enhanced graph view from retained closures and integrates it with a LightGCN-style backbone
     - Optimized with a ranking loss plus graph contrastive regularization
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository link in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — a degree-preserving null model for motif selection is a thoughtful way to separate structure from popularity
     - **Fairness: 4/10** — targets popularity-bias mitigation, though no demographic or exposure fairness audit is performed
     - **Robustness: 6/10** — standard graph-rec evaluation with null-model ablations, but no cross-domain or large-scale industrial study
     - **Impact: 6/10** — an incremental debiasing and sparsification contribution to graph collaborative filtering

11. **Personalized Content Generation as Preference Distribution Completion (PDC)**
   * Affiliation: Zhongguancun Academy / Tianjin University / Harbin Institute of Technology / Tsinghua University / Zhongguancun Institute of AI — *(Zhewei Li, Zhongzheng Wang, Jun Feng, Quanming Yao, Yuanhe Tian, Shuxin Zheng)*
   * Link: [arxiv.org/abs/2612.30034](https://arxiv.org/abs/2612.30034)
   * Venue: arXiv preprint, cs.LG (submitted 18 Dec 2026; announced 21 Dec 2026)
   * TL;DR: Formulates personalized content generation as preference distribution completion, combining cross-user collaborative evidence with history-conditioned Riemannian flow matching to generate content without explicit prompts.
   * Key techniques:
     - A collaborative framework supplements sparse individual preferences with cross-user behavioral patterns
     - Source-distribution modeling plus history-conditioned Riemannian flow matching allocate probability mass in a semantic latent space
     - A decoder maps samples from the resulting distributions directly to content without explicit user prompts
     - Evaluated on short-video user interaction benchmarks with textual descriptions as generation targets
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository link in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — framing personalized generation as collaborative preference-distribution completion with Riemannian flow matching is a distinct formulation
     - **Fairness: 0/10** — no bias, exposure or demographic fairness analysis
     - **Robustness: 6/10** — short-video benchmarks with textual targets, but limited evidence beyond this proxy task
     - **Impact: 7/10** — a clean bridge between collaborative filtering and generative content personalization

12. **Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research (Regional Sandbox)**
   * Affiliation: Google / Google DeepMind — *(Yi Wu, Klemen Kloboves, Ruixiao Sun, Daokun Jiang, Mengyu Fu, Yujie Zhou, et al.)*
   * Link: [arxiv.org/abs/2612.30146](https://arxiv.org/abs/2612.30146)
   * Venue: arXiv preprint, cs.IR (submitted 18 Dec 2026; announced 21 Dec 2026)
   * TL;DR: Google's Regional Sandbox trains the unchanged production ranking model on all data from one small region, matching production quality at a fraction of the cost while preserving dense local interactions.
   * Key techniques:
     - Trains the unchanged production architecture on all data from one self-contained small region instead of random traffic subsampling
     - A live regional experiment matches production quality, while an equal-size random-subsample model significantly degrades satisfied-user engagement
     - Trains an order of magnitude faster in streaming mode and nearly two orders of magnitude faster on a materialized snapshot, with lower run-to-run noise and higher directional agreement
     - A multi-evaluator agent framework coordinates sandbox and production evaluations through a shared journal
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository link in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — geographic partitioning as an evaluation sandbox to preserve the interaction graph is a practical alternative to random subsampling
     - **Fairness: 0/10** — no demographic or exposure fairness analysis; a single region may not represent all users
     - **Robustness: 9/10** — live regional experiment, production ranking model, cost measurements and noise/directional-agreement analysis
     - **Impact: 8/10** — a Google/DeepMind evaluation recipe that directly addresses the LLM-agent experimentation bottleneck in large-scale recsys

---

### Papers December 20

*Sunday, December 20, 2026. At 23:05 HKT all five `/list/<cat>/new` pages still read "Showing new listings for Friday, 18 December 2026" — arXiv does not announce on weekends and Friday's listing was already indexed by the 18 Dec run — so the strict 24-hour window was empty / already covered and the authoritative fallback chain was applied. `date_list` = [2026-12-03, 2026-12-04, 2026-12-16, 2026-12-20]: Dec 3/4 were exhausted by earlier fallbacks, Dec 16 had no standalone `### Papers December 16` section (its announcements were folded into the 17 Dec 00:00 run), and Dec 20 had no announcement. Step 2 (from the 2nd date-section title, `### Papers December 18`, to today) plus step 3 (last three months, 20 Sep - 20 Dec 2026) were mined with monthly `/list/<cat>/YYYY-MM?show=2000` sweeps across cs.IR/LG/AI/CL/MM, a WebSearch cross-check and PDF first-page scans. Ten strictly on-topic, genuinely-new recommendation papers were found; all were absent from the 1,274-ID master dedup set (README + both indexes + monthly archives). Generic RAG, dense-retrieval, agent-memory and non-recommendation ranking work were excluded. **3 are open-source**: Automated Knowledge Graph Construction / 2612.22270 (8/10, 102-file repo with 10 Python sources, KG construction, fairness notebooks and prompts, no LICENSE), NGIE / 2612.19667 (8/10, self-contained anonymous 4open.science release with harness, generation CLI, two-stage evaluation, 600 benchmark pairs and offline tests, no LICENSE) and Trust-Aware Bandits / 2612.21285 (6/10, a single reproducibility notebook plus README, no LICENSE), so By Opensource goes 320 -> 323. The 30-leaf mindmap swaps in those three and drops Calibrated Distribution (7/10), AgreRank (8/10) and MemOPSD (8/10), keeping all three layers (Decision 12 / Representation 16 / Feature 2). Trust-Aware and Neighborhood-Based CF Bandits join the README RL keyword section. No re-hits. Housekeeping archives `### Papers December 9`, leaving Dec 10 - Dec 20 date sections in reverse chronological order.*

1. **Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned Multimodal LLMs**
   * Affiliation: Etsy, Inc. — *(David Blincoe, Oriane Cavrois, Yuqing Zhang, et al.)*
   * Link: [arxiv.org/abs/2612.22527](https://arxiv.org/abs/2612.22527)
   * Venue: SIGIR-AP 2026 (submitted 14 Dec 2026)
   * TL;DR: Etsy aligns an LLM annotator to expert judgments, then distills a multimodal teacher into a three-tower student that filters irrelevant candidates online and lifts downstream search conversion.
   * Key techniques:
     - Curated examples, reasoning-based prompting and self-consistent inference align the LLM annotator with subjective, multimodal relevance judgments
     - A multimodal offline teacher trained on LLM-annotated data supplies rationale supervision for partially relevant and irrelevant cases
     - Knowledge is distilled into a low-latency three-tower student used for online retrieval-stage filtering under strict serving constraints
     - Live A/B tests reduce retrieval-stage candidate irrelevance and improve conversion when the student is leveraged in ranking
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — turns subjective marketplace relevance into scalable aligned LLM labels and a deployable student, rather than another offline reranker
     - **Fairness: 5/10** — explicitly targets exposure bias toward popular or highly exposed items, but reports no group-fairness audit
     - **Robustness: 8/10** — expert-aligned labels, offline classification gains and live production A/B tests on Etsy traffic
     - **Impact: 8/10** — SIGIR-AP 2026 deployed system with measurable retrieval-quality and conversion gains at marketplace scale

2. **Return of the Graph: Cost-Effective Large-k ANNS for Production Search and Recommendation**
   * Affiliation: Sun Yat-sen University / Pengcheng Laboratory — *(Qiao Liang, Zhiguang Chen, Yue Yu, Nong Xiao)*
   * Link: [arxiv.org/abs/2612.21696](https://arxiv.org/abs/2612.21696)
   * Venue: arXiv preprint, cs.DB/cs.IR (submitted 14 Dec 2026)
   * TL;DR: RevANN reverses the usual disk-ANN trade-off by keeping vectors in DRAM and packing adjacency lists on SSD, delivering 4.8-10x the QPS per dollar at 90% recall for production search and recommendation.
   * Key techniques:
     - Observes that adjacency lists occupy 71-80% of a graph index at 64-128 dimensions while vectors occupy only 13-23%
     - Packs adjacency lists of nearby vectors into shared SSD pages so one I/O expands tens of candidates instead of fetching one full-precision vector
     - Scores every candidate exactly when it appears in a fetched list, avoiding redundant precision work
     - At 90% recall it matches in-memory HNSW at 0.7-1.1x QPS with 4-10x less DRAM
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — storage-layout inversion driven by the measured space split between vectors and graph edges in large-k serving
     - **Fairness: 2/10** — systems paper with no bias or fairness analysis
     - **Robustness: 7/10** — compares against Helmsman, PipeANN and in-memory HNSW at matched recall, but evaluation is internal to production-like settings
     - **Impact: 7/10** — direct cost and latency implications for the candidate-generation stage of industrial recommenders

3. **Automated Knowledge Graph Construction for Job Recommendation**
   * Affiliation: Maastricht University / IT University of Copenhagen — *(Roan Schellingerhout, Mesut Kaya, Toine Bogers, et al.)*
   * Link: [arxiv.org/abs/2612.22270](https://arxiv.org/abs/2612.22270)
   * Venue: arXiv preprint, cs.AI (submitted 14 Dec 2026)
   * TL;DR: LLMs generate the knowledge graphs that a GNN needs for job recommendation, sharply beating text-only baselines while exposing configuration-dependent user- and provider-side fairness.
   * Key techniques:
     - Pipeline builds job-vacancy knowledge graphs from textual data with three LLMs and three prompting strategies
     - A GNN trained on the generated graphs is compared with traditional text-based recommenders on ranking performance
     - User-side and provider-side fairness are evaluated for each model-prompt combination against text-only baselines
     - Ontology, prompts, annotated vacancies and balancing prompts are released with the implementation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/Roan-Schellingerhout/AKGC_WSDM](https://github.com/Roan-Schellingerhout/AKGC_WSDM): 102 files, 10 Python sources plus KG-construction and fairness notebooks, environment.yml, prompts, ESCO ontology and annotated data, pushed 16 Dec; no LICENSE and no trained checkpoints
     - **Novelty: 7/10** — replaces costly manual graph construction with LLM generation and studies the downstream recommender and its two-sided fairness jointly
     - **Fairness: 9/10** — explicit user-side and provider-side fairness audit across model-prompt configurations
     - **Robustness: 7/10** — three LLMs times three prompting strategies with text-only controls, but a single job-recommendation domain
     - **Impact: 7/10** — practical route to structured job recommendation with a released pipeline and fairness evidence

4. **Trust-Aware Recommenders in Multi-Armed Bandits**
   * Affiliation: Stanford University / University of Maryland / Ben-Gurion University of the Negev — *(Lee Cohen, Connie Hong, Sigal Oren)*
   * Link: [arxiv.org/abs/2612.21285](https://arxiv.org/abs/2612.21285)
   * Venue: arXiv preprint, cs.LG (submitted 14 Dec 2026; v2 revised 17 Dec 2026)
   * TL;DR: Trust-blind UCB, MOSS and Thompson Sampling can collapse a human's trust with positive probability and incur linear regret; a trust-aware policy aligns temporarily with the human's preferred action when trust is low.
   * Key techniques:
     - Models recommendation acceptance probability as a function of trust evolving from past recommendation outcomes
     - Proves that trust-blind versions of UCB, MOSS and Thompson Sampling can trigger trust collapse and linear regret
     - Trust-aware policy temporarily follows the human's preferred action to repair trust, with a general regret upper bound
     - For UCB, MOSS and Thompson Sampling the repair retains the standard horizon dependence
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 6/10** — [github.com/connie-hh/Trust-Aware-Bandits](https://github.com/connie-hh/Trust-Aware-Bandits): single ~1.6 MB reproducibility notebook plus README, no LICENSE and no library packaging
     - **Novelty: 8/10** — makes human trust an explicit state variable in the bandit recommender instead of assuming compliance
     - **Fairness: 7/10** — centers on equitable long-term treatment of the human's own preferences, but not group fairness
     - **Robustness: 8/10** — general regret bound with instantiations for three standard bandit families and 1,000-trial simulation seeds
     - **Impact: 7/10** — safety-relevant theory for human-facing recommenders in media and clinical decision support

5. **Narratives as Guidance Paths: Interest Elicitation for Proactive Recommendation (NGIE)**
   * Affiliation: Fudan University — *(Denghui Geng, Hongru Hou, Tiehua Mei, et al.)*
   * Link: [arxiv.org/abs/2612.19667](https://arxiv.org/abs/2612.19667)
   * Venue: arXiv preprint, cs.AI (submitted 12 Dec 2026)
   * TL;DR: NGIE replaces long chains of bridge items with one personalized narrative that elicits interest in a target item, using a guidance harness instead of raw LLM generation.
   * Key techniques:
     - Preference-grounded content selection connects the user's existing preferences to the target item
     - Interest-oriented narrative planning orchestrates a progressive persuasion process in a single pass
     - Conversational style realization turns the planned content into natural, engaging narrative text
     - A dedicated evidence-conditioned two-stage evaluation scores reading friction and four guidance dimensions, with three-domain experiments
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [anonymous.4open.science/r/NGIE-DB5B](https://anonymous.4open.science/r/NGIE-DB5B): harness specifications, generation CLI, two-stage evaluation, 600 user-target pairs, examples and offline tests; self-contained Python 3.10 standard library, no LICENSE or maintenance identity
     - **Novelty: 8/10** — reframes proactive recommendation as single-narrative interest elicitation rather than repeated item bridging
     - **Fairness: 3/10** — personalization and filter-bubble motivation only; no group-fairness evaluation
     - **Robustness: 7/10** — three domains, component ablations and a dedicated evaluation framework, but LLM-judge based
     - **Impact: 7/10** — opens a low-interaction route to proactive recommendation with a reproducible harness

6. **Neighborhood-Based Collaborative Filtering Bandits**
   * Affiliation: University of Antwerp / Froomle — *(Noah Daniëls, Bart Goethals)*
   * Link: [arxiv.org/abs/2612.22584](https://arxiv.org/abs/2612.22584)
   * Venue: LNCS vol. 16067, Springer, 2026 (submitted 14 Dec 2026)
   * TL;DR: A contextual bandit reweights past interactions by user similarity while retaining global information, giving competitive collaborative filtering with an explicit cold-start path.
   * Key techniques:
     - Pairwise user similarities are estimated from past interactions and used to personalize an adapted contextual bandit
     - Reweighting skews aggregated observation statistics toward behavior of similar users
     - Global information is retained explicitly so new users are not stranded in an empty neighborhood
     - Three real-world datasets across multiple scenarios against state-of-the-art bandit recommenders
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 6/10** — combines neighborhood aggregation and global priors inside a contextual bandit in a deliberately simple form
     - **Fairness: 4/10** — cold-start support helps sparse users, but no explicit bias or group-fairness objective
     - **Robustness: 7/10** — three real datasets and multiple scenarios with competitive results
     - **Impact: 6/10** — book chapter with a conceptually transparent alternative to complex CF bandits

7. **More Than a Match: State-Informed Attention for Unified Ranking (RISE)**
   * Affiliation: The Hong Kong University of Science and Technology (Guangzhou) / Tencent Inc. — *(Yuwen Hao, Junwei Pan, Jin Chen, et al.)*
   * Link: [arxiv.org/abs/2612.10205](https://arxiv.org/abs/2612.10205)
   * Venue: arXiv preprint, cs.IR (submitted 7 Dec 2026)
   * TL;DR: RISE adds a signed, input-dependent score channel to attention so unified ranking models separate content matching from predictive usefulness without changing the backbone's aggregation rule.
   * Key techniques:
     - Amplitude Modulation accumulates input-dependent decay controls to regulate auxiliary interaction strength
     - Phase Alignment accumulates input-dependent phase controls to rotate low-dimensional auxiliary projections
     - Transformed projections yield a signed query-specific correction to the original attention score
     - Native score-to-weight rule and value aggregation of the ranking backbone remain untouched
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — separates matching and contextual importance at the score level rather than adding another feature tower
     - **Fairness: 2/10** — no bias or fairness analysis
     - **Robustness: 6/10** — average AUC improves across multiple backbones and datasets, but no online or large-scale serving evidence
     - **Impact: 6/10** — plug-in module relevant to unified ranking stacks at Tencent-scale advertising and feeds

8. **AdLoop: An Agentic Feedback Loop for Domain-Specific LLMs Post-Training in Local-Life Service Advertising**
   * Affiliation: Kuaishou Technology — *(Long Zhang, Mengting Li, Hao Jiang, et al.)*
   * Link: [arxiv.org/abs/2612.01814](https://arxiv.org/abs/2612.01814)
   * Venue: arXiv preprint, cs.IR (submitted 1 Dec 2026)
   * TL;DR: Four agents close the loop from raw ad signals to field-level diagnostics and reconstructed supervision, lifting Qwen3-8B ad understanding from 60.24% to 69.67% with only 0.44% general-capability regression.
   * Key techniques:
     - Specialized agents build supervision and diagnostic benchmarks directly from raw business signals
     - An Ad Understanding Card is the shared semantic interface that maps cross-task failures to actionable semantic fields
     - Card-Chain Learning uses the Ad Card as output-side intermediate supervision before the final answer
     - Field-level weakness localization drives supervision reconstruction instead of free-form error categories
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — a business-semantic feedback loop for post-training rather than another single-pass synthetic-data generator
     - **Fairness: 2/10** — no bias or fairness evaluation reported
     - **Robustness: 7/10** — beats Llama-3.3-70B and most proprietary models on LocalAds-Bench while checking five general-capability benchmarks
     - **Impact: 7/10** — deployed-style ads understanding from Kuaishou with concrete accuracy and retention numbers

9. **RADA: Residual-Aware Dual Adaptation for Online Traffic Allocation in E-Commerce**
   * Affiliation: Taobao & Tmall Group of Alibaba / Tsinghua University / National University of Defense Technology — *(Kaiyuan Liu, Ying Song, Haiyang Dou, et al.)*
   * Link: [arxiv.org/abs/2612.01571](https://arxiv.org/abs/2612.01571)
   * Venue: arXiv preprint, cs.LG/cs.IR (submitted 1 Dec 2026)
   * TL;DR: RADA decouples request-time steering from periodic dual updates, raising target-supply paid-order share by 12.7% and overall search GMV by 0.13% in a Taobao A/B test.
   * Key techniques:
     - Learned dual variables act as marginal costs of platform-wide objectives such as new-product incubation
     - First-order stochastic dual descent with adaptive preconditioning keeps request-time decisions lightweight
     - A residual-aware correction improves multi-constraint adaptation under promotions and seasonal shifts
     - Regret and constraint-satisfaction guarantees under a stochastic input model; nine months in production
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — moves platform traffic steering from myopic request-level optimization to periodically adapted dual constraints
     - **Fairness: 4/10** — supports high-potential and new supply, but no formal supplier-side fairness audit
     - **Robustness: 9/10** — theory, heterogeneous offline replays, a large online A/B test and nine months of production operation
     - **Impact: 8/10** — direct GMV and supply-share gains at Taobao search scale

10. **When Early Offline Evaluation Rejects Better Conversion Models**
   * Affiliation: University of Maine at Presque Isle — *(Zhe Dong)*
   * Link: [arxiv.org/abs/2612.13650](https://arxiv.org/abs/2612.13650)
   * Venue: arXiv preprint, cs.LG/cs.IR (submitted 8 Dec 2026)
   * TL;DR: One-day-after comparisons systematically reject better CVR models because conversions are still pending; an agreement rule with a bias margin cuts wrong decisions from 25.0% to 2.5%.
   * Key techniques:
     - Documents a directional logit bias when recent clicks have immature conversion labels
     - Tests inverse probability of censoring weighting and label imputation, showing each fails under realistic conditions
     - A decision rule using only information available at evaluation time declares a winner only when both corrections agree beyond a bias margin
     - Validated on eight Criteo windows and a 21-week e-commerce replay with 30-day labels
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — reframes delayed feedback as an evaluation-design failure with a usable decision rule, not just a training loss
     - **Fairness: 3/10** — no group-fairness analysis; exposure bias is out of scope
     - **Robustness: 8/10** — 16 tables, eight windows, a 21-week replay and explicit counterexamples where both corrections still fail
     - **Impact: 7/10** — changes how industrial CVR models are promoted from offline tests

---

### Papers December 19

*Saturday, December 19, 2026. At 23:05 HKT all five `/list/<cat>/new` pages still read "Showing new listings for Friday, 18 December 2026" — arXiv does not announce on weekends, and Friday's listing was already indexed by the 18 Dec run — so the strict 24-hour window was empty / already covered and the authoritative fallback chain was applied. `date_list` = [2026-12-16, 2026-12-19]: Dec 16 had no standalone `### Papers December 16` section (its announcements were folded into the 17 Dec 00:00 run), and Dec 19 had no announcement. Searching those dates surfaced two genuinely new Meta WSDM 2027 cs.LG papers; step 2 (from the 2nd date-section title, `### Papers December 17`, to today) returned only already-indexed papers; step 3 (last three months, 19 Sep - 19 Dec 2026) added three more via a 22-phrase Atom pool (14 completed before rate limiting), monthly `/list/<cat>/YYYY-MM?show=2000` pages and WebSearch. Five strictly on-topic, genuinely-new recommendation papers cleared the 5-paper floor; all were absent from the 1,269-ID master dedup set (README + docs indexes + monthly archives). Generic RAG, dense-retrieval, agent-memory and non-recommendation ranking work were excluded. **None are open-source**: no code in the abstract, PDF or GitHub search, so By Opensource stays at 320, the mindmap is untouched, and README By Keyword gains one beam-search bullet only. Housekeeping archives `### Papers December 8`, leaving Dec 9 - Dec 18 date sections in reverse chronological order.*

1. **Challenges and Solutions: Scaling LLM-Native Generative Retrieval to Large-scale In-Feed Recommendations**
   * Affiliation: Meta — *(Wenhan Gao, Sourabh Kulkarni, Shubhanshu Mishra, et al.)*
   * Link: [arxiv.org/abs/2612.27628](https://arxiv.org/abs/2612.27628)
   * Venue: WSDM 2027, Hong Kong, 2-page industry paper (submitted 16 Dec 2026)
   * TL;DR: Meta reports the three production failure modes of LLM-native SID generative retrieval on In-Feed Recommendations and the fixes that keep reasoning, freshness and new items from collapsing retrieval.
   * Key techniques:
     - Reasoning data is used as a recommendation foundation rather than emitted at inference, because one rationale conditions the entire beam and collapses diversity on diffuse interests
     - A recency token conditions SID generation to counter the temporal bias of serving from logged sequences toward old items for returning users with older histories
     - Rolling-window masked sequence updates incrementally train the model as new SIDs arrive, avoiding a fixed-corpus bias toward SIDs seen in training
     - Items and users are tokenized as SIDs, grounded in language, then the recommender itself is learned with the LLM backbone able to emit rationales before recommended SIDs
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — first concrete account of reasoning-beam collapse, temporal serving bias and evolving SID corpora as a single production problem
     - **Fairness: 4/10** — tackles diversity collapse and recency bias, but reports no group-fairness audit
     - **Robustness: 8/10** — each failure mode has a named mitigation grounded in deployed In-Feed behavior, though the evidence is internal industrial data
     - **Impact: 9/10** — WSDM 2027 industry paper from Meta on production LLM-native retrieval at feed scale

2. **Structure Before Scale? Exploratory Evidence on Formatting User Interaction Histories for LLM-based Generative Retrieval**
   * Affiliation: Meta — *(Shubhanshu Mishra, Sourabh Kulkarni, Wenhan Gao, et al.)*
   * Link: [arxiv.org/abs/2612.27648](https://arxiv.org/abs/2612.27648)
   * Venue: WSDM 2027, Hong Kong (submitted 16 Dec 2026)
   * TL;DR: Holding model, semantic IDs and training recipe fixed, changing only how user interaction histories are serialized lifts exact Recall@400 by up to 69.6% on photo and 32.7% on video posts.
   * Key techniques:
     - Ablates UIH serialization for LLM fine-tuning directly on user interaction histories without a separate SID-grounding stage
     - Recency tokens and explicit media-type tags are the largest single-format gains; tagging every action gives the best semantic recall at slightly lower exact video recall
     - Removing apparently weak events hurts, while longer or broader histories add little, supporting a structure-before-scale hypothesis
     - In a matched comparison, supervising only new interactions further improves exact Recall@400 by 34.3%
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — reframes UIH serialization as a first-class design variable rather than incidental preprocessing
     - **Fairness: 3/10** — no bias or group-fairness analysis; media-type and action tagging are structural, not fairness-oriented
     - **Robustness: 7/10** — tightly controlled fixed-model comparison with five takeaways, but exploratory and tied to one feed Recommendation setting
     - **Impact: 8/10** — WSDM 2027, with large recall gains achievable without scaling model or data

3. **Keep Defeating Defaults? An Update to a Worrying Analysis of Reproducibility and Progress in Recommender Systems**
   * Affiliation: Politecnico di Milano / University of Klagenfurt — *(Michael Benigni, Andrea Pisani, Matteo D'Agostino, et al.)*
   * Link: [arxiv.org/abs/2612.20728](https://arxiv.org/abs/2612.20728)
   * Venue: arXiv preprint, cs.IR (submitted 13 Dec 2026; manuscript submitted to ACM)
   * TL;DR: A five-year follow-up reproduces seven premier-venue recommender papers and finds that almost all reported gains vanish against properly tuned baselines.
   * Key techniques:
     - Three-way comparison of published measurements, results from original author code, and repeated runs of validated ported implementations
     - Reproducibility criterion combines relative error across repeated runs with statistical significance testing
     - Only one of seven analyzed methods reliably beat properly tuned literature baselines, and even that one failed in some settings
     - Traces failure causes across experimental design, research reporting and peer review
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — extends 2019 reproducibility audit with ported implementations and a relative-error plus significance criterion
     - **Fairness: 6/10** — methodological fairness to baseline methods is central; no demographic fairness analysis
     - **Robustness: 9/10** — original code, ported code and repeated runs across seven papers with explicit statistical tests
     - **Impact: 8/10** — directly challenges state-of-the-art claims in recommender-systems research and peer review

4. **COTTI: Contrastive Training and Time-Aware Inference for Robust Industrial Recommendation under Promotional Drift**
   * Affiliation: Alibaba Group / University of Chinese Academy of Sciences / Santa Clara University — *(Maolei Huang, Jing Tian, Dexuan Duan, et al.)*
   * Link: [arxiv.org/abs/2611.22597](https://arxiv.org/abs/2611.22597)
   * Venue: arXiv preprint, cs.AI (submitted 17 Nov 2026)
   * TL;DR: COTTI separates historical representation learning from event-time score adjustment, delivering +3.14% conversion rate and +2.68% revenue per mille in a ten-day Fliggy online experiment.
   * Key techniques:
     - Cross-Period Contrastive Alignment regularizes paired histories of the same user with adaptive consistency weights
     - Active Re-weighting limits the influence of promotional examples using historical-interest distance
     - Adaptive Boundary Alignment adjusts logits with stochastic prediction variability and a temporal event kernel while keeping predictor parameters fixed
     - Theoretical analysis bounds ABA-induced probability and ranking changes; serving costs 38.9 ms p99 at 14,700 requests/s, with +2.2 ms from ABA
     - Cross-category analysis exposes a trade-off: better discrimination alongside lower paid-item recall for novel categories
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — cleanly decouples drift-robust logit adjustment from representation training with provable ranking bounds
     - **Fairness: 4/10** — reports cross-category recall regressions, but no group-fairness evaluation
     - **Robustness: 8/10** — promotional drift, weighted-objective analysis, offline and ten-day online tests with latency accounting
     - **Impact: 8/10** — deployed industrial framework at Alibaba Fliggy with measurable conversion and revenue gains

5. **Slim Foundation Models for Latency-Critical Recommendation Serving (SlimFM)**
   * Affiliation: Technological University Dublin / National University of Computer and Emerging Sciences (FAST-NU) — *(Danyal Aftab, Anas Zafar, Assadig Abakr, Steven Davy)*
   * Link: [arxiv.org/abs/2611.11013](https://arxiv.org/abs/2611.11013)
   * Venue: NeurIPS 2026 Workshop on Long-Context Foundation Models (submitted 7 Nov 2026)
   * TL;DR: SlimFM prunes LLaMA3-8B by 44% and serves field-level LLM semantics online for CTR prediction, keeping over 99% accuracy while cutting latency by up to 3.4x.
   * Key techniques:
     - Dependency-aware structured pruning compresses LLaMA3-8B to a 4.5B-parameter backbone
     - LoRA-based field-aware fine-tuning produces discriminative field-level semantic embeddings from lightweight textual prompts
     - A semantic-guided fusion module injects those embeddings into the feature interactions of a conventional CTR model
     - Evaluated on four datasets and six CTR backbones against existing LLM-enhanced baselines that only cache LLM outputs offline
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — moves LLM semantics from offline caching into online CTR serving via pruning, field-aware LoRA and fusion
     - **Fairness: 3/10** — cold-start and long-tail motivation only; no explicit fairness or bias evaluation
     - **Robustness: 7/10** — four datasets and six CTR backbones with an accuracy-retention check
     - **Impact: 6/10** — NeurIPS 2026 workshop with a practical 3.4x latency reduction for LLM-enhanced ranking

---

### Papers December 18

*Friday, December 18, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read "Showing new listings for Friday, 18 December 2026" (cs.IR 29 new / 13 cross / 13 replacement; cs.AI 129/197/154, cs.LG 157/138/185, cs.CL 89/53/50, cs.MM 1/9/3; 916 unique IDs across the five categories), so the strict 24-hour window was live and on-topic. Eleven genuinely new, strictly on-topic recommendation papers cleared the 5-paper floor with NO fallback / `date_list`; all were verified absent from the 1,334-ID master dedup set (README + both docs indexes + every monthly archive). WebSearch corroborated the gen-rec set; generic RAG, dense-retrieval, agent-memory and non-recommendation ranking work were excluded. **4 are open-source**: FaithProfile-Bench / 2612.28814 (9/10, 29-file KDD 2027 benchmark with 1,021 claim-annotated profiles, 20 Python baselines and a data card, no LICENSE, pushed today), AgreRank / 2612.27849 (8/10, 124-file SIGIR 2026 extension with 53 Python sources, TREC data and analysis scripts, no LICENSE), MemOPSD / 2612.28748 (8/10, Apache-2.0 82-file implementation with 62 Python sources, per-dataset configs and four GR backbones) and the calibrated-recommendation study / 2612.27576 (7/10, 341-file companion repo with 78 Python sources, 226 result/config files and docs), so By Opensource goes 316 -> 320. The 30-leaf mindmap adds FaithProfile-Bench, AgreRank, MemOPSD and Calibrated Distribution and drops the four lowest-scored leaves (CiRe 7/10, CRAFT / Beyond the Top-K / W3alpha all 8/10), with all three layers surviving (Decision 11 / Representation 16 / Feature 4). N-best Verifier / 2612.27573 joins the README Beam Search keyword section. One replacement submission — Text-Attentive GCN / 2612.13931 — got a `[Also published on 2026-12-18]` side note with `re-hit: 1` instead of a duplicate; on-topic replacements already archived (2511.03155, 2610.13989) were skipped. Housekeeping archives `### Papers December 7`, leaving Dec 8 - Dec 18 date sections in reverse chronological order.*

1. **Distinct Semantic IDs for Generative Retrieval via Collision Separation with Stage-Aware Quantized Residuals (DSCS/SAQR)**
   * Affiliation: Amazon — *(Anjie Fang, Alexandros Karatzoglou, Bhoomit Vasani, et al.)*
   * Link: [arxiv.org/abs/2612.27569](https://arxiv.org/abs/2612.27569)
   * Venue: arXiv preprint, cs.IR/cs.AI/cs.CL (submitted 14 Dec 2026; announced 18 Dec 2026)
   * TL;DR: Amazon fixes RQ-VAE Semantic ID collisions by pushing colliding item encodings apart while letting each codebook learn from its own residual, lifting strict recall@10 by 20% on average.
   * Key techniques:
     - Direct SID Collision Separation (DSCS) adds a training objective that separates encodings of items assigned the same SID, including unseen items
     - Stage-Aware Quantized Residuals (SAQR) let each codebook receive gradients from its own residual instead of staying fixed between refits, preserving reconstruction quality
     - Low-strength DSCS combined with SAQR avoids the retrieval regression caused by high-strength collision loss on the original RQ-VAE path
     - Evaluated on five public datasets spanning four retrieval task types with strict recall@10 as the collision-sensitive metric
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — identifies codebook immobility as the reason collision separation hurts retrieval and makes codebooks stage-wise trainable
     - **Fairness: 3/10** — no bias or group-fairness analysis; collision reduction can indirectly help frequently collided tail items
     - **Robustness: 8/10** — five datasets, four retrieval task types, ablation over DSCS strength and backed by reconstruction diagnostics
     - **Impact: 8/10** — directly applicable SID-tokenizer fix from Amazon for production generative retrieval and recommendation

2. **N-best Verifier for Semantic-ID Generative Retrieval (NBV)**
   * Affiliation: Meta — *(Benyu Zhang, Qiang Zhang, Huiying Li, et al.)*
   * Link: [arxiv.org/abs/2612.27573](https://arxiv.org/abs/2612.27573)
   * [Also published on 2026-12-21] — re-hit: 1
   * Venue: arXiv preprint, cs.IR (submitted 13 Dec 2026; announced 18 Dec 2026)
   * TL;DR: Meta trains a tiny verifier on the generator's own implemented N-best beam pool, aligning post-training with the multi-positive item ranking that serving actually performs.
   * Key techniques:
     - Frozen generator produces the implemented N-best item pool; NBV only trains a 3.23-4.82M-parameter ranker, 0.06-0.19% of generator size
     - Uses frozen history states, candidate SID embeddings and sequence scores to raise aggregate probability of relevant in-pool items over generator distractors
     - Generation, beam search and SID-to-item grounding all remain fixed, isolating the scoring stage
     - Parameter-matched DIN adaptation serves as a control; fixed and daily NBV variants are evaluated on four OpenOneRec backbones and YaMBDa-5B
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 9/10** — formalizes why teacher-forced NTP diverges from serving under SID collisions and invalid routes, then fixes ranking without retraining generation
     - **Fairness: 3/10** — no explicit fairness objective; pool-matched supervision may reduce arbitrary collision-driven exclusions
     - **Robustness: 8/10** — 16 task/backbone/metric comparisons, a parameter-matched control and both fixed and daily refresh settings
     - **Impact: 9/10** — +13.7-14.6% Recall@32 and +14.2-16.2% Pass@32 on short-video rec plus substantial ads gains in a serving-aligned setup

3. **Generalize or Remember? Rethinking Generative Recommendation from a Data-Centric Perspective (MemOPSD)**
   * Affiliation: Hefei University of Technology / National University of Singapore / Singapore Management University — *(Yu Wang, Yonghui Yang, Le Wu, Pengyang Shao, Yunshan Ma, Richang Hong)*
   * Link: [arxiv.org/abs/2612.28748](https://arxiv.org/abs/2612.28748)
   * Venue: arXiv preprint, cs.IR (submitted 17 Dec 2026; announced 18 Dec 2026)
   * TL;DR: MemOPSD splits interactions into memory and generalization subsets and transfers a memory-specialized teacher's knowledge only along student-generated SID trajectories where memorization is needed.
   * Key techniques:
     - Data-centric partition based on whether a target transition recurs across users, exposing gradient conflict between memory and generalization samples
     - Memory-specialized teacher selectively distilled into memory samples while the original GR objective is kept on every instance
     - On-policy distillation follows the student's own generated SID states instead of fixed prefixes that mismatch inference
     - Experiments across three benchmarks and four GR backbones; Apache-2.0 code packages configs for Amazon Reviews 2023 and Steam
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/wangyu0627/MemOPSD](https://github.com/wangyu0627/MemOPSD): 82 files, 62 Python sources, Apache-2.0, per-dataset and per-backbone configs, environment.yml and analysis scripts; datasets not bundled and last push predates the paper
     - **Novelty: 8/10** — turns the generalize-versus-remember trade-off into an explicit data partition with on-policy selective distillation
     - **Fairness: 4/10** — recurring transitions are cross-user patterns, but no demographic or exposure-fairness study is provided
     - **Robustness: 7/10** — consistent gains on three datasets and four backbones, with ablations on teacher selectivity and on-policy states
     - **Impact: 7/10** — practical training recipe for GR systems, though still an unrefereed preprint without deployment evidence

4. **FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation (FaithProfile-Bench)**
   * Affiliation: Hong Kong Polytechnic University / LightSpeed / CUHK-Shenzhen / The University of Queensland — *(Xiao Chen, Xiangmeng Wang, Haitao Li, Changyi Ma, Hongzhi Yin, Qing Li)*
   * Link: [arxiv.org/abs/2612.28814](https://arxiv.org/abs/2612.28814)
   * [Also published on 2026-12-22] — re-hit: 1
   * Venue: KDD 2027, Dataset and Benchmark Track; arXiv preprint, cs.IR (submitted 17 Dec 2026)
   * TL;DR: A claim-level benchmark audits whether LLM-written user profiles actually reflect interaction histories, and finds existing faithfulness evaluators especially weak on temporal distortions.
   * Key techniques:
     - 1,021 profiles from 10 LLMs over three public recommendation datasets with claim-level evidence annotations and binary profile-level labels
     - Five-category error taxonomy separating static errors from temporal distortions; static descriptive and dynamic temporal faithfulness scored separately
     - Counterfactual Temporal Faithfulness (CTF) compares profiles from original versus time-reversed histories to test whether ordering claims respond to the intervention
     - Evaluator audit shows poor transfer of representative faithfulness judges, especially for temporal errors
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — [github.com/ShawnChenn/FaithProfileBench](https://github.com/ShawnChenn/FaithProfileBench): 29 files with 1,021-profile JSONL, labels, data card, 20 Python baseline/eval scripts including CTF and temporal judges, pushed on the announcement day; no LICENSE
     - **Novelty: 8/10** — first claim-level, evidence-grounded benchmark of profile faithfulness with a counterfactual temporal diagnostic
     - **Fairness: 7/10** — audits profile hallucination and temporal misrepresentation that can systematically distort user modelling, though not demographic bias
     - **Robustness: 8/10** — 10 LLMs, three datasets, claim-level annotations and a controlled history-reversal intervention
     - **Impact: 8/10** — accepted to KDD 2027's Dataset and Benchmark Track and supplies an evaluation layer missing from LLM-based recommenders

5. **STOP: Sparse Task-Orthogonal Projections for Controlled Sharing in Multi-Task Recommendation (STOP)**
   * Affiliation: Walmart Global Tech — *(Yiming Che, Rajdeep Arora, Omid Memarrast, Ali Yaqoob, Sinduja Subramaniam, Evren Korpeoglu)*
   * Link: [arxiv.org/abs/2612.27439](https://arxiv.org/abs/2612.27439)
   * Venue: arXiv preprint, cs.LG/cs.IR (submitted 16 Dec 2026; announced 18 Dec 2026)
   * TL;DR: Walmart's STOP variant of CGC splits a single embedding table into learned shared and private subspaces and uses sparsemax gates so sparse tasks can borrow strength without dense-task gradient interference.
   * Key techniques:
     - One learned orthonormal basis partitions each task input into shared and private subspaces
     - Stop-gradient lets shared experts write only to the shared subspace, bounding per-sample gradient conflicts to a tunable-rank subspace
     - Sparsemax gates let a task opt out of shared experts exactly, unlike softmax's strictly positive weights
     - Theoretical iff condition on task views outside the shared subspace; evaluated on KuaiRand-1K, QK-Video and an industrial dataset
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — controls both embedding-map and shared-expert interference routes with 0.1-0.7% extra parameters and a single table
     - **Fairness: 3/10** — improves the rarest tasks' AUC, but framed as task sparsity rather than user-group fairness
     - **Robustness: 8/10** — three datasets, explicit gradient-conflict condition, comparisons to PLE, CGC and STEM with parameter accounting
     - **Impact: 7/10** — deployable industrial multi-task architecture; +0.89 mean AUC over CGC with 18% fewer parameters than a second PLE level

6. **Understanding Distribution Structure on Calibrated Recommendation Systems: A Study on Genre-Based Movie Recommendation (Calibrated Distribution)**
   * Affiliation: University of Klagenfurt / Institute of Computing, Federal University of Bahia — *(Diego Corrêa da Silva, Denis Robson Dantas Boaventura, Mayki dos Santos Oliveira, et al.)*
   * Link: [arxiv.org/abs/2612.27576](https://arxiv.org/abs/2612.27576)
   * Venue: IEEE Transactions on Big Data (submitted); arXiv preprint, cs.IR (16 Dec 2026)
   * TL;DR: A five-fold study shows movie-genre preference groups are weak and coarse, and that calibration partially restores preference-group assignments that candidate generation destroys.
   * Key techniques:
     - Fits 15 labeling models to user genre-preference distributions on three movie datasets and projects later pipeline stages onto the discovered groups
     - Matching-invariant ARI/AMI for chance-corrected group preservation, Silhouette for cohesion, plus dispersion and approximate statistical tests
     - Traces preference, candidate-item and recommendation-list distributions across the calibrated pipeline
     - Shows calibration weights from 0.1 to 1.0 swap items without changing list genres or miscalibration in the tested divergence
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [github.com/DiegoCorrea/Clustering_Calibration](https://github.com/DiegoCorrea/Clustering_Calibration): 341 files with 78 Python sources, 226 data/result files, Sphinx docs and environment.yml; license marker is NOASSERTION and last push is 18 Nov 2026
     - **Novelty: 6/10** — diagnostic rather than a new recommender, but applies matching-invariant clustering validation to calibration stages
     - **Fairness: 7/10** — directly studies preservation of minority genre preference groups through candidate generation and calibration
     - **Robustness: 7/10** — three datasets, 15 labeling models, five folds and chance-corrected measures with dispersion estimates
     - **Impact: 5/10** — useful negative result for calibrated rec research; narrow scope and no deployment evidence

7. **Injecting Flashback-Style Spatio-Temporal Signals into Self-Attention for POI Recommendation (STARec)**
   * Affiliation: Independent Researcher / Jiangxi Normal University — *(Yijie Zhang, Congcong Ma)*
   * Link: [arxiv.org/abs/2612.28530](https://arxiv.org/abs/2612.28530)
   * Venue: arXiv preprint, cs.IR (submitted 17 Dec 2026; announced 18 Dec 2026)
   * TL;DR: STARec modulates self-attention scores with periodicity, temporal decay and geographic distance, finding that spatial modulation helps while the temporal term can hurt on sparse POI data.
   * Key techniques:
     - SpatioTemporal Attention (STAttention) adds a temporal term combining periodicity and decay plus a distance-decay spatial term to the attention score
     - Additive causal mask and softmax normalization keep parallel computation and avoid negative-score issues from naive flashback transfer
     - Distance-aware negative sampling picks the 1,000 locations nearest the user's last location for a harder, spatially realistic evaluation
     - Ablations show lower training loss does not imply better test performance and the temporal term is redundant on sparse data
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 6/10** — adapts flashback-style modulation to causal self-attention with an additive mask rather than a recurrent update
     - **Fairness: 3/10** — no bias or fairness analysis beyond geographic distance modelling
     - **Robustness: 6/10** — two POI datasets with hard negatives and honest ablations, but gains are dataset-conditional and SASRec still wins on Foursquare
     - **Impact: 5/10** — informative eight-page preprint for sequential POI modelling without production validation

8. **Consensus-Anchored Expansion for Noise-Resilient Re-ranking (AgreRank)**
   * Affiliation: University of Delaware / Microsoft — *(Nischal Subedi, Cencheng Shen)*
   * Link: [arxiv.org/abs/2612.27849](https://arxiv.org/abs/2612.27849)
   * Venue: SIGIR 2026 paper, extended version with statistical supplement; arXiv preprint, cs.IR (17 Dec 2026)
   * TL;DR: AgreRank expands queries only through documents on which sparse and dense retrievers agree, using geometric gating to keep expansion from drifting away from the original intent.
   * Key techniques:
     - Anchor documents selected by sparse-dense consensus rather than either retriever's unilateral confidence
     - Geometric gating suppresses semantic drift during query expansion
     - Same retrieval and 33M-parameter cross-encoder models used across Dense+CE, RRF+CE and AgreRank comparisons
     - Copula-based joint upper-tail analysis factors consensus enrichment into likelihood ratios and bounds it under non-random TREC judgements
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/Nischal1011/agrerank-retrieval](https://github.com/Nischal1011/agrerank-retrieval): 124 files with 53 Python sources, TREC document/preprocessed JSON data and analysis scripts, pushed 17 Dec 2026; no LICENSE
     - **Novelty: 8/10** — turns retriever agreement into a verified expansion signal with a statistical account of why candidate-pool selection attenuates it
     - **Fairness: 5/10** — mitigates semantic-drift false positives but does not audit exposure or demographic bias
     - **Robustness: 8/10** — TREC DL 2021/2022, +3.4-5.7% over Dense+CE, no extra parameters or training, and theoretical bounds under missing judgements
     - **Impact: 7/10** — SIGIR 2026 re-ranking result with a practical, model-free alternative to scaling cross-encoders

9. **From Relevance to Utility: Yuanbao Search for LLM Agents (Yuanbao Search)**
   * Affiliation: Tencent Inc. / Wuhan University — *(Yu Lu, Lixin Zou, Jane Xi, et al.)*
   * Link: [arxiv.org/abs/2612.29115](https://arxiv.org/abs/2612.29115)
   * Venue: arXiv preprint, cs.IR, technical report (submitted 17 Dec 2026)
   * TL;DR: Tencent Yuanbao unifies retrieval, ranking and document selection for LLM agents under a Query-Specific Rubric of document-set utility, improving answer quality 11.30% in production.
   * Key techniques:
     - Coarse-to-fine pipeline produces a query-specific rubric defining utility for individual documents and document sets
     - Labeler predicts document utility for retrieval and ranking; a fixed rubric evaluator trains an offline selection teacher
     - Online Gist Selector is distilled from the teacher and reads a compact candidate pool of a few Gist states
     - FineGist computes segment-level Gist memory offline and freezes it after multi-task pre-training; hierarchical KV reuse cuts document-side storage
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — replaces human-centric relevance with rubric-defined utility for sets, jointly across retrieval, ranking and selection
     - **Fairness: 4/10** — utility defined per query may reduce one-size-fits-all ranking bias, but no group-fairness evaluation is reported
     - **Robustness: 8/10** — offline teacher, fixed evaluator, latency-budget analysis and compressed ranker kept close to the uncompressed upper bound
     - **Impact: 9/10** — deployed in Yuanbao Search with +11.30% end-to-end answer quality over the online production baseline

10. **SlimPer: Make Personalization Model Slim and Smart (SlimPer)**
   * Affiliation: Meta Platforms, Inc. — *(Siqi Wang, Xianjie Chen, Shaofeng Deng, et al.)*
   * Link: [arxiv.org/abs/2607.12281](https://arxiv.org/abs/2607.12281)
   * Venue: arXiv preprint, cs.IR (v1 Jul 2026; v2 revised 17 Dec 2026 with online A/B results)
   * TL;DR: Meta reframes personalized ranking as iterative refinement of a fixed-size user-item knowledge base, decoupling model depth from history length and enabling 10k+ historical events in production.
   * Key techniques:
     - Each layer selectively queries raw multi-modal user-side tokens, computes explicit relevance matching and updates a compact knowledge base in O(N) cost
     - Fixed-size intermediate representation keeps compute and memory independent of user history length
     - Request-only optimization shares one copy of user-side tokens across all candidate items
     - Unifies sparse, dense and sequence features; layer attention weights expose which history events drive each prediction
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — argues recommendation lacks token-level supervision and replaces autoregressive-style large intermediates with fixed-size iterative refinement
     - **Fairness: 4/10** — interpretable event attention aids diagnosis, but no fairness metric is evaluated
     - **Robustness: 8/10** — v2 adds online A/B, OneTrans comparison, public KuaiRand-27K evaluation and extra ablations
     - **Impact: 9/10** — deployed on Instagram Reels and Feed with measurable engagement gains and streamlined serving

11. **A Description is Worth a Million Clicks (Description vs CF)**
   * Affiliation: Max Planck Institute for Intelligent Systems / Tübingen AI Center / University of Copenhagen / Cornell University / ELLIS Institute Tübingen — *(André F. Cruz, Andreas Bjerre-Nielsen, Jon Kleinberg, Rediet Abebe)*
   * Link: [arxiv.org/abs/2612.27582](https://arxiv.org/abs/2612.27582)
   * Venue: arXiv preprint, cs.IR (submitted 6 Nov 2026; announced 18 Dec 2026)
   * TL;DR: A zero-shot LLM given only item descriptions and past reviews matches collaborative filtering trained on about one million interactions across six Amazon and Goodreads datasets.
   * Key techniques:
     - Compares heavily tuned collaborative filtering against a zero-shot LLM using only free-form descriptions and review histories
     - Distills text into thousands of interpretable item characteristics and each user's stated preferences over them
     - Shows distilled characteristics predict choices as well as raw text, supporting a Lancaster-style bundle-of-characteristics account
     - Fixed-form interaction and free-form text representations are complementary and jointly outperform either alone
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — recasts preference elicitation as language-grounded characteristic matching rather than interaction-only CF
     - **Fairness: 6/10** — stated-preference text can expose preferences that sparse interaction logs miss, though no formal fairness audit is included
     - **Robustness: 7/10** — six large-scale Amazon and Goodreads datasets with tuned CF baselines and interpretable feature distillation
     - **Impact: 8/10** — strong evidence for zero-shot, cold-start-friendly preference modelling from a Kleinberg/Abebe-authored study

---

### Papers December 17

*Thursday, December 17, 2026. The 00:00 HKT run fired before arXiv's 09:00 HKT announcement, so all five `/list/<cat>/new` pages still read "Showing new listings for Wednesday, 16 December 2026" (cs.IR 12 new / 11 cross / 10 replacement; 1,417 unique IDs across cs.IR/AI/LG/CL/MM) — the unindexed Dec 16 announcement, since the last run was Dec 15 and there is no `### Papers December 16` section. Six strictly on-topic, genuinely new recommendation papers cleared the 5-paper floor with NO fallback / `date_list` (four primary new cs.IR listings plus two v2 revisions resurfacing in cross/replacement listings), all verified absent from the 1,321-ID master dedup set (README + both docs indexes + every monthly archive). WebSearch corroborated the gen-rec set; generic RAG, dense-retrieval, scientific-ranking and mobile-input work were excluded. **3 are open-source**: W3alpha / 2612.23017 (8/10, 148-file benchmark pipeline with 89 Python sources, baselines, result tables and a NEWS2ALPHA-MIT license, though the private news/interaction dataset is not bundled), CiRe / 2612.22996 (7/10, 670-file anonymous 4open.science release with 426 Python sources, all five bundled interaction datasets, per-dataset config grids and install scripts, no LICENSE) and LaMAR / 2510.18046 (6/10, 13-file repo with three fine-tuning scripts and eight zipped augmented-signal bundles, no LICENSE, last push March 2026), so By Opensource goes 312 -> 315. The 30-leaf mindmap adds W3alpha, CiRe and LaMAR and drops the three lowest-scored leaves (CLiF-DyG 5/10, FacetRec and TMGRec both 7/10), with all three layers surviving (Decision 10 / Representation 16 / Feature 4). Two replacement submissions — Directed Upstream Learning / 2612.04678 and TopoSID / 2612.20909 — got `[Also published on 2026-12-17]` side notes with `re-hit: 1` instead of duplicates. Housekeeping archives `### Papers December 5` and `### Papers December 6`, leaving Dec 7 - Dec 17 date sections in reverse chronological order.**

1. **What If Recommender Systems Were Circuits? (CiRe)**
   * Affiliation: Politecnico di Bari / Sapienza University of Rome / University of Edinburgh / University of Klagenfurt / Miniml.AI — *(Matteo Attimonelli, Claudio Pomo, Tommaso Di Noia, Dietmar Jannach, Antonio Vergari, Pasquale Minervini)*
   * Link: [arxiv.org/abs/2612.22996](https://arxiv.org/abs/2612.22996)
   * Venue: arXiv preprint, cs.IR/cs.LG (v1 dated 5 Oct 2026; announced 16 Dec 2026)
   * TL;DR: CiRe replaces the dot-product interaction head of a factorization recommender with a nonnegative squared probabilistic circuit, turning it into a tractable generative model trained by maximum likelihood without negative sampling.
   * Key techniques:
     - Plug-in circuit interaction head leaves the encoder architecture untouched and gives tractable exact inference, with its normalization over all pairs reducing to a contraction of Gram matrices
     - Maximum-likelihood training removes negative sampling from the main objective and supports probabilistic queries over user-item interactions
     - Evaluated over nine recommender architectures and five datasets with joint and conditional likelihood variants; circuit parametrization plus likelihood training gives the strongest top-k ranking
     - For simple encoders, dropping negative sampling also cuts training time, with per-architecture compute trade-offs analyzed
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [anonymous.4open.science/r/CiRe-2B56](https://anonymous.4open.science/r/CiRe-2B56/): 670-file release with 426 Python sources, full train/eval grid-search pipeline, per-dataset configs, install script, requirements.txt, README and all five bundled interaction datasets; anonymous hosting and no LICENSE temper reusability.
     - **Novelty: 7/10** — recasting the factorized interaction as a tractable nonnegative squared circuit with likelihood training is a distinct generative head rather than a new encoder or loss.
     - **Fairness: 0/10** — no bias, exposure or demographic analysis.
     - **Robustness: 7/10** — nine backbones, five datasets, two likelihood formulations and per-architecture cost analysis; still offline top-k benchmarks.
     - **Impact: 5/10** — no venue or production deployment stated, but a clean drop-in generative reformulation of the most common interaction primitive.

2. **W3alpha: A News-to-Alpha Benchmark for Utility-Driven Web3 Recommendation and Trading Backtesting (W3alpha)**
   * Affiliation: CoinMeta / University of Chinese Academy of Sciences / City University of Hong Kong / The University of Queensland / The Ohio State University / National University of Singapore — *(Jining Luan, Hongji Li, Boyi Zhang, Zihao Rao, Xinyu Fang, Hao Zeng, Ersheng Ni, Hanwen Du, Yongxin Ni, Youhua Li)*
   * Link: [arxiv.org/abs/2612.23017](https://arxiv.org/abs/2612.23017)
   * Venue: arXiv preprint, cs.IR (v1 dated 7 Oct 2026; announced 16 Dec 2026)
   * TL;DR: W3alpha couples news recommendation ranking with downstream trading utility, pairing four years of Web3 news and interactions with a backtesting protocol that measures returns and risk beyond CTR-style metrics.
   * Key techniques:
     - Industrial Web3 benchmark with 732K curated news articles, 9.7K users and millisecond-resolution timestamps aligned to market data
     - News-to-Alpha protocol converts timestamp-valid recommended news into FinBERT sentiment factors and a market memo consumed by an agentic trading evaluator
     - Jointly reports ranking metrics (AUC, MRR, NDCG, Recall, Precision) and trading utility (cumulative return, S.D., Sharpe ratio, max drawdown) under shared transaction costs and market frictions
     - Controlled backtests across diverse recommenders reveal return/risk patterns and sentiment-consistency effects hidden by ranking metrics alone
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/Decilix-Intelligence/web3-alpha](https://github.com/Decilix-Intelligence/web3-alpha): 148-file pipeline with 89 Python sources, baselines, evaluator, benchmark scripts, result tables, CONTRIBUTING and a NEWS2ALPHA-MIT license; the private news/interaction dataset is deliberately not bundled, so end-to-end reproduction needs external data.
     - **Novelty: 6/10** — the ranking-plus-backtesting protocol is a new evaluation angle for news recommendation, but the recommenders evaluated are existing models.
     - **Fairness: 0/10** — no bias, exposure or demographic analysis.
     - **Robustness: 6/10** — diverse recommenders, four-year windows and explicit trading frictions; single-platform Web3 data limits generality.
     - **Impact: 5/10** — no venue stated; a useful industrial benchmark that reframes recommendation value around economic utility.

3. **Cascade-Balanced Optimization: Learning to Interact with Rules for E-commerce Relevance Modeling (CBO)**
   * Affiliation: Beihang University / Shanghai Dewu Information Group Co., Ltd. / Shanghai Jiao Tong University / UNSW Sydney — *(Xizi Luo, Xiangjiang Tang, Yifan Ma, Li Huang, Weida Zhu, Renqian Zhang, Zian Zhai)*
   * Link: [arxiv.org/abs/2612.22992](https://arxiv.org/abs/2612.22992)
   * Venue: arXiv preprint, cs.IR (v1 dated 5 Oct 2026; announced 16 Dec 2026)
   * TL;DR: CBO lets an LLM select applicable relevance rules from a compact index and triggers staged decisions, then normalizes training objectives across semantic units and decision stages so long trajectories do not dominate gradients.
   * Key techniques:
     - Learned rule interaction: the model picks relevant rules per query-item pair from an index and the environment returns full rule texts for reasoning and staged decisions
     - Cascade-Balanced Optimization hierarchically normalizes objectives across semantic units and active decision stages, decoupling optimization weight from token count and trajectory depth
     - Instantiated for both supervised fine-tuning and group relative policy optimization (GRPO)
     - On a 60K-pair industrial benchmark reaches 85.83% accuracy and 83.77% Macro-F1, beating the strongest structured-RL baseline by 1.24 / 1.53 points with ablations on all three components
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository link in the paper.
     - **Novelty: 7/10** — learned rule selection plus cascade-balanced objective normalization over variable-depth structured trajectories is a distinct RL recipe for relevance labeling.
     - **Fairness: 0/10** — no bias or exposure analysis.
     - **Robustness: 6/10** — one industrial benchmark with thorough ablations, but no cross-domain validation.
     - **Impact: 5/10** — concrete deployed-style accuracy gains on e-commerce relevance, no venue stated.

4. **A Framework for Skill Gap Detection and Training Recommendation Using Large Language Models and Reasoning (Skill Gap Training Rec)**
   * Affiliation: Luxembourg Institute of Science and Technology / Université Côte d'Azur, I3S, CNRS / Agence pour le développement de l'emploi — *(Cédric Pruski, Celia Da Costa Pereira, Marcos Da Silveira, Gabriele Marconi, Marie Gallais, Andrea G. B. Tettamanzi)*
   * Link: [arxiv.org/abs/2612.24647](https://arxiv.org/abs/2612.24647)
   * Venue: arXiv preprint, cs.IR (submitted 15 Dec 2026; ACM format, 24 pages)
   * TL;DR: A two-stage hybrid framework first uses LLMs to annotate jobs and courses with ESCO concepts and a graph disambiguator, then applies a logic-based engine to recommend pedagogically relevant training for a learner's target career path.
   * Key techniques:
     - LLM enrichment of job ads, résumés and course descriptions with European Skills, Competences, Qualifications and Occupations (ESCO) concepts
     - Graph-based disambiguation aligns generated annotations with standardized taxonomy concepts for semantic consistency and interoperability
     - Logic-based recommendation engine matches learner competencies and target career paths to training opportunities under a search-as-learning paradigm
     - Evaluated on real-world data with a manually annotated corpus and expert assessment from HR specialists
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository link in the paper.
     - **Novelty: 5/10** — the LLM-plus-symbolic-reasoning pipeline is a competent application of established components to workforce upskilling rather than a new recommendation method.
     - **Fairness: 1/10** — targets individual upskilling and employability but performs no explicit group-fairness or exposure audit.
     - **Robustness: 5/10** — real datasets with manual annotation and HR expert assessment; scope limited to one labor-market setting.
     - **Impact: 3/10** — no venue stated and a narrow workforce-development domain with modest reach for generative recommendation.

5. **Obliviate: Efficient Unlearning in Recommender Systems (Obliviate)**
   * Affiliation: Sony Research India / Graphic Era University, India — *(Tushar Prakash, Brijraj Singh, Niranjan Pedanekar, Narayan Chaturvedi)*
   * Link: [arxiv.org/abs/2607.22665](https://arxiv.org/abs/2607.22665)
   * Venue: ICML 2026; arXiv v2 cs.AI (v1 30 Jun 2026, revised 15 Dec 2026)
   * TL;DR: Obliviate removes requested user interactions from a trained recommender with a two-stage, low-rank-adapter unlearning pipeline that preserves ranking utility at a fraction of full-retraining cost.
   * Key techniques:
     - Stage one uses a Low-Rank Unlearning Adapter (LUA) with a lightweight Hessian proxy for curvature-aware downdating through localized adapters instead of full parameters
     - Stage two applies Locality-Aware Calibration (LAC), updating only adapter parameters with ranking-based forgetting objectives and knowledge distillation to retain utility
     - Targets the three unlearning criteria of completeness, utility and efficiency under GDPR/CCPA-style right-to-be-forgotten requirements
     - Extensive empirical evaluation reports high forgetting with minimal recommendation-quality loss and substantially reduced compute
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; the PDF's footnote is only a naming aside about the Harry Potter charm.
     - **Novelty: 6/10** — curvature-aware low-rank downdating plus ranking-objective adapter calibration is a substantive extension of recommender unlearning.
     - **Fairness: 1/10** — addresses privacy and the right to be forgotten, tangential to distributional fairness; no group-level analysis.
     - **Robustness: 7/10** — evaluated across multiple recommenders and datasets with explicit completeness/utility/efficiency metrics.
     - **Impact: 6/10** — ICML 2026 acceptance and a practical privacy-compliance lever for large-scale recommenders.

6. **Language Models as Semantic Augmenters for Sequential Recommenders (LaMAR)**
   * Affiliation: Texas A&M University — *(Mahsa Valizadeh, Xiangjue Dong, Rui Tuo, James Caverlee)*
   * Link: [arxiv.org/abs/2510.18046](https://arxiv.org/abs/2510.18046)
   * Venue: LREC 2026; arXiv v2 cs.CL (v1 20 Oct 2025, revised 15 Dec 2026)
   * TL;DR: LaMAR uses few-shot LLMs to infer latent usage scenarios, item intents and thematic summaries from item metadata, then injects those generated signals into sequential recommenders as extra semantic context.
   * Key techniques:
     - Few-shot LLM generation of auxiliary contextual signals that augment sparse item-ID interaction sequences
     - Integration of generated signals into benchmark sequential modeling backbones as a data-centric enrichment step rather than an architecture change
     - Analysis shows the generated signals have high semantic novelty and diversity, increasing downstream representational capacity
     - Positions LLMs as semi-automatic creators of training data and language resources for recommendation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 6/10** — [github.com/mahsavalizadeh/LaMAR](https://github.com/mahsavalizadeh/LaMAR): 13 files with three fine-tuning/analysis Python scripts, README and eight zipped augmented-signal bundles; no LICENSE, external RecFormer dependency and Google-Drive-hosted domain data, last push March 2026.
     - **Novelty: 6/10** — a data-centric LLM-as-augmenter framing distinct from LLM-as-encoder/retriever work, though generation plus augmentation is a familiar pattern.
     - **Fairness: 0/10** — no bias or exposure analysis.
     - **Robustness: 6/10** — multiple benchmark domains and semantic-novelty analysis; enrichment quality depends on the generating LLM.
     - **Impact: 5/10** — LREC 2026 publication with a reusable generated-signal resource, modest uptake in the generative-recommendation literature.

*[Second pass at 23:05 HKT. All five `/list/<cat>/new` pages read "Showing new listings for Thursday, 17 December 2026" (cs.IR 17 new / 5 cross / 13 replacement), so the strict 24-hour window was live. Six strictly on-topic, genuinely new recommendation papers cleared the 5-paper floor with NO fallback / `date_list` (four primary new cs.IR listings, one cs.CV/cs.IR new listing and one cs.IR/cs.CV new listing), all verified absent from the 1,258-ID master dedup set (README + both docs indexes + monthly archives). WebSearch and the curated CTR-scaling pool corroborated the set; generic RAG, dense-retrieval, document/legal retrieval and scientific-agent work were excluded. **1 is open-source**: IRR / 2612.26040 (8/10, MIT-licensed 56-file `siqi-du77/irr-product-id` with three Python analysis scripts, Jupyter notebooks, bundled Amazon/RP2K data manifests, config and result tables — a reproduction/analysis package rather than the full VLM pipeline), so By Opensource goes 315 -> 316; the 30-leaf mindmap adds IRR under Representation / Frameworks & Benchmarks and drops the lowest-scored leaf LaMAR (6/10), with all three layers surviving (Decision 10 / Representation 17 / Feature 3). GameHook / 2612.23903 joins the README RL keyword section. No re-hits: the on-topic replacement submissions (ARAG / 2506.21931, Semantic-ID credit-assignment pair 2609.29973 & 2609.29983, NSGR / 2604.05314) were legacy items already archived in 2026_06/2026_09 and were skipped as already indexed. Housekeeping needs no archive move (cutoff Dec 7, README oldest Dec 7).]*

7. **Generative Contextual Ranking: Request-Level Global Optimization of Recommendation Slates (GCR)**
   * Affiliation: Meta AI, Menlo Park, USA — *(Lawrence Liu, Wenjie Hu, Renjie Jiang, Bin Kuang, Xuezhu Tian, Li Yu, Bin Ren, Maggie Wu, Songbin Liu, Peng Wu, Linna Du, Tianqi Lu, Ziliang Zhao, Xuhang He, Yuting Zhang, Rui Li, Qunshu Zhang, Ji Liu)*
   * Link: [arxiv.org/abs/2612.25623](https://arxiv.org/abs/2612.25623)
   * [Also published on 2026-12-21] — re-hit: 1
   * Venue: arXiv preprint, cs.IR/cs.LG (submitted 15 Dec 2026; announced 17 Dec 2026)
   * TL;DR: GCR replaces independent user-item scoring with autoregressive, request-level construction of a recommendation slate, conditioning each pick on the user history and the items already placed.
   * Key techniques:
     - Autoregressive slate decoding selects an item given the history plus already-placed items, capturing topical redundancy, complementarity and position dependence
     - Lightweight architectural change insertable at any ranking stage without a full-stack rewrite
     - Serving optimizations (GPU rescoring and rule execution) recover roughly 10x of the autoregressive decoding throughput cost
     - Evaluated on a large-scale short-form video platform and a public benchmark with offline gains and statistically significant online lifts
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository link in the paper.
     - **Novelty: 7/10** — request-level autoregressive slate generation is a distinct departure from independent pair scoring, though slate reranking itself is a known paradigm.
     - **Fairness: 0/10** — diversity/redundancy is motivated but no bias, exposure or demographic fairness analysis is performed.
     - **Robustness: 7/10** — large-scale platform plus public benchmark and controlled compute-matched comparisons; comment-prediction quality regressed under candidate-reads-prefix in one analysis.
     - **Impact: 8/10** — Meta AI deployment on a short-form video platform with significant online watch-time gains.

8. **CaVE: Comparable-Value Mixture-of-Experts for Ranking Heterogeneous Conversions (CaVE)**
   * Affiliation: Walmart Global Tech, Sunnyvale, CA, USA — *(Keerthi Gopalakrishnan, Aysenur Inan, Abhinav Prakash, Yokila Arora, Sushant Kumar, Kannan Achan)*
   * Link: [arxiv.org/abs/2612.25649](https://arxiv.org/abs/2612.25649)
   * Venue: arXiv preprint, cs.IR (submitted 15 Dec 2026; announced 17 Dec 2026)
   * TL;DR: CaVE formalizes heterogeneous entity ranking and maps unlike conversion labels (binary, counts, dollars) to a common expected-value scale so a shared MoE ranker can compare them fairly.
   * Key techniques:
     - Maps each raw label to a common conversion event with an externally estimated causal value term so per-type probabilities become comparable
     - Type-conditioned gate routes a shared expert pool to prevent representation collapse across conversion types
     - Two heads give a controllable value-coverage choice: CaVE-M keeps value out of training (vNDCG 0.762, can retarget without retraining) while CaVE-V folds value in (broader coverage 0.622) and is the deployed variant
     - Large online A/B against a conversion-optimized production ranker lifted 30-day customer lifetime revenue by 0.48% and click-through per user by 16%
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository link in the paper.
     - **Novelty: 7/10** — formalizing heterogeneous entity ranking with a comparable-value MoE and dual value-coverage heads is a substantive ranking contribution.
     - **Fairness: 2/10** — the value-coverage trade-off prevents collapse onto a single conversion type, a mild exposure-type consideration, but no demographic or group fairness analysis.
     - **Robustness: 7/10** — offline metrics plus a large online A/B with explicit value/coverage analysis; single promotional-slot setting, no cross-domain validation.
     - **Impact: 8/10** — deployed at Walmart Global Tech with measurable revenue and CTR gains.

9. **RecFormer: Unified Feature Interaction and Sequence Modeling from Co-Scaling to Industrial Serving (RecFormer)**
   * Affiliation: Tencent Inc., Shenzhen, China — *(Tingyu Jiang, Yuan Le, Jianyang Zhai, Yang Feng, Xiongwen Yang, Chunwen Pan, Xin Xiong, Bin Hu, Kai Fu, Yunxing Xin, Chenhao Qiu, Tianxing Bu, Chengrui Zhang, Ling Chen, Zikai Xu, Zidong Gao, Chen Cai, Yufan Bai, Wei Wei, Xinyu Lv, Jianan Wang, Zexuan Cheng, Yuan Wang, Yue Liu, Xiangyu Zhang, Luxin Zhang, Anan Liu, Jiulong You, Jun Zhang, Lifeng Wang, Zhaoren Wu, Jie Jiang)*
   * Link: [arxiv.org/abs/2612.26106](https://arxiv.org/abs/2612.26106)
   * Venue: arXiv preprint, cs.IR (submitted 16 Dec 2026; announced 17 Dec 2026)
   * TL;DR: RecFormer is a unified encoder-decoder backbone for dense-sequence co-scaling in industrial ranking, pairing domain-aware and target-aware sequence encoders with a SeqDecoder for heterogeneous feature interaction.
   * Key techniques:
     - Domain-Aware SeqEncoder (DASE) applies domain-specific attention per behavior domain without candidate conditioning for efficient encoding; Target-Aware SeqEncoder (TASE) updates compact Seq Memory Tokens with candidate feedback
     - SeqDecoder reads encoded sequences and Seq Memory Tokens into non-sequential tokens; value-aware group-wise tokenizer and Auto-Split residual enhance cross-field interaction
     - Co-designed serving stack with ragged operators, agentic kernel fusion, user-shared precomputation and mixed-precision inference; multi-channel distillation from an 11.5B teacher to a 3.5BA1.9B student
     - Full-traffic deployment in Weixin Video Accounts Ads pCVR: RecFormer-1.1B gives +2.16% GMV over MixFormer-1.1B and scaling to 3.5BA1.9B adds another +3.12%
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository link in the paper.
     - **Novelty: 6/10** — DASE/TASE with Seq Memory Tokens is an engineering-heavy extension of the unified feature-interaction-plus-sequence-modeling family rather than a new paradigm.
     - **Fairness: 0/10** — no bias, exposure or demographic fairness analysis.
     - **Robustness: 8/10** — public benchmarks, an industrial ads dataset, component ablations and two rounds of full-traffic online A/B.
     - **Impact: 9/10** — full-traffic Weixin Video Accounts Ads deployment with cumulative GMV gains and a 32-author industrial team.

10. **Where Taste Meets Intent: Relevance-Gated Personalization for Apple Music Search — arXiv 2612.26242**
   * Affiliation: Apple — *(Vishalaksh Aggarwal, Suriya Venkatesan, Jagan Varadarajan, Nick Tucey, Santosh Shankar)*
   * Link: [arxiv.org/abs/2612.26242](https://arxiv.org/abs/2612.26242)
   * Venue: ECIR 2027 Industry Day (LNCS, Springer); arXiv preprint, cs.IR (submitted 16 Dec 2026)
   * TL;DR: A lightweight relevance-gated personalization layer for Apple Music search that blends a mean-pooled user embedding into the ranker while gating on relevance to avoid filter bubbles.
   * Key techniques:
     - User embedding is mean-pooled from item embeddings in the user history, requiring no separate user tower or additional training
     - Relevance-gated score combines user features with the base ranker and prevents filter bubbles; personalization pairs a discovery signal (taste similarity) with play-count affinity
     - Degrades gracefully when no history is available
     - US storefront online A/B yields +0.26% overall conversion and +0.56% on affected sessions; now deployed worldwide
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository link in the paper.
     - **Novelty: 5/10** — mean-pooled embeddings plus a relevance gate is a lightweight, solid engineering solution rather than a new recommendation method.
     - **Fairness: 3/10** — explicitly designs the relevance gate to prevent filter bubbles, a diversity/exposure concern, but no formal fairness audit.
     - **Robustness: 6/10** — graceful no-history degradation and a worldwide deployment, though reported effect sizes are small and limited to search.
     - **Impact: 7/10** — ECIR 2027 Industry Day acceptance and worldwide deployment at Apple Music.

11. **Hook First, Play Real: Balancing Personalization and Gameplay Fidelity in Game Video Advertising (GameHook)**
   * Affiliation: University of Science and Technology of China / Kuaishou Technology / National University of Singapore — *(Ruoxuan Xia, Yiyan Xu, Xinting Hu, Xiaoyou Zhou, Jiayi Lyu, Haodong Chen, Wei Jiang, Jiaming Zhang, Liu Zhaojie, Wenwu Ou, Wenjie Wang, Fuli Feng)*
   * Link: [arxiv.org/abs/2612.23903](https://arxiv.org/abs/2612.23903)
   * Venue: arXiv preprint, cs.CV/cs.IR (submitted 15 Dec 2026; announced 17 Dec 2026)
   * TL;DR: GameHook combines personalized generative hooks with authentic gameplay footage through a multi-agent framework, using group-level preferences and RL to make game video ads engaging without hallucinating game visuals.
   * Key techniques:
     - Hybrid generation paradigm pairs personalized generative hooks with authentic gameplay to keep interest alignment without compromising gameplay fidelity
     - Hook-centric multi-agent framework models group-level preferences and coordinates specialized agents for narrative planning, hook generation/refinement and audiovisual composition
     - Two-stage optimization: supervised fine-tuning for hook planning plus reinforcement learning guided by a reward model trained on 14 million real-world user interaction records
     - Real-world online A/B at industrial scale shows significant gains in advertising engagement and game participation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; only a project page is given and the paper states code/checkpoints/dataset release is planned.
     - **Novelty: 7/10** — hybrid generative hooks over authentic gameplay with a hook-centric multi-agent RL pipeline is a distinct advertising-generation framework.
     - **Fairness: 0/10** — no bias, exposure or demographic fairness analysis.
     - **Robustness: 7/10** — real-world online A/B at industrial scale with a reward model trained on 14M interactions; single advertising domain.
     - **Impact: 8/10** — deployed at Kuaishou scale with significant engagement and game-participation gains.

12. **Beyond the Top-K: Iterative Retrieval Refinement Lets a Weak Retriever Identify Products (IRR)**
   * Affiliation: Harvard University / Santa Clara University / Stanford University / Harvard Medical School / University of California, Los Angeles / Washington University in St. Louis — *(Siqi Du, Zhiyuan Peng, Yuwen Zhang, Wen Shi, Guanchu Wu, Bing Xue)*
   * Link: [arxiv.org/abs/2612.26040](https://arxiv.org/abs/2612.26040)
   * Venue: FrontierIR @ AAAI 2027; arXiv preprint, cs.IR/cs.CV (submitted 16 Dec 2026)
   * TL;DR: IRR is a training-free loop in which a VLM's label decisions narrow the retrieval scope over a catalog hierarchy so a weak retriever can identify the exact product in a real-world photo.
   * Key techniques:
     - Training-free iterative refinement: each round retrieves within the current scope, the VLM chooses among retrieved labels, and the kept labels define the next scope until a product is picked
     - Follows the catalog label hierarchy coarse-to-fine and keeps every option within a calibrated log-probability margin of the most likely one
     - An 8B VLM with a CLIP retriever raises accuracy from 28.8% to 55.7% on Amazon customer photos and 40.1% to 50.7% on RP2K shelf images, beating single-pass top-15 coverage and a 32B selector
     - Break-even-coverage analysis explains the recall gain, with ablations over list length, query expansion, retriever-chosen groups and selector size
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/siqi-du77/irr-product-id](https://github.com/siqi-du77/irr-product-id): MIT-licensed 56-file release with three Python analysis/reproduction scripts, Jupyter notebooks for all experiments and baselines, bundled data manifests/calibration for Amazon and RP2K, requirements and full result/statistical-test tables; the core VLM loop is expressed in notebooks rather than a packaged pipeline, limiting turnkey reuse.
     - **Novelty: 6/10** — training-free VLM-guided coarse-to-fine retrieval refinement is a neat inference-time idea but adjacent to prior iterative/agentic product-search work.
     - **Fairness: 0/10** — no bias, exposure or demographic fairness analysis.
     - **Robustness: 8/10** — two datasets, multiple baselines, break-even-coverage analysis and statistical tests; accuracy still depends on the CLIP retriever and VLM calibration.
     - **Impact: 5/10** — FrontierIR @ AAAI 2027 workshop; product identification is adjacent to recommendation rather than core generative rec.

---

## Papers Classic Must Read

The list's in no particular order.

1. **OneTrans: Unified Feature Interaction and Sequence Modeling with One Transformer in Industrial Recommender**
   * Affiliation: Alibaba Group (Taobao/Tmall) — (Zhaoqi Zhang, Haolei Pei, Jun Guo, Tianyu Wang, Yufei Feng, Hui Sun, Shaowei Liu, Aixin Sun — Alibaba Group)
   * Link: [arxiv.org/abs/2510.26104](https://arxiv.org/abs/2510.26104)
   * Venue: WWW 2026
   * TL;DR: Unified Transformer backbone replacing the traditional encode-then-interaction pipeline; one tokenizer converts both sequential (user behavior) and non-sequential (user/item attributes) features into a single token sequence with shared params for S-tokens and token-specific params for NS-tokens; cross-request KV caching enables efficient serving; +5.68% per-user GMV in online A/B.
   * Key techniques:
     - Unified Tokenizer: converts sequential S-tokens and non-sequential NS-tokens into a single token sequence for joint processing
     - Mixed Transformer Blocks: shared parameters across homogeneous sequential tokens + token-specific parameters for heterogeneous non-sequential tokens
     - Cross-Request KV Caching: precomputes and caches intermediate representations, reducing costs during both training and inference
     - Causal Attention + Pyramid Stacking: maintains temporal ordering with efficient autoregressive-style processing amenable to FlashAttention
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — No public code available (Alibaba internal production)
     - **Novelty: 8/10** — First to unify feature interaction and sequence modeling under a single Transformer backbone; breaks the encode-then-interaction paradigm
     - **Fairness: 3/10** — Not addressing fairness
     - **Robustness: 8/10** — WWW 2026 peer-reviewed; deployed at Alibaba scale with +5.68% per-user GMV in online A/B tests
     - **Impact: 8/10** — WWW 2026; Alibaba; foundational architecture for unified recommendation Transformers; enables scaling and unified optimization

2. **OpenOneRec Technical Report**
   * Affiliation: Kuaishou (Guorui Zhou, Honghui Bao, Jiaming Huang, et al., 47 authors total)
   * Link: [arxiv.org/abs/2512.24762](https://arxiv.org/abs/2512.24762)
   * Venue: arXiv preprint, December 2025 (v2 revised February 2026)
   * TL;DR: Open-source end-to-end generative recommendation framework with RecIF-Bench benchmark and OneRec-Foundation model family (1.7B/8B parameters)
   * Key techniques:
     - RecIF-Bench: comprehensive benchmark covering 8 tasks from basic prediction to complex reasoning
     - Large-scale open dataset: 960K interactions, 160K users
     - Full training pipeline: data processing, collaborative pre-training, post-training
     - Model scaling with catastrophic forgetting mitigation
     - OneRec-Foundation models (1.7B/8B) achieving SOTA on RecIF-Bench
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — GitHub: https://github.com/Kuaishou-OneRec/OpenOneRec; complete training pipeline with data processing, pre-training, and post-training code; well-documented; active maintenance
     - **Novelty: 8/10** — First open-source framework bridging recommendation systems and LLMs; RecIF-Bench fills evaluation gap
     - **Fairness: 5/10** — Not explicitly addressed; open data/pretrained models could help fairness research
     - **Robustness: 8/10** — Comprehensive evaluation on 8 diverse tasks; demonstrated scaling behavior
     - **Impact: 9/10** — From Kuaishou production team; 26.8% avg Recall@10 improvement on Amazon transfer learning; high open-source value for community

3. **OneMall: One Architecture, More Scenarios — End-to-End Generative Recommender Family at Kuaishou E-Commerce**
   * Affiliation: Kuaishou (Kun Zhang, Jingming Zhang, Wei Cheng, et al., 32 authors total)
   * Link: [arxiv.org/abs/2601.21770](https://arxiv.org/abs/2601.21770)
   * Venue: arXiv preprint, January 2026 (v2 revised February 2026)
   * TL;DR: End-to-end generative recommendation framework for Kuaishou e-commerce, unifying product cards, short videos, and live streaming via Transformer architecture + RL pipeline
   * Key techniques:
     - E-commerce Semantic Tokenizer: captures real-world semantics and cross-scenario business relationships
     - Transformer-based architecture: Query-Former (long-sequence compression), Cross-Attention (multi-behavior fusion), Sparse MoE (scalable autoregressive generation)
     - Reinforcement Learning Pipeline: connects retrieval and ranking models with end-to-end policy optimization
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — No public code found
     - **Novelty: 8/10** — Systematically unifies multiple e-commerce scenarios into one generative framework; novel semantic tokenizer design
     - **Fairness: 5/10** — Not explicitly addressed; unified model may propagate biases across scenarios
     - **Robustness: 8/10** — Deployed on 400M+ DAU; consistent improvements across all e-commerce scenarios (GMV +13.01%, order volume +15.32%/+2.78%)
     - **Impact: 9/10** — Deployed at Kuaishou scale; significant business metrics improvements; high industrial relevance

4. **OneRec-Think: In-Text Reasoning for Generative Recommendation**
   * Affiliation: Kuaishou (Zhanyu Liu, Shiyao Wang, Xingmei Wang, et al., 26 authors total)
   * Link: [arxiv.org/abs/2510.11639](https://arxiv.org/abs/2510.11639)
   * Venue: arXiv preprint, October 2025 (v2 revised November 2025)
   * TL;DR: Unified framework integrating conversation, reasoning, and personalized recommendation with explicit text-based reasoning capabilities for generative recommendation
   * Key techniques:
     - Item-Textual Alignment: cross-modal alignment for semantic grounding
     - Reasoning Scaffolding: mechanism to activate LLM reasoning in recommendation context
     - Recommendation-specific Reward Function: considers multi-validity nature of user preferences
     - "Think-Ahead" architecture: enables effective industrial deployment
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — GitHub: https://github.com/wangshy31/OneRec-Think; 255⭐; complete implementation (basemodel/data/train/test); Apache-2.0 license; from paper author Shiyao Wang
     - **Novelty: 9/10** — First to introduce explicit text-based reasoning into generative recommendation; "Think-Ahead" architecture is novel
     - **Fairness: 5/10** — Not explicitly addressed; reasoning may inherit LLM biases
     - **Robustness: 8/10** — Explicit reasoning improves interpretability; validated on Kuaishou with +0.159% App Stay Time
     - **Impact: 9/10** — From Kuaishou; SOTA on public benchmarks; successful industrial deployment

5. **OneRec-V2 Technical Report**
   * Affiliation: Kuaishou (Guorui Zhou, Hengrui Hu, Hongtao Cheng, et al., 75 authors total)
   * Link: [arxiv.org/abs/2508.20900](https://arxiv.org/abs/2508.20900)
   * Venue: arXiv preprint, August 2025 (v4 revised October 2025)
   * TL;DR: Lazy decoder-only architecture reducing 94% computation with real-user-interaction-based preference alignment for scalable generative recommendation
   * Key techniques:
     - Lazy Decoder-Only Architecture: eliminates encoder bottleneck, reduces 94% computation, 90% training resources
     - Duration-Aware Reward Shaping: aligns with real-world user feedback
     - Adaptive Ratio Clipping: improves RL training stability
     - Model scaling to 8B parameters
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — No public code available (Meta paper style, industry team)
     - **Novelty: 8/10** — Lazy decoder-only architecture is novel for generative recommendation; addresses key scalability challenges
     - **Fairness: 5/10** — Not discussed; real-user-interaction-based alignment may have bias concerns
     - **Robustness: 8/10** — Extensive A/B testing on Kuaishou; +0.467%/+0.741% App Stay Time
     - **Impact: 9/10** — From Kuaishou; significant engineering contribution; deployed at scale

6. **MiniOneRec: An Open-Source Framework for Scaling Generative Recommendation**
   * Affiliation: USTC (Xiaoyu Kong, Leheng Sheng, Junfei Tan, Yuxin Chen, Jiancan Wu, An Zhang, Xiang Wang, Xiangnan He)
   * Link: [arxiv.org/abs/2510.24431](https://arxiv.org/abs/2510.24431)
   * Venue: arXiv preprint, October 2025
   * TL;DR: First fully open-source generative recommendation framework with end-to-end workflow (SID construction, SFT, RL) validating scaling laws on public benchmarks
   * Key techniques:
     - Semantic ID (SID) construction via Residual Quantized VAE
     - Autoregressive Transformer for generative recommendation
     - Supervised Fine-Tuning on public datasets (Amazon Review)
     - Recommendation-oriented RL with constrained decoding and hybrid rewards
     - Full-process SID alignment
     - Scaling experiments (0.5B to 7B parameters)
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 10/10** — GitHub: https://github.com/AkaliKong/MiniOneRec; first complete open-source framework; full end-to-end workflow; well-documented; active maintenance; 1.5K+ stars
     - **Novelty: 7/10** — First fully open-source implementation; validates scaling laws for generative recommendation on public benchmarks
     - **Fairness: 5/10** — Not explicitly addressed; open framework enables fairness research
     - **Robustness: 7/10** — Validated scaling behavior; hybrid rewards improve ranking accuracy and candidate diversity
     - **Impact: 8/10** — From USTC (Xiangnan He's team); high open-source value; enables reproducible research

7. **UniGRec: Unified Generative Recommendation with Soft Identifiers for End-to-End Optimization**
   * Affiliation: USTC (Jialei Li, Yang Zhang, Yimeng Bai, Shuai Zhu, Ziqi Xue, Xiaoyan Zhao, Dingxian Wang, Frank Yang, Andrew Rabinovich, Xiangnan He)
   * Link: [arxiv.org/abs/2601.17438](https://arxiv.org/abs/2601.17438)
   * Venue: arXiv preprint, January 2026
   * TL;DR: Unifies tokenizer and recommender via differentiable soft identifiers with end-to-end joint training, addressing training-inference mismatch and codeword collapse
   * Key techniques:
     - Differentiable Soft Identifiers: enables end-to-end joint training of tokenizer and recommender
     - Annealed Inference Alignment: smoothly bridges soft training and hard inference
     - Codeword Uniformity Regularization: prevents identifier collapse and encourages codebook diversity
     - Dual Collaborative Distillation: distills collaborative priors from lightweight teacher model
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — GitHub: https://github.com/Jialei-03/UniGRec; code matches paper; good documentation; complete implementation
     - **Novelty: 8/10** — Soft identifiers for end-to-end unification is novel; effectively addresses training-inference mismatch
     - **Fairness: 5/10** — Not explicitly addressed
     - **Robustness: 7/10** — Codeword uniformity regularization prevents collapse; dual distillation improves stability
     - **Impact: 7/10** — From USTC (Xiangnan He's team); novel technical approach; strong empirical results

8. **Rec-R1: Bridging Generative Large Language Models and User-Centric Recommendation Systems via Reinforcement Learning**
   * Affiliation: UIUC Illinois (Jiacheng Lin, Tian Wang, Kun Qian)
   * Link: [arxiv.org/abs/2503.24289](https://arxiv.org/abs/2503.24289)
   * Venue: arXiv preprint, March 2025 (v4 revised January 2026)
   * TL;DR: General RL framework bridging LLMs and recommendation systems via closed-loop optimization using feedback from fixed black-box recommendation models
   * Key techniques:
     - Reinforcement Learning framework with closed-loop optimization
     - Black-box recommendation model feedback (no synthetic data needed)
     - Task-agnostic framework supporting different recommendation tasks
     - Preserves LLM general capabilities (avoids catastrophic forgetting)
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — GitHub: https://github.com/linjc16/Rec-R1; code available but may need updates for latest paper version
     - **Novelty: 8/10** — Novel approach using black-box rec model feedback for RL; avoids expensive data distillation
     - **Fairness: 5/10** — Not explicitly addressed
     - **Robustness: 8/10** — Preserves LLM general capabilities; outperforms prompting and SFT baselines
     - **Impact: 8/10** — From UIUC; novel RL framework for LLM-recsys bridging; strong empirical results

9. **RelayGR: Scaling Long-Sequence Generative Recommendation via Cross-Stage Relay-Race Inference**
   * Affiliation: Huawei Cloud (Jiarui Wang, Huichao Chai, Yuanhang Zhang, et al., 41 authors total)
   * Link: [arxiv.org/abs/2601.01712](https://arxiv.org/abs/2601.01712)
   * Venue: arXiv preprint, January 2026
   * TL;DR: Production system for GR with HBM-based relay-race inference, enabling longer sequences within strict latency SLO via prefix KV cache reuse
   * Key techniques:
     - Sequence-aware trigger: selective prefix caching based on risk assessment
     - Affinity-aware router: co-locates pre-inference and ranking on same instance
     - Memory-aware expander: uses server local DRAM for cross-request reuse
     - HBM-based relay-race inference with prefix KV cache reuse
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — No public code found (Huawei Cloud production system)
     - **Novelty: 8/10** — Creative system design for long-sequence GR in production; relay-race inference is novel
     - **Fairness: 4/10** — Not relevant to fairness; pure systems optimization
     - **Robustness: 9/10** — Deployed on Huawei Ascend NPUs; 1.5x sequence length increase, 3.6x SLO-compliant throughput improvement
     - **Impact: 8/10** — Huawei Cloud production system; significant engineering contribution for industrial GR deployment

10. **Reasoning over Semantic IDs Enhances Generative Recommendation (SIDReasoner)**
   * Affiliation: NUS (Yingzhi He, Yan Sun, Junfei Tan, Yuxin Chen, Xiaoyu Kong, Chunxu Shen, Xiang Wang, An Zhang, Tat-Seng Chua)
   * Link: [arxiv.org/abs/2603.23183](https://arxiv.org/abs/2603.23183)
   * Venue: arXiv preprint, March 2026
   * TL;DR: Two-stage framework (SIDReasoner) that elicits reasoning over SIDs by strengthening SID-language alignment and outcome-driven RL optimization
   * Key techniques:
     - Stage 1: Multi-task training with teacher-model-synthesized SID-centric corpus for SID-language alignment
     - Stage 2: Outcome-driven RL optimization for effective reasoning without explicit reasoning annotations
     - Transferable LLM reasoning capabilities for SID-based recommendation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — No public code found
     - **Novelty: 9/10** — First to address reasoning over SIDs; two-stage framework is novel and well-designed
     - **Fairness: 5/10** — Not explicitly addressed; SID-language alignment may have bias concerns
     - **Robustness: 8/10** — Outcome-driven RL avoids reliance on reasoning annotations; strong empirical results on 3 datasets
     - **Impact: 8/10** — From NUS (Tat-Seng Chua's team); addresses key challenge in SID-based generative recommendation

11. **MuonRec: Shifting the Optimizer Paradigm Beyond Adam in Scalable Generative Recommendation**
   * Affiliation: Shanghai JTU / Kuaishou (Rong Shan, Aofan Yu, Bo Chen, Kuo Cai, Qiang Luo, Ruiming Tang, Han Li, Weiwen Liu, Weinan Zhang, Jianghao Lin)
   * Link: [arxiv.org/abs/2603.00416](https://arxiv.org/abs/2603.00416)
   * Venue: arXiv preprint, February 2026
   * TL;DR: First framework bringing Muon optimizer to RecSys training, reducing 32.4% training steps while improving NDCG@10 by 12.6% on average
   * Key techniques:
     - Muon optimizer: orthogonal momentum updates via Newton-Schulz iteration
     - Open-source training solution for recommendation models
     - Evaluation on both traditional sequential recommenders and modern generative recommenders
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — Code available (link in paper); matches paper description; good reproducibility
     - **Novelty: 8/10** — First to apply Muon optimizer to recommendation systems; significant training efficiency improvement
     - **Fairness: 4/10** — Not relevant to fairness; optimizer design
     - **Robustness: 8/10** — Consistent improvement over Adam/AdamW baselines; 32.4% training step reduction
     - **Impact: 8/10** — From Shanghai JTU/Kuaishou; practical optimization contribution with significant efficiency gains

12. **[STATIC] Vectorizing the Trie: Efficient Constrained Decoding for LLM-based Generative Retrieval on Accelerators**
   * Affiliation: Youtube / Google Research (Zhengyang Su, Isay Katsman, Yueqi Wang, Ruining He, et al., 13 authors total)
   * Link: [arxiv.org/abs/2602.22647](https://arxiv.org/abs/2602.22647)
   * Venue: arXiv preprint, February 2026
   * TL;DR: STATIC converts irregular Trie traversal to fully vectorized sparse matrix operations via CSR matrix representation, achieving 948x speedup over CPU Trie
   * Key techniques:
     - STATIC (Sparse Transition Matrix-Accelerated Trie Index for Constrained Decoding)
     - Flattens prefix tree (Trie) into static Compressed Sparse Row (CSR) matrix
     - Fully vectorized sparse matrix operations native to TPUs/GPUs
     - Branch-free decoding on hardware accelerators
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — GitHub: https://github.com/youtube/static-constraint-decoding; 212⭐; complete implementation (JAX + PyTorch); well-documented; from Youtube/Google Research
     - **Novelty: 9/10** — Highly novel approach to constrained decoding; vectorization of Trie is clever and effective
     - **Fairness: 4/10** — Not relevant to fairness; systems optimization
     - **Robustness: 9/10** — Deployed on large-scale industrial video recommendation platform; 948x speedup over CPU Trie; 0.25% inference time overhead
     - **Impact: 9/10** — From Youtube/Google Research; first production-scale constrained generative retrieval deployment; significant engineering contribution

13. **Generative Large-Scale Pre-trained Models for Automated Ad Bidding Optimization (GRAD)**
   * Affiliation: Meituan (Yu Lei, Jiayang Zhao, Yilei Zhao, Zhaoqi Zhang, Linyou Cai, Qianlong Xie, Xingxing Wang)
   * Link: [arxiv.org/abs/2508.02002](https://arxiv.org/abs/2508.02002)
   * Venue: KDD 2026
   * TL;DR: GRAD is a scalable foundation model for automated bidding with Action-MoE and causal Transformer value estimator, deployed at Meituan with GMV +2.18% and ROI +10.68%
   * Key techniques:
     - GRAD (Generative Reward-driven Ad-bidding with Mixture-of-Experts)
     - Action-Mixture-of-Experts module for diverse bidding action exploration
     - Causal Transformer-based value estimator for constraint-aware optimization
     - Conditional generative model for bidding trajectory generation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — No public code found
     - **Novelty: 8/10** — Novel application of generative models to ad bidding; Action-MoE is creative design
     - **Fairness: 5/10** — Not explicitly addressed; ad bidding optimization may have fairness implications
     - **Robustness: 8/10** — Deployed at Meituan; GMV +2.18%, ROI +10.68%; handles CPM and ROI constraints
     - **Impact: 8/10** — KDD 2026; from Meituan; significant business impact; novel approach to ad bidding

14. **Rank-GRPO: Training LLM-based Conversational Recommender Systems with Reinforcement Learning (ConvRec-R1)**
   * Affiliation: Netflix (Yaochen Zhu, Harald Steck, Dawen Liang, et al.)
   * Link: [arxiv.org/abs/2510.20150](https://arxiv.org/abs/2510.20150)
   * Venue: ICLR 2026
   * TL;DR: ConvRec-R1 is a two-stage framework with Rank-GRPO, a principled extension of GRPO for rank-style outputs, achieving faster convergence and higher Recall/NDCG
   * Key techniques:
     - ConvRec-R1: two-stage end-to-end training framework
     - Remap-Reflect-Adjust pipeline for high-quality behavior cloning dataset construction
     - Rank-GRPO: treats each ranking as a unit, redefines rewards, introduces rank-level importance ratios
     - Two-stage training: behavior cloning warm-up + Rank-GRPO fine-tuning
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — GitHub: https://github.com/yaochenzhu/Rank-GRPO; complete training/alignment/evaluation pipeline; well-documented; from Netflix
     - **Novelty: 9/10** — Rank-GRPO is a principled and novel extension of GRPO for ranking tasks; clever design
     - **Fairness: 5/10** — Not explicitly addressed
     - **Robustness: 8/10** — Faster convergence than GRPO baselines; rank-level importance ratios stabilize policy updates
     - **Impact: 9/10** — ICLR 2026; from Netflix; novel RL algorithm for conversational recommendation

## By Opensource

Papers whose daily entry lists **Opensource?** strictly above **0/10**. Sorted by score (highest first), then by title.

| Score | Paper |
| --- | --- |
| 10/10 | Expressiveness Limits of Autoregressive Semantic ID Generation in Generative Recommendation (Latte) |
| 10/10 | MiniOneRec: An Open-Source Framework for Scaling Generative Recommendation |
| 10/10 | RecRM-Bench: Benchmarking Multidimensional Reward Modeling for Agentic Recommender Systems |
| 9/10 | DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs, and Serving Physics in Generative Recommendation (DriftSID-Bench) — Atlassian / Afterdays, arXiv 2612.42339 — [github.com/rishabhmisra/DriftSID-Bench](https://github.com/rishabhmisra/DriftSID-Bench) |
| 9/10 | MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters (MAG) — DeepLethe / HKUST-GZ / SJTU / Tsinghua University / Beihang University, arXiv 2612.37124 — [github.com/deeplethe/mag](https://github.com/deeplethe/mag) |
| 9/10 | B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation Problems (B2B-Parts-Rec) — University of Parma / University of Klagenfurt, KDD 2027, arXiv 2612.36801 — [github.com/Infraste03/B2B-Parts-Rec](https://github.com/Infraste03/B2B-Parts-Rec) |
| 9/10 | FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language User Profiles for Recommendation (FaithProfile-Bench) — Hong Kong Polytechnic University / LightSpeed / CUHK-Shenzhen / The University of Queensland, KDD 2027, arXiv 2612.28814 — [github.com/ShawnChenn/FaithProfileBench](https://github.com/ShawnChenn/FaithProfileBench) |
| 9/10 | Latent Readouts for LLM-Based Recommendation (ReadRec) — University of Chinese Academy of Sciences, arXiv 2612.21451 — [github.com/LIZESHENG13/ReadRec](https://github.com/LIZESHENG13/ReadRec) |
| 9/10 | Familiarity-Aware Score Adjustment for Recommendation: An Empirical Study Across Five Tasks (Familiarity-Aware) — Tsinghua University, arXiv 2612.07549 — [github.com/LiangChen-SJTU/familiarity-aware-recommendation](https://github.com/LiangChen-SJTU/familiarity-aware-recommendation) |
| 9/10 | Lost in the Expansion: Anchor-Guided Tuning for Expansion-Robust LLM Reranking (AGLET) — UESTC / EdUHK / Western Sydney University / A*STAR, AAAI 2027, arXiv 2612.18476 — [github.com/BdLI-group/AGLET](https://github.com/BdLI-group/AGLET) |
| 9/10 | Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach (SIRIUS) — University of Science and Technology of China, ICML 2026, arXiv 2612.43339 — [github.com/heyucchen/sirius](https://github.com/heyucchen/sirius) |
| 9/10 | SimTrace: Semantically Faithful Multimodal Clickstream Generation from Real User Trajectories (SimTrace) — Shopify / Columbia University, arXiv 2609.38397 — [github.com/agentic-foundation-modeling-research/SimTrace](https://github.com/agentic-foundation-modeling-research/SimTrace)
| 9/10 | Beyond Post-hoc Rationales: Improving Reasoning SFT for LLM-based Recommendation (R2-SFT) — University of Science and Technology of China / Kuaishou Technology, WSDM 2027, arXiv 2611.36031 — [github.com/aboluo2003/R-2-SFT](https://github.com/aboluo2003/R-2-SFT)
| 9/10 | Finding the Right Balance: Relevance and Diversity in LLM Retrieval — Université du Québec à Trois-Rivières, arXiv 2610.09412 — [github.com/GuillaumeBrouillette/finding-the-right-balance](https://github.com/GuillaumeBrouillette/finding-the-right-balance)
| 9/10 | Which Model for Which Role? Cost-Efficient Pareto Recommendation for LLM Agentic Workflows (CC-Gittins) — Columbia University / Cornell University / Microsoft / NYU / SUFE, NeurIPS 2026 RAAAI, arXiv 2610.26676 — [github.com/AgentOptimizer/agentopt-research](https://github.com/AgentOptimizer/agentopt-research)
| 9/10 | Agentic Waterfall: An Intent-Driven Information Discovery Framework for Reclaiming User Control in the Attention Economy — 2012 Laboratories, Huawei, arXiv 2611.34407 — [github.com/XiaoLuoLYG/Agentic-Waterfall](https://github.com/XiaoLuoLYG/Agentic-Waterfall)
| 9/10 | Towards Realistic Evaluation of Uncertainty Quantification for LLM-Based Recommender Systems (RecUQ) — University of Wisconsin-Madison / UCLA / Northwestern University, TMLR 2026, arXiv 2611.33036 — [github.com/haowu0916edisonwu/recuq-benchmark](https://github.com/haowu0916edisonwu/recuq-benchmark)
| 9/10 | Beyond Knowledge Transfer: How User Overlap Shapes Diversity in Cross-Domain Recommendation (DivCDR) — Hong Kong Baptist University / Shenzhen University, WSDM 2027, arXiv 2611.30156 — [github.com/WeixinChen98/DivCDR](https://github.com/WeixinChen98/DivCDR) |
| 9/10 | [STATIC] Vectorizing the Trie: Efficient Constrained Decoding for LLM-based Generative Retrieval on Accelerators |
| 9/10 | Beyond Static Best-of-N: Bayesian List-wise Alignment for LLM-based Recommendation (BLADE) |
| 9/10 | Bringing Reasoning to Generative Recommendation Through the Lens of Cascaded Ranking (CARE) |
| 9/10 | DynamicPO: Dynamic Preference Optimization for Recommendation (DASFAA 2026) |
| 9/10 | FORGE: Forming Semantic Identifiers for Generative Retrieval in Industrial Datasets |
| 9/10 | LLM-as-a-Judge for Reliable and Explainable Offline Evaluation in Top-K Recommendation (LLM Judge) |
| 9/10 | One Pass, Any Order: Position-Invariant Listwise Reranking for LLM-Based Recommendation (InvariRank) |
| 9/10 | OpenOneRec Technical Report |
| 9/10 | Rank-GRPO: Training LLM-based Conversational Recommender Systems with Reinforcement Learning (ConvRec-R1) |
| 9/10 | RecScale: Stack Less, Loop More for Parameter-Efficient Scaling in Sequential Recommendation (RecScale) — University of Illinois Chicago / Amazon / Stanford University, arXiv 2612.12107 — [github.com/KevinC2015/RecScale](https://github.com/KevinC2015/RecScale) |
| 9/10 | RPCBench: A Benchmark for Proactive Premise Critique in LLM-based Recommendation (RPCBench) |
| 9/10 | Tencent Advertising Algorithm Challenge 2025: All-Modality Generative Recommendation |
| 9/10 | The Pitfall of Scaling Up: Uncovering and Mitigating Popularity Bias Amplification in Scaling Transformer-based Recommenders (SPRINT) |
| 9/10 | ReSID: Rethinking Long-Tail Retrieval in Generative Recommendation through Item Reachability (ReSID) — Alibaba International Digital Commerce Group / Nankai University, arXiv 2611.16404 — [github.com/Gabriel-reina/ReSID](https://github.com/Gabriel-reina/ReSID) |
| 9/10 | Deal With It: On Better Schedules for Listwise Reranking (DealRank) — Mixedbread / National Institute of Informatics, arXiv 2611.22392 — [github.com/mixedbread-ai/dealrank](https://github.com/mixedbread-ai/dealrank) |
| 9/10 | From Category to Venue: Progressive Category-Collaborative Semantics Aligned Generative POI Recommendation (AlignGPR) — University of Electronic Science and Technology of China, KDD 2027, arXiv 2611.41578 — [github.com/yxhuang-Jade/AlignGPR](https://github.com/yxhuang-Jade/AlignGPR)
| 9/10 | Yuanbao-Reranker v1.5: Joint Pruning of FFN Width, Attention Heads, and Layer (Yuanbao-Reranker v1.5) — Yuanbao Search / Tencent, arXiv 2612.01429 — [github.com/Tencent/Tencent-Yuanbao-Reranker-v1.5](https://github.com/Tencent/Tencent-Yuanbao-Reranker-v1.5) |
| 9/10 | DualSpec: Joint Spectral Inversion and Distillation for LLM-enhanced Sequential Recommendation (DualSpec) — University of Chinese Academy of Sciences, arXiv 2612.34193 — [github.com/LIZESHENG13/DualSpec](https://github.com/LIZESHENG13/DualSpec) |
| 8.5/10 | Factorized Latent Reasoning for LLM-based Recommendation (FLR) |
| 8/10 | Beyond Two-Tower, Back to Local: Reproducing and Benchmarking ContextGNN for Top-K Recommendation (ContextGNN-TopK-Reproducibility) — Politecnico di Bari / LUISS Guido Carli University / University of Barcelona, ECIR 2027, arXiv 2612.43341 — [github.com/sisinflab/ContextGNN-TopK-Reproducibility](https://github.com/sisinflab/ContextGNN-TopK-Reproducibility) |
| 8/10 | Noise-tolerant Interest-Chain Distillation from Heterogeneous Evidence for LLM-based Recommendation Systems (NICD) — Beijing University of Technology, arXiv 2612.42006 — [github.com/J-Gao-22/NICD](https://github.com/J-Gao-22/NICD) |
| 8/10 | Quantize, Repair, Check: How Far LLM Embedders and Rerankers Can Go Below 16 Bits (Quantize, Repair, Check) — TH Deggendorf / Universität Passau, WSDM 2027, arXiv 2612.39298 — [github.com/wendli01/p2026-retrieval-quant](https://github.com/wendli01/p2026-retrieval-quant) |
| 8/10 | BandRank: Interval-Anchored ListMLE for Threshold-Transferable Pointwise Reranking (BandRank) — Tencent PCG / The University of Hong Kong / Tencent CSIG, ICLR 2027, arXiv 2612.36574 — [github.com/qyx1121/BandRank](https://github.com/qyx1121/BandRank) |
| 8/10 | Fusion and Alignment Enhancement with Large Language Models for Tail-item Sequential Recommendation (FAERec) — Northeastern University, China / The Hong Kong University of Science and Technology / Singapore University of Technology and Design, SIGIR 2026, arXiv 2604.03688 — [github.com/ZhifuWei/FAERec](https://github.com/ZhifuWei/FAERec) |
| 8/10 | Automated Knowledge Graph Construction for Job Recommendation (AKGC) — Maastricht University / IT University of Copenhagen, arXiv 2612.22270 — [github.com/Roan-Schellingerhout/AKGC_WSDM](https://github.com/Roan-Schellingerhout/AKGC_WSDM) |
| 8/10 | Beyond the Top-K: Iterative Retrieval Refinement Lets a Weak Retriever Identify Products (IRR) — Harvard University / Santa Clara University / Stanford University / Harvard Medical School / UCLA / Washington University in St. Louis, FrontierIR @ AAAI 2027, arXiv 2612.26040 — [github.com/siqi-du77/irr-product-id](https://github.com/siqi-du77/irr-product-id) |
| 8/10 | Consensus-Anchored Expansion for Noise-Resilient Re-ranking (AgreRank) — University of Delaware / Microsoft, SIGIR 2026, arXiv 2612.27849 — [github.com/Nischal1011/agrerank-retrieval](https://github.com/Nischal1011/agrerank-retrieval) |
| 8/10 | Generalize or Remember? Rethinking Generative Recommendation from a Data-Centric Perspective (MemOPSD) — Hefei University of Technology / NUS / SMU, arXiv 2612.28748 — [github.com/wangyu0627/MemOPSD](https://github.com/wangyu0627/MemOPSD) |
| 8/10 | GReCF: Generative Recommendation via Continuous-Space Collaborative Filtering — HIT / Tianjin University / Beijing Zhongguancun Academy / ZGC Institute of AI / Tsinghua University, arXiv 2612.30575 — [github.com/ConstMatador/GReCF](https://github.com/ConstMatador/GReCF) |
| 8/10 | MosaicRec: Diagnosing Specification Grounding and Set Construction in Recommendation Agents — Harvard University / UIUC / Rutgers University / TikTok Inc., ICLR 2027, arXiv 2612.31020 — [github.com/zhiyiscs/MosaicRec](https://github.com/zhiyiscs/MosaicRec) |
| 8/10 | Narratives as Guidance Paths: Interest Elicitation for Proactive Recommendation (NGIE) — Fudan University, arXiv 2612.19667 — [anonymous.4open.science/r/NGIE-DB5B](https://anonymous.4open.science/r/NGIE-DB5B) |
| 8/10 | W3alpha: A News-to-Alpha Benchmark for Utility-Driven Web3 Recommendation and Trading Backtesting (W3alpha) — CoinMeta / UCAS / CityU HK / UQ / OSU / NUS, arXiv 2612.23017 — [github.com/Decilix-Intelligence/web3-alpha](https://github.com/Decilix-Intelligence/web3-alpha) |
| 8/10 | CRAFT: Correcting Credit Misattribution through Structure-Guided Reallocation for Feature Selection in Recommender Systems (CRAFT) — Beihang University, AAAI 2027, arXiv 2612.20940 — [github.com/Chrissie-Law/CRAFT-Feature-Selection](https://github.com/Chrissie-Law/CRAFT-Feature-Selection) |
| 8/10 | A Benchmark Suite for Online Learning of Non-Stationary User Preferences in Recommender Systems (NSPB Benchmark) — University of North Carolina at Charlotte, OARS @ RecSys 2026, arXiv 2612.10421 — [github.com/Ton-moy/nonstationary-user-preferences](https://github.com/Ton-moy/nonstationary-user-preferences) |
| 8/10 | ADEPT: Adaptive Dual-Path Evolution with Per-User Tuning for Graph-Based Recommendation (ADEPT) — City University of Hong Kong / Jilin University / Southwest University / Sichuan University / USTC / CUHK-Shenzhen, AAAI 2027, arXiv 2612.09496 — [github.com/frank66884/ADEPT](https://github.com/frank66884/ADEPT)
| 8/10 | AgentCR: Self-Improving Agentic Recommendation by Evolving Decision Competence (AgentCR) — Xiaohongshu Inc. / Renmin University of China, arXiv 2612.11277 — [github.com/llm-ml/AgentCR](https://github.com/llm-ml/AgentCR)
| 8/10 | An Empirical Study of Intersectional Fairness and Bias Mitigation in Job Recommendation Systems — University of Koblenz, BIAS@ECML PKDD 2026, arXiv 2612.17352 — [github.com/tailequy/intersectional-fairness](https://github.com/tailequy/intersectional-fairness) |
| 8/10 | Trie-Aware Transformers for Generative Recommendation (TrieRec) — Zhejiang University / Ant Group, arXiv 2602.21677 — [github.com/cynthia-shengjia/Generative-Recommendation-Benchmark](https://github.com/cynthia-shengjia/Generative-Recommendation-Benchmark) |
| 8/10 | LLM-Enhanced Multi-Hypergraph Diffusion Network for API Recommendation (LeadRec) — Ocean University of China / Shanghai Jiao Tong University, arXiv 2612.07840 — [github.com/HaobingLiu/LeadRec](https://github.com/HaobingLiu/LeadRec) |
| 8/10 | CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users (CURE) — SK Telecom / KAIST, NeurIPS 2026, arXiv 2612.04785 — [github.com/cpark88/CURE](https://github.com/cpark88/CURE)
| 8/10 | Unpacking Provider Exposure Unfairness: A Diagnostic Framework Based on the Generalized Entropy Index (GEI-Based) — Hefei University of Technology, arXiv 2611.36599 — [github.com/Tam-JQK/GEI-Based](https://github.com/Tam-JQK/GEI-Based)
| 8/10 | Enriching Sequential Recommendation with Graph Laplacian Positional Embeddings (LapPE) — HSE University, CIKM 2026, arXiv 2609.31253 — [github.com/trsh2310/lap_pe](https://github.com/trsh2310/lap_pe) |
| 8/10 | Learning the Platform, Not the Learner: Sequencing Shortcuts in the Offline Evaluation of Educational Recommender Systems and LLM Rankers — ENSAD / Hassan II University of Casablanca, arXiv 2611.33240 — [github.com/jdidou/beat-the-syllabus](https://github.com/jdidou/beat-the-syllabus)
| 8/10 | MKGE: Grounding User Preferences in Shared Multimodal Concepts for Recommendation — Fudan University, WSDM 2027, arXiv 2611.34436 — [github.com/Garden1a-X/MKGE](https://github.com/Garden1a-X/MKGE)
| 8/10 | RecipeADQA: A User-aware Question-Answering Dataset for Multi-Constraint Recipe Recommendation (RecipeADQA) — Hiroshima University, ADMA 2026, arXiv 2611.31259 — [github.com/MorimoLab/RecipeADQA](https://github.com/MorimoLab/RecipeADQA)
| 8/10 | PGPO: Prototype-Guided Progressive Obfuscation for Privacy-Preserving LLM-Enhanced Recommendation (PGPO) — Zhejiang University / Xi'an Jiaotong University, EMNLP 2026, arXiv 2611.23236 — [github.com/Shengxiang-Lin/PGPO](https://github.com/Shengxiang-Lin/PGPO) |
| 8/10 | INTENT: Out-of-Sample, Out-of-Time, and Cold-Start Evaluation on User Event Sequences (INTENT) — KTH AI Society, arXiv 2611.13069 — [github.com/kthaisociety/intent](https://github.com/kthaisociety/intent) |
| 8/10 | A Standardized Re-evaluation of Conversational Recommender Systems on the ReDial Dataset (APG4RecSim) |
| 8/10 | ACE: Anisotropy-Controllable Embedding for LLM-enhanced Sequential Recommendation |
| 8/10 | Adaptive Autoguidance for Item-Side Fairness in Diffusion Recommender Systems (A2G-DiffRec) |
| 8/10 | APAO: Bridging the Training-Inference Gap in Generative Recommendation via Adaptive Prefix-Aware Optimization (APAO) |
| 8/10 | Attention Calibration for Position-Fair Dense Information Retrieval |
| 8/10 | BRIDGE: Behavior-Guided Candidate Calibration for Multimodal Recommendation |
| 8/10 | Closing the Indexing-Decoding Gap in Multimodal Generative Retrieval via Prefix Retention Optimization (PRO) |
| 8/10 | Cold-Starts in Generative Recommendation: A Reproducibility Study (ColdGenRec) |
| 8/10 | COPF: An Online Framework for Deployment-Stable Counterfactual Fairness in Evolving Graphs |
| 8/10 | Credit-assigned Policy Gradient for Early Stage Retrieval in Two-stage Ranking (CA-PG) |
| 8/10 | Differentiable Semantic ID for Generative Recommendation (DIGER) |
| 8/10 | Do Generative Recommenders Deepen the Information Cocoon? A Closed-Loop Simulation with LLM-powered User Simulators (RecLoop) |
| 8/10 | Do Search-Augmented Recommenders Use the Latest Search Episode? (FocalSwap) — Huawei Technologies Co., Ltd., arXiv 2611.06044 — [github.com/jdding/focalswap](https://github.com/jdding/focalswap) |
| 8/10 | Drift-Aware Continual Tokenization for Generative Recommendation (DACT) |
| 8/10 | Dynamic Spectral Denoising with Global-Context Attention for Multi-Behavior Recommendation (SpectraMB) |
| 8/10 | EvoUSR: Self-Evolving Expert Teachers for Low-Resource User Simulation in Recommender Systems (EvoUSR) — HiThink Research / Beijing Jiaotong University, arXiv 2612.13269 — [github.com/chenghaoYang/evousr](https://github.com/chenghaoYang/evousr) |
| 8/10 | Expand More, Shrink Less: Shaping Effective-Rank Dynamics for Dense Scaling in Recommendation (RankElastor) |
| 8/10 | From Noise to Order: Learning to Rank via Denoising Diffusion (DiffusionRank) |
| 8/10 | GCIB: Graph Contrastive Information Bottleneck for Multi-Behavior Recommendation |
| 8/10 | Generative Late-Interaction Embeddings For Visual Document Retrieval (GLIE) |
| 8/10 | GPlan: Generative Spatiotemporal Intent Sequence Recommendation via Implicit Reasoning in Amap |
| 8/10 | Hierarchical Exponential-Gaussian Mixtures for Watch-Time Distribution Prediction (HEGM) |
| 8/10 | How Reliable Are Semantic-ID Tokenizer Comparisons in Generative Recommendation? |
| 8/10 | HRPO: Hierarchical Residual Policy Optimization for Generative Recommendations |
| 8/10 | Intuition-Guided Latent Reasoning for LLM-Based Recommendation (IntuRec) |
| 8/10 | LSREP: A Longitudinal State-Replay Protocol for Evaluating Conversational Memory, with ICE v2 as an Audited Local-First Architecture (LSREP) |
| 8/10 | ManCAR: Manifold-Constrained Latent Reasoning with Adaptive Test-Time Computation for Sequential Recommendation |
| 8/10 | Masked Diffusion for Generative Recommendation (MaskGR) |
| 8/10 | Mult-DPO: Multinomial Direct Preference Optimization for Recommender Systems |
| 8/10 | MuonRec: Shifting the Optimizer Paradigm Beyond Adam in Scalable Generative Recommendation |
| 8/10 | On the Memorization and Generalization of Generative Recommendation (MemGen-GR) |
| 8/10 | On the Memorization Behavior of LLMs in Generative Recommendation: Observations, Implications, and Training Strategies (IIRG) |
| 8/10 | One Polluted Page Is Enough: Evaluating Web Content Pollution in Generative Recommenders (FORGE) |
| 8/10 | OneRec-Think: In-Text Reasoning for Generative Recommendation |
| 8/10 | Preference Shapes Relevance: Cross-component Hierarchical Semantic Alignment for Personalized Generative Retrieval (CHAP) |
| 8/10 | ProRL: Effective Reinforcement Learning for Proactive Recommendation via Rectified Policy Gradient Estimation (ProRL) |
| 8/10 | RAGEAR: Retrieval-Augmented Graph-Enhanced Academic Recommender |
| 8/10 | Rethinking Convolutional Networks for Attribute-Aware Sequential Recommendation (ConvRec) |
| 8/10 | Retrieval, Scoring, and Decoding Shape Performance and Stability in LLM-based Conversational Recommendation (CRS-Performance) |
| 8/10 | SafeGEO: Understanding Generative Engine Optimization Risks in Recommendation Agents |
| 8/10 | Self-Evolving Memory for Generative Recommendation |
| 8/10 | SIDScope: A Diagnostic Resource for Semantic-ID Interfaces in Generative Recommendation |
| 8/10 | TCA4Rec: Token-level Collaborative Alignment for LLM-based Generative Recommendation |
| 8/10 | Time-Aware Diffusion based on Preference Disentanglement for Generative Recommendation (TDPM) |
| 8/10 | TRACE: A Conversational Framework for Sustainable Tourism Recommendation with Agentic Counterfactual Explanations |
| 8/10 | UniGRec: Unified Generative Recommendation with Soft Identifiers for End-to-End Optimization |
| 8/10 | UniRank: Benchmarking Ranking Models for Unified Sequential Modeling and Feature Interaction |
| 8/10 | Unleashing the Native Recommendation Potential: LLM-Based Generative Recommendation via Structured Term Identifiers (GRLM) |
| 8/10 | What Makes a Good Semantic ID for Generative Recommendation? A Reproducibility Study (SID-Repro) |
| 8/10 | From Counterfactual Edits to Human Narratives: LLM-Driven Interpretations for Recommender System Explanations (CFX-Narratives) — Czech Technical University in Prague / University of Innsbruck, CIKM 2026, arXiv 2611.13914 — [github.com/vcahlik/from-counterfactual-edits-to-human-narratives](https://github.com/vcahlik/from-counterfactual-edits-to-human-narratives) |
| 8/10 | SimRec: Learning to Search, Ask, and Recommend from Simulated Interaction (SimRec) — Zhejiang University / Tsinghua University / Hikvision Research Institute, arXiv 2611.15426 — [github.com/ZJU-REAL/SimRec](https://github.com/ZJU-REAL/SimRec) |
| 8/10 | Codebook-Based Semantic IDs in Generative Recommendation: Enabling Interface, Emerging Bottleneck (Codebook-SID Survey) — AI Center / HSE University, RecSys 2026 PPF Track, arXiv 2611.40864 — [github.com/dalibra/sid-generative-recsys](https://github.com/dalibra/sid-generative-recsys)
| 8/10 | Agent-R: Making More Evidence Matter in Agentic Multi-Path Recommendation (Agent-R) — Xiaohongshu / Renmin University of China, arXiv 2612.01134 — [github.com/llm-ml/Agent-R](https://github.com/llm-ml/Agent-R) |
| 8/10 | Structure Diffusion Quantization: Learning Stable Coarse-to-Fine Semantic IDs for Generative Recommendation (SDQ) — East China Normal University / Ant Group, KDD 2027, arXiv 2612.01219 — [github.com/MTandHJ/SDQ](https://github.com/MTandHJ/SDQ) |
| 8/10 | From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation (S2T-PO) — City University of Hong Kong / Kuaishou Technology, KDD 2027, arXiv 2612.35210 — [github.com/Applied-Machine-Learning-Lab/KDD2027-S2TPO](https://github.com/Applied-Machine-Learning-Lab/KDD2027-S2TPO) |
| 8/10 | Exploiting Complementary Item Information for Generative Recommendation (CVGR²) — Central South University / Independent Researcher, arXiv 2612.35385 — [github.com/FuCongResearchSquad/CVGR2](https://github.com/FuCongResearchSquad/CVGR2) |
| 8/10 | Old Histories, New Catalogs: Diagnosing Target Reachability in Dormant Recommendation — Fudan University, WSDM 2027 Short Paper, arXiv 2612.34130 — [github.com/jdding/old-histories-new-catalogs](https://github.com/jdding/old-histories-new-catalogs) |
| 8/10 | When Historical Labels Are Still Pending: Auditing Search-Onset Prediction at Feed Impressions — Fudan University, WSDM 2027 Short Paper, arXiv 2612.33828 — [github.com/jdding/onsetprediction](https://github.com/jdding/onsetprediction) |
| 8/10 | Real-Time Adaptive Tour Recommendation with Agentic AI (AdaptTour) — Singapore University of Social Sciences / Singapore Management University, CIKM 2026 Demonstration Track, arXiv 2612.34647 — [github.com/kwanhui/public-adaptiveTourAgent-CIKM2026](https://github.com/kwanhui/public-adaptiveTourAgent-CIKM2026) |
| 8/10 | Does a Class Weight Pay? A Matched-Twin Audit of Weighted Configurations in Boosted One-vs-Rest Top-$K$ Ranking (Does a Class Weight Pay?) — Shiga University, arXiv 2612.20772 — [github.com/souldrive7/odds-shift-slippage](https://github.com/souldrive7/odds-shift-slippage) |
| 7/10 | Do Recommender Systems Serve Users with Accessibility Needs? Introducing the AccessRec Benchmark (AccessRec) — The University of Queensland, arXiv 2612.38365 — [anonymous.4open.science/r/AccessRec](https://anonymous.4open.science/r/AccessRec/) |
| 7/10 | Addressing Missing Data Issue for Diffusion-based Recommendation (TDM) — University of Science and Technology of China / The Hong Kong Polytechnic University, SIGIR 2025, arXiv 2505.12283 — [github.com/maowenyu-11/TDM](https://github.com/maowenyu-11/TDM) |
| 7/10 | DEGET: Internalizing Dense Recommendation Knowledge for Generative Recommendation via Progressive Transfer — UESTC, arXiv 2612.29601 — [github.com/yxhuang-Jade/DEGET](https://github.com/yxhuang-Jade/DEGET) |
| 7/10 | Exposure-Aware Generative Creator Ranking (REDS) — Toronto Metropolitan University, arXiv 2612.42165 — [github.com/HCMI-Lab/exposure-aware-generative-creator-ranking](https://github.com/HCMI-Lab/exposure-aware-generative-creator-ranking) |
| 7/10 | Understanding Distribution Structure on Calibrated Recommendation Systems: A Study on Genre-Based Movie Recommendation (Calibrated Distribution) — University of Klagenfurt / Federal University of Bahia, arXiv 2612.27576 — [github.com/DiegoCorrea/Clustering_Calibration](https://github.com/DiegoCorrea/Clustering_Calibration) |
| 7/10 | What If Recommender Systems Were Circuits? (CiRe) — Politecnico di Bari / Sapienza / Edinburgh / Klagenfurt / Miniml.AI, arXiv 2612.22996 — [anonymous.4open.science/r/CiRe-2B56](https://anonymous.4open.science/r/CiRe-2B56/) |
| 7/10 | FacetRec: Composing Preference Facets for Sequential Recommendation (FacetRec) — University of Chinese Academy of Sciences / Xi'an Jiaotong-Liverpool University, arXiv 2612.19766 — [github.com/LIZESHENG13/FacetRec](https://github.com/LIZESHENG13/FacetRec) |
| 7/10 | Enhancing Transition Pattern Memorization and Generalization in Generative Recommendation (TMGRec) — South China University of Technology, arXiv 2612.21865 — [anonymous.4open.science/AllRec_TMGRec](https://anonymous.4open.science/r/AllRec_TMGRec-8C06/) |
| 7/10 | Base-Preserving Boundary Calibration for LLM-Enhanced Sequential Recommendation (BPBC) — The University of British Columbia / HKUST / HKU, AAAI 2027, arXiv 2612.08653 — [github.com/Jinfeng-Xu/BPBC](https://github.com/Jinfeng-Xu/BPBC)
| 7/10 | COPE: Continual Personalization of LLMs under Sparse User Feedback via User Embeddings and Self-Evaluation (COPE) — USTC / Qwen Business Unit of Alibaba, arXiv 2609.26853 — [github.com/Quark-Medical/COPE](https://github.com/Quark-Medical/COPE) |
| 7/10 | Learning Path Recommendation via Self-Corrective Discrete Diffusion with Pedagogically Aware Guidance (LPR-Diff) — KAIST / MongooseAI / Omelet, AAAI 2027, arXiv 2612.10336 — [github.com/HyeonGyu-Kang/LPR-Diff](https://github.com/HyeonGyu-Kang/LPR-Diff)
| 7/10 | RoBlock: Wide and Deep Scaling of Recommender Systems via Embedding Collapse Mitigation (RoBlock) — Hong Kong University of Science and Technology (Guangzhou) / Tencent Inc., AAAI 2027, arXiv 2612.04890 — [github.com/vasile-paskardlgm/RoBlock](https://github.com/vasile-paskardlgm/RoBlock)
| 7/10 | Hypergraph Reasoning and Clustering-based Aspect Enhancement for Explainable Recommendation (H-CLARE) — VNU University of Engineering and Technology / TU Delft, arXiv 2612.03416 — [github.com/L2R-UET/H-CLARE](https://github.com/L2R-UET/H-CLARE)
| 7/10 | Improving Sequential Recommendation through Reinforced Serendipitous Guidance from LLMs (RESELL) — Shandong University / Kuaishou Technology / University of Amsterdam, WSDM 2027, arXiv 2612.03849 — [github.com/hongxicui111-eng/RESELL](https://github.com/hongxicui111-eng/RESELL)
| 7/10 | Proactive Dimension-Adaptive Denoising for Graph Collaborative Filtering via Representation Coherence (NDL) — Netease Media Group, arXiv 2611.11801 — [github.com/GordonDongZHAO/NDL](https://github.com/GordonDongZHAO/NDL) |
| 7/10 | User-Adaptive Fusion of Multiple Foundation Models for Recommender Systems (UF2O) — KAIST, WSDM 2027, arXiv 2611.31951 — [github.com/kswoo97/UFFO](https://github.com/kswoo97/UFFO)
| 7/10 | Evidence Before Sampling: Interpretable Implicit Negative Candidate Discovery for Recommendation (Neg-Cand-ID) — Michigan State University / Intuit, WSDM 2027, arXiv 2610.07708 — [github.com/Shreyarajpal12/Neg-Cand-ID](https://github.com/Shreyarajpal12/Neg-Cand-ID) |
| 7/10 | Cross-Domain Sequential Recommendation with Representation-Level User Transfer (FLADRec) — Skolkovo Institute of Science and Technology / HSE / Sber AI Lab, CIKM 2026, arXiv 2610.35550 — [github.com/aa-samra/fladrec](https://github.com/aa-samra/fladrec) |
| 7/10 | RELAY: One Query, Two Roles for Sequential Recommendation (RELAY) — University of Chinese Academy of Sciences, arXiv 2610.36000 — [github.com/LIZESHENG13/RELAY](https://github.com/LIZESHENG13/RELAY) |
| 7/10 | WAR-CRAFT: Refining Web API Recommendations through Requirement Auditing (WAR-CRAFT) — University of Illinois Urbana-Champaign / HUST / MBZUAI, arXiv 2611.00564 — [github.com/ZsXu-enrico/WAR-CRAFT](https://github.com/ZsXu-enrico/WAR-CRAFT) |
| 7/10 | Learning to Reason with Predictive Gains for Generative Recommendation (GainReason) — Renmin University of China / Alibaba International Digital Commerce Group, arXiv 2611.21441 — [github.com/easonzyli/GainReason](https://github.com/easonzyli/GainReason) |
| 7/10 | Reflection Is Not Always Worth It: Budgeted Reflection Allocation for Recommendation Agents (BRAVE) — The University of British Columbia / The Hong Kong Polytechnic University, WSDM 2027, arXiv 2611.19847 — [github.com/Jinfeng-Xu/BRAVE](https://github.com/Jinfeng-Xu/BRAVE) |
| 7/10 | ShopMind: A Mental World Model for Personalized and Realistic E-commerce User Simulation (ShopMind) — Peking University / Alibaba Group, arXiv 2611.11897 — [anonymous.4open.science/r/ShopMind-0E94](https://anonymous.4open.science/r/ShopMind-0E94) |
| 7/10 | Robustness Analysis of Pareto-based Joint Evaluation of Fairness and Relevance in Recommender Systems (DPFR) — University of Copenhagen, arXiv 2610.27850 — [github.com/theresiavr/robustness-DPFR-recsys-evaluation](https://github.com/theresiavr/robustness-DPFR-recsys-evaluation) |
| 7/10 | Distribution-Level Contrastive Supervision for Generative Recommendation (SODA) — University of Science and Technology of China / Upwork, RecSys 2026 — [github.com/freyasa/SODA](https://github.com/freyasa/SODA) |
| 7/10 | A Redundancy Reduction Approach for Controllable Sequential Recommendations (BT-SR) |
| 7/10 | AdaM-Rec: Adaptive Modality Routing for Multimodal Recommendation (AdaM-Rec) |
| 7/10 | Addressing Cross-Stage Decoupling of Semantic and Collaborative Signals in Generative Recommendation (SCRec) |
| 7/10 | An Efficient and Effective Agentic Group Shilling Attack on Recommender Systems (AGAS) |
| 7/10 | Are We Really Making Progress in Group Recommendation? Unmasking the Tie-Breaking Illusion (Tie-Breaking) |
| 7/10 | Beyond Modality Harmony: Orthogonal Purification and Topology-Guided MoE for Conflict-Aware Multimodal Recommendation (OrthoRec) |
| 7/10 | Beyond Noisy Signals: Dual-Level Denoising for Multi-modal Sequential Recommendation (DDMSR) |
| 7/10 | Beyond Successor Accuracy: State Retention for Recursive Self-Improvement in Recommendation (RecRSI) |
| 7/10 | Can We Steer the Black-Box? Towards Controllability-Centric Evaluation of Recommender Systems with Collaborative Agents (CtrlBench-Rec) |
| 7/10 | CARD: Counterfactual Attention Regulation Diffusion for Diffusion-based Sequential Recommendation (CARD) — Sun Yat-sen University / Peng Cheng Laboratory, ICASSP 2026 — [github.com/yanqilong3321/CARD](https://github.com/yanqilong3321/CARD) |
| 7/10 | Closing the Long-Short View Gap in Sequential Recommendation without Cached History |
| 7/10 | CoFiRec: Coarse-to-Fine Tokenization for Generative Recommendation (CoFiRec) |
| 7/10 | CRAMER: Control via Request-Aware Masking for Editing Recommenders (CRAMER) |
| 7/10 | CutBCE: A Fused Binary Cross-Entropy Loss for Large-Vocabulary Sequential Recommendation (CutBCE) |
| 7/10 | Decision4Rec: A Jev-Inspired Framework of Decision Models on Knowledge and Active Graphs for Multi-Agent Recommender Systems (Decision4Rec) |
| 7/10 | Diagnosing and Mitigating Retrieval Bottlenecks in LLM-Based Cold-Start Recommendation (LHF) |
| 7/10 | DiffGRM: Diffusion-based Generative Recommendation Model (DiffGRM) — Kuaishou, WWW 2026 — [github.com/liuzhao09/DiffGRM](https://github.com/liuzhao09/DiffGRM) |
| 7/10 | Difficulty-Aware Semantic-ID Optimization for Generative Recommendation (DASO) |
| 7/10 | DoPR: Reusable Compressed Document Prefixes for Efficient LLM Reranking (DoPR) |
| 7/10 | Dual-Diffusional Generative Fashion Recommendation (DualFashion) |
| 7/10 | Dual-Stream MLP is All You Need for CTR Prediction (DS-MLP) |
| 7/10 | Embedding Surgery: Localized Updates for Adaptive Ranking Correction in Dense Retrieval |
| 7/10 | Empowering Compact LLMs with Fusion of Layer-wise Exits for Recommendation (FLEXRec) |
| 7/10 | Enhancing Group Recommendation with Memory-Augmented Reasoning in LLM Agent (AGR) |
| 7/10 | Eval4DiRec: A Unified and Systematic Evaluation Framework for Diffusion-based Recommender Systems (Eval4DiRec) |
| 7/10 | Evo-Rec: Learning Better Reasoning for Generative Recommendation with Semantic IDs (Evo-Rec) |
| 7/10 | Fast and Feasible: Permutation-based Constrained Reranking for Revenue Maximization (PermR) |
| 7/10 | FatsMB: From Agnostic to Specific: Latent Preference Diffusion for Multi-Behavior Sequential Recommendation (FatsMB) |
| 7/10 | FAVE: Flow-based Average Velocity Establishment for Sequential Recommendation |
| 7/10 | FedHUR: Learning Hierarchical Utility-Guided Client Relations for Personalized Federated Recommendation |
| 7/10 | FINALLY: A Dataset Recommender System for Recommender-Systems Research |
| 7/10 | FLASH: Rethinking Semantic ID Construction for Generative Recommendation: SimHash with Parallel Decoding and Semantic Alignment (FLASH) |
| 7/10 | Generative Archetype-Grounded Item Representations for Sequential Recommendation (GenAIR) |
| 7/10 | Harmonizing Semantic and Collaborative in LLMs: Reasoning-based Embedding Generator for Sequential Recommendation (ReaEmb) |
| 7/10 | HyCoRec: Hypergraph-Enhanced Multi-Preference Learning for Alleviating Matthew Effect in Conversational Recommendation |
| 7/10 | IDs That Mean Something: A Hands-On Tutorial on Semantic IDs for Recommender Systems (Semantic-ID-Tutorial) — Huawei Ireland Research Center / University College Dublin, CIKM 2026 — [github.com/saghiles/semantic-id-tutorial](https://github.com/saghiles/semantic-id-tutorial) |
| 7/10 | IntBMoE: Integrating Block-Level Conditioning into Expert Composition for Full-Participation Mixture-of-Experts (IntBMoE) |
| 7/10 | ItemRAG: Item-Based Retrieval-Augmented Generation for LLM-Based Recommendation |
| 7/10 | Iterative Semantic Reasoning from Individual to Group Interests for Generative Recommendation with LLMs (ISRF) |
| 7/10 | JBM-Diff: Joint Behavior-guided and Modality-coherence Conditional Graph Diffusion Denoising for Multi-Modal Recommendation (JBM-Diff) |
| 7/10 | JobCCC: A Constraint-Aware Conversational Job Recommendation Benchmark and Method (JobCCC) |
| 7/10 | KL-MOPD: Discrepancy-Aware Multi-Objective On-Policy Distillation for Generative Recommendation (KL-MOPD) — Zhejiang University / Alibaba Group, arXiv 2610.36973 |
| 7/10 | Learning Decomposed Contextual Token Representations from Pretrained and Collaborative Signals for Generative Recommendation (DECOR) |
| 7/10 | Learning Multiresolution Relevance for Hierarchical Generative Retrieval (RARS) |
| 7/10 | Learning to Rotate: Temporal and Semantic Rotary Encoding for Sequential Modeling (SIREN-RoPE) |
| 7/10 | LIME-Rec: Auditing Semantic Gains in Sequential Recommendation — A Lightweight Recovery Test |
| 7/10 | LMStaR: Language Models for Statement Ranking (LMStaR) — Sorbonne University, Paris, France / AgroParisTech, UMR MIA Paris-Saclay, arXiv 2611.04775 — [github.com/BenKabongo25/language-models-statement-ranking](https://github.com/BenKabongo25/language-models-statement-ranking) |
| 7/10 | MemRetriever: Learning to Search, Reflect, and Retrieve from Long-Term Memory |
| 7/10 | Mitigating Popularity Bias in Sequential Recommendations with Sparse Prior-Regularized Objective (PR-entmax) — Sber AI Lab / Lomonosov MSU, CIKM 2026 — [github.com/Antondfger/Sparse-Prior-Regularized](https://github.com/Antondfger/Sparse-Prior-Regularized) |
| 7/10 | Mixture-of-Experts Knowledge Graph Retrieval-Augmented Generation for Multi-Agent LLM-based Recommendation (MixRAGRec) |
| 7/10 | MLLMRec-R1: Incentivizing Reasoning Capability in LLMs for Multimodal Sequential Recommendation (MLLMRec-R1) — Hefei University of Technology — [github.com/wangyu0627/MLLMRec-R1](https://github.com/wangyu0627/MLLMRec-R1) |
| 7/10 | MLPs are Efficient Distilled Generative Recommenders (SID-MLP) |
| 7/10 | MV-Thinker: Think Globally, Generate Personally: Multi-View Thinking with Adaptive Generation for Generative Recommendation (MV-Thinker) — City University of Hong Kong / Tencent Platform and Content Group, arXiv 2611.02463 — [anonymous.4open.science/r/MV-Thinker](https://anonymous.4open.science/r/MV-Thinker) |
| 7/10 | Octen-WebGR: Scaling Generative Retrieval to 200 Million Web Pages (Octen-WebGR) — Octen, arXiv 2610.35256 |
| 7/10 | OptST: Optimizing Semantic Tokenization for LLM-Enhanced Recommendation (OptST) — Shenzhen Technology University / Shenzhen University / The Hong Kong Polytechnic University / McGill University, Findings of WSDM 2027 — [github.com/chchchchc1023/wsdm27-optst](https://github.com/chchchchc1023/wsdm27-optst) |
| 7/10 | OneSearch-V2: The Latent Reasoning Enhanced Self-distillation Generative Search Framework (OneSearch-V2) |
| 7/10 | Popcorn: A Configurable Benchmark for Visual Evidence in Multimodal Movie Recommendation (Popcorn) |
| 7/10 | Prompt Optimization for User Simulation in Conversational Recommender Systems (UserSimulator) |
| 7/10 | Quanta: A Self-Contained Python Library for Hybrid Retrieval over Quantised Embeddings, Lexical Indexes, and Knowledge Graphs (Quanta) |
| 7/10 | R3-VAE: Reference Vector-Guided Rating Residual Quantization VAE for Generative Recommendation |
| 7/10 | RAGR: Review-Augmented Generative Recommendation |
| 7/10 | RAMP: Robust Ad Recommendation Under Limited Personalized-Feature Availability via Masking and Alignment Pathways |
| 7/10 | RAR: Retrieval Augmented Conversational Recommendation with Reinforcement Learning (RAR) — UIUC / Google DeepMind / UC San Diego — [github.com/Yueeeeeeee/RAR](https://github.com/Yueeeeeeee/RAR) |
| 7/10 | Reasoning over Semantic IDs Enhances Generative Recommendation (SIDReasoner) |
| 7/10 | Reasoning Reranking with Semantic IDs as the Sole Item Representation (ReRankID) — Google / University of Toronto — [github.com/lilv98/ReRankID](https://github.com/lilv98/ReRankID) |
| 7/10 | Rec-R1: Bridging Generative Large Language Models and User-Centric Recommendation Systems via Reinforcement Learning |
| 7/10 | RecPFN: Prior-Fitted Networks for In-Context-Based Recommendations (RecPFN) |
| 7/10 | RecRSI: Mechanism-Guided Discovery of Recommendation Algorithms (RecRSI) — Shanghai Jiao Tong University, China — [github.com/DynamisG210/RecRSI](https://github.com/DynamisG210/RecRSI) |
| 7/10 | RecToolBench: Benchmarking Recommendation-Specific Tool Orchestration under Fuzzy User Intent |
| 7/10 | REDSI: Addressing the Reproducibility and Evaluation Consistency of Differentiable Search Indexing for Document Retrieval |
| 7/10 | ReMaRk: Many Right Answers, One Training Example: Removing Responder Noise from GRPO for LLM Recommenders (ReMaRk) — Nanyang Technological University — [github.com/LiXin97/ReMaRk](https://github.com/LiXin97/ReMaRk) |
| 7/10 | Repeated Queries Exhaust an LLM's Brand Recommendations but Not Its Sources |
| 7/10 | REPREC: Representation Driven Parameter-Efficient Recommendation System (REPREC) |
| 7/10 | Reproducing FACTER: Fairness via Conformal Thresholding and Prompt Repair |
| 7/10 | Rethinking Item Tokenization in Generative Recommenders: From Fixed Atoms to Semantic Subwords (SST) |
| 7/10 | RouteRec: Behavior-Guided Sparse Routing for Sequential Recommendation (RouteRec) |
| 7/10 | RSIR: Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control (RSIR) |
| 7/10 | SAERec: Constructing Fine-grained Interpretable Intents Priors via Sparse Autoencoders for Recommendation (SAERec) |
| 7/10 | SafeCRS: Personalized Safety Alignment for LLM-Based Conversational Recommender Systems (SafeCRS) — UIC / UIUC / Amazon, KDD 2026 — [github.com/xxyyffyeah/SafeCRS](https://github.com/xxyyffyeah/SafeCRS) |
| 7/10 | SIDInspector: A Mapping-First Diagnostic Resource for Semantic-ID Tokenizers |
| 7/10 | Skill Is Not Document: A Query-Conditional Benchmark and Two-Stage Retriever for LLM Agent Skill Routing (R3) |
| 7/10 | SPRIG: Semantic-ID-enhanced Paths for Knowledge Graph-based Generative Recommendation (SPRIG) |
| 7/10 | Stream-aware Side Adaptation for Large Pre-trained Multimodal Embedding Models in Sequential Recommendation (Stresa) |
| 7/10 | Structure-Aligned History Learning with Subspace-Structured Semantic IDs for Generative Recommendation (SAHL) |
| 7/10 | SURF: Subtractive Updates for Recommender Forgetting (SURF) |
| 7/10 | SynGR: Unleashing the Potential of Cross-Modal Synergy for Generative Recommendation (SynGR) |
| 7/10 | tau-Rec: A Verifiable Benchmark for Agentic Recommender Systems |
| 7/10 | Teach Multimodal Recommendation Model to See via Personalized Visual Extraction and Adaptive Learning (REVEAL) |
| 7/10 | The Best of Both Worlds: Harmonizing Semantic and Hash IDs for Sequential Recommendation (H²Rec) |
| 7/10 | Think Harder Where It Matters: Item-Level Adaptive Recursion for Sequential Recommendation (LoopRec) — Renmin University of China — [github.com/Elpmis117/LoopRec](https://github.com/Elpmis117/LoopRec) |
| 7/10 | Towards Effective Structured Context Modeling for Conversational Recommender Systems via Dual-node Monte Carlo Tree Search (DREAMS) |
| 7/10 | Two-Sided State-Space Models for Sequential Recommendation with Non-Random Multimodal Review Feedback (TS-SSM) |
| 7/10 | Uncertainty and Fairness Awareness in LLM-Based Recommendation Systems |
| 7/10 | Uncertainty-aware Generative Recommendation (UGR) |
| 7/10 | URecJPQ: Memory-efficient Multimodal Recommendation Models through RecJPQ in Large-Scale Scenarios (URecJPQ) |
| 7/10 | UserArena: Benchmarking Interactive User Simulation for Long-Horizon Shopping Agents (UserArena) — Leiden University / Renmin University of China / Alibaba Group / Institute of Computing Technology, CAS — [github.com/RecGPT-Team/UserArena](https://github.com/RecGPT-Team/UserArena) |
| 7/10 | Who Owns the AI Recommendation? A Multi-Industry Empirical Map of Brand Category Ownership Across Large Language Models (LLM Brand) |
| 7/10 | X-KGRank: A Knowledge Graph RAG Framework for Explainable Recommendations via Pattern Mining and LLM Re-Ranking (X-KGRank) |
| 7/10 | HARP: Training-Free Dual-Profile Agentic Communication for LLM-Based Recommendation (HARP) — Harbin Institute of Technology, Shenzhen / Great Bay University, NeurIPS 2026 — [github.com/Jove-Zhen/HARP](https://github.com/Jove-Zhen/HARP) |
| 7/10 | tau-Rec-Books: A Disclosure-Controlled Benchmark for Requirement Elicitation in Agentic Recommender Systems (tau-Rec-Books) — Princeton University, arXiv 2611.04459 — [github.com/nbharaths/tau-rec](https://github.com/nbharaths/tau-rec) |
| 7/10 | PFA: Attention Can Be Progressively Focused in Long-Sequence Generative Recommendation (PFA) — [anonymous.4open.science/r/PFA-review-088D](https://anonymous.4open.science/r/PFA-review-088D) |
| 7/10 | LUMIR: Decoupled Multimodal Representation Learning from Heterogeneous Data for Next-POI Recommendation (LUMIR) — University of Klagenfurt, arXiv 2611.14004 — [github.com/wzehui/LUMIR](https://github.com/wzehui/LUMIR) |
| 7/10 | Benchmarking LLM Next-Step Recommendations with Knowledge Space Theory (KST-Benchmark) — St.Gallen University of Teacher Education, arXiv 2611.13667 — [github.com/pstnr/Benchmarking-LLM-Next-Step-Recommendations-with-Knowledge-Space-Theory](https://github.com/pstnr/Benchmarking-LLM-Next-Step-Recommendations-with-Knowledge-Space-Theory) |
| 7/10 | CascadeRec: Deployed Adaptive LLM Compute Allocation for Multi-Tenant Content Recommendation (CascadeRec) — Workday AI Research, IAAI-27, arXiv 2611.08566 — [github.com/GuilinDev/llm-cascade-reranking](https://github.com/GuilinDev/llm-cascade-reranking) |
| 7/10 | CRAFTS: Candidate-Ranking Agent with Feedback-Refined Transferable Skills (CRAFTS) — Chongqing University / Griffith University, WSDM 2027 Findings, arXiv 2611.39730 — [github.com/ooYooYoo/CRAFTS_code](https://github.com/ooYooYoo/CRAFTS_code)
| 7/10 | Semantic IDs Are Interfaces: Stability-Constrained Evolution for Continual Generative Recommendation (SCOPE) — UBC / HK PolyU / HKUST / HKU, KDD 2027, arXiv 2612.01572 — [github.com/Jinfeng-Xu/SCOPE](https://github.com/Jinfeng-Xu/SCOPE) |
| 6.5/10 | On Efficiency-Effectiveness Trade-off of Diffusion-based Recommenders (TA-Rec) |
| 6.5/10 | RES-MR: Risk-Aware Reasoning for Explainable and Safe Medication Recommendation (RES-MR) |
| 6/10 | Language Models as Semantic Augmenters for Sequential Recommenders (LaMAR) — Texas A&M University, LREC 2026, arXiv 2510.18046 — [github.com/mahsavalizadeh/LaMAR](https://github.com/mahsavalizadeh/LaMAR) |
| 6/10 | Revisiting Graph Collaborative Filtering: A Propagator-Conditioned Optimization Perspective (EQUIP) — USTC / NUDT / iFLYTEK AI Research, AAAI 2027, arXiv 2612.09108 — [github.com/LingFeng-Liu-AI/EQUIP](https://github.com/LingFeng-Liu-AI/EQUIP) |
| 6/10 | SAGE-PAIR: Source-Pretrained Routed Residual Adaptation for Sparse-Feedback Recommendation (SAGE-PAIR) — Southwest Jiaotong University / Peking University / Guangzhou University, arXiv 2611.09728 — [anonymous.4open.science/r/SAGE-PAIR-610E](https://anonymous.4open.science/r/SAGE-PAIR-610E/)
| 6/10 | REI: Learning Ideation from Repository Evolution — Alibaba Group / Wuhan University / MBZUAI, arXiv 2611.33183 — [github.com/Gabriel-reina/spod](https://github.com/Gabriel-reina/spod), partial SPOD-only release
| 6/10 | LM-based Personalized Travel Planner (TravelPlanner-Agent) — University of Moratuwa / WSO2, arXiv 2611.25531 — [github.com/nimashaklaa/TravelPlanner_Research](https://github.com/nimashaklaa/TravelPlanner_Research) |
| 6/10 | DualClusterNet: Personalized Pattern-Space Composition for Next-POI Recommendation (DualClusterNet) — Shanghai Jiao Tong University / East China Normal University, arXiv 2611.03726 — [anonymous.4open.science/r/DualClusterNet-F4EE](https://anonymous.4open.science/r/DualClusterNet-F4EE/) |
| 6/10 | AutoRSE: Evaluating LLM Agents as Recommendation Engineers for Self-Evolving Recommender Systems (AutoRSE) — University of Science and Technology of China / National University of Singapore, arXiv 2610.37228 |
| 6/10 | A Behavioral Trait Leaks into Preferences: Diagnosing Trait Interference in LLM User Simulators (PQA) |
| 6/10 | Beyond Centralization: User-Controlled Federated Recommendations |
| 6/10 | Beyond Dense Connectivity: Explicit Sparsity for Scalable Recommendation (SSR) |
| 6/10 | Beyond Uniform Token Training: A Multi-Target Framework for Learning Token-Weighted Objectives in Generative Recommenders (Beyond Uniform Token Training) |
| 6/10 | CARD: Non-Uniform Quantization of Visual Semantic Unit for Generative Recommendation |
| 6/10 | CogRec: Structure-Cognitive Fast-and-Slow Reasoning for Generative Recommendation (CogRec) |
| 6/10 | Computed, not Memorized: Bit-Factorized Identifiers for Efficient Generative Retrieval (Bit-Factorized) — Leiden University / Radboud University — [anonymous.4open.science/r/bit_factorized_token-2C13](https://anonymous.4open.science/r/bit_factorized_token-2C13/) |
| 6/10 | Diffusion Language Model for Recommendation (DLMRec) |
| 6/10 | Empowering Cross-Domain Sequential Recommendation with Hybrid Tokenization and Serial-Parallel Decoding (GenCDSR) |
| 6/10 | Evaluating Brand Retrieval and Ranking in Large Language Model Recommendations |
| 6/10 | From Overlooked to Explored: Recovering Item Relations via Mixture of Perspectives for Sequential Recommendation (PRISM) |
| 6/10 | Generate What You Can Trust: Content Credibility in Generative Recommenders (CreGR) |
| 6/10 | GraphLoRA: Structure-Aware Low-Rank Adaptation for Large Language Model Recommendation |
| 6/10 | HEM-Med: A Hierarchical Agentic Memory Framework for Safe Multi-Center Medication Recommendation (HEM-Med) — Qilu University of Technology / University of Technology Sydney — [anonymous.4open.science/r/anonymous-HEM-Med-0935](https://anonymous.4open.science/r/anonymous-HEM-Med-0935/) |
| 6/10 | How to Train Your Recommender: Ensuring Long-term Fairness (How to Train Your Recommender) — Deakin University, arXiv 2612.16045 — [anonymous.4open.science/r/how_to_train_your_recommender-D344](https://anonymous.4open.science/r/how_to_train_your_recommender-D344/README.md)
| 6/10 | HyperTrace: Hypothesis-Based Preference Tracing for Online LLM Personalization |
| 6/10 | HypRQ-VAE: Hyperbolic Item Indexing for Long-Tail-Aware Generative Recommender Systems (HypRQ-VAE) |
| 6/10 | LLM Recommenders Produce Demographic Inequality Through Content Preferences — University of Zurich, arXiv 2610.41854 — [github.com/paganick/llm-recsys-twitter-yougov-PNAS](https://github.com/paganick/llm-recsys-twitter-yougov-PNAS) |
| 6/10 | Trust-Aware Recommenders in Multi-Armed Bandits (Trust-Aware Bandits) — Stanford University / University of Maryland / Ben-Gurion University of the Negev, arXiv 2612.21285 — [github.com/connie-hh/Trust-Aware-Bandits](https://github.com/connie-hh/Trust-Aware-Bandits) |
| 6/10 | What Gets Hacked in a Collaborative Reward for LLM Recommenders: The Part That Does Not Depend on the User (LLM4Rec-CF-Bias) — University of California, San Diego, USA, arXiv 2611.07588 — [anonymous.4open.science/r/LLM4Rec-CF-Bias-27EF](https://anonymous.4open.science/r/LLM4Rec-CF-Bias-27EF/) |
| 6/10 | MARS: Multi-rate Aggregation of Recency Signals for Sequential Recommendation across Sparse and Dense Regimes (MARS) |
| 6/10 | Mitigating Matthew Effect: Multi-Hypergraph Boosted Multi-Interest Self-Supervised Learning for Conversational Recommendation (HiCore) |
| 6/10 | MuSID-KD: Multigranularity Knowledge Distillation for Generative Recommendation with Semantic IDs (MuSID-KD) — East China Normal University, arXiv 2610.35218 |
| 6/10 | PAPA: Online Personalized Active Preference Alignment (PAPA) |
| 6/10 | Personalization Matters: Long-Horizon Conversation Agent with User-Centric Information in Online Shopping Interactions (Personalization Matters) |
| 6/10 | PsyBer-Agent: A Psychology-Driven User Agent for Recommender Systems (PsyBer-Agent) — Xi'an Jiaotong-Liverpool University / University of Liverpool / Alibaba Group — [anonymous.4open.science/r/CC66F](https://anonymous.4open.science/r/CC66F/) |
| 6/10 | QD-Rec: Open-Ended Evolution of Recommendations via Quality-Diversity (QD-Rec) — Sakana AI — [github.com/SakanaAI/QD-Rec](https://github.com/SakanaAI/QD-Rec) |
| 6/10 | Recommender System as Slow and Fast Thinkers (DS-Frame) |
| 6/10 | RecSoup: Efficient Model Merging Approach for Controllable Multi-Objective Recommendation (RecSoup) — Renmin University of China, CIKM 2026 — [github.com/35798642/RECSOUP](https://github.com/35798642/RECSOUP) |
| 6/10 | ReGen: Controllable Generative Recommendation via Guided Token Refinement (ReGen) — Xi'an Jiaotong-Liverpool University / University of Liverpool / The Hong Kong Polytechnic University — [github.com/zhang-haichao/ReGen](https://github.com/zhang-haichao/ReGen) |
| 6/10 | Residual Dominance as a Structural Account of Last-Item Reliance in Causal Self-Attention Recommenders (Residual Dominance) |
| 6/10 | Scaling Graph Neural Networks for Friend Recommendation: Multi-Hash User Embeddings and Temporal Neighbor Sampling |
| 6/10 | SemPOI-RL: Aligning LLM Semantic Reasoning for Interpretable Out-of-Town POI Sequential Generation (SemPOI-RL) — Beihang University — [github.com/Wind-Flipped/SemPOI-RL](https://github.com/Wind-Flipped/SemPOI-RL) |
| 6/10 | SG-UMP: Sequence-Guided Universal Multimodal Prioritization Calculation Framework (SG-UMP) |
| 6/10 | SharpRec: Sharpness-aware Model Merging with Salience Recovery for LLM-based Cross-Domain Sequential Recommendation (SharpRec) |
| 6/10 | Tackling the Modality Inhibitance Effect with Wavelet-based Modality Integration in Multi-modal Recommendation (MMWave) — Nanyang Technological University, IEEE TKDE 2026 — [github.com/kennethorq/MMWave](https://github.com/kennethorq/MMWave) |
| 6/10 | TATK: Triple-Aware Top-K Learning with Knowledge-Grounded Verification for LLM-based Sequential Recommendation |
| 6/10 | Tlow: Flow-based Item Tokenizer for Recommendation (Tlow) |
| 6/10 | Trading Engagement for Sustainability: Carbon-Aware Re-ranking for E-commerce Recommendations |
| 6/10 | Understanding and Debugging Failures in N-Gram-Based Generative Retrieval |
| 6/10 | UniLang: A Unified Generative Framework for Integrating Machine-Native Symbols into Pretrained LLMs (UniLang) |
| 6/10 | Vela: User Behavior as Supervision Sparks LLM Intelligence (Vela) — AllSpark at Xiaohongshu (RedNote) — [github.com/AllSpark-Research/Vela](https://github.com/AllSpark-Research/Vela) |
| 6/10 | VirtualMLE: A Virtual ML Engineer that Optimizes Sequential Recommenders (VirtualMLE) |
| 6/10 | When the Label Ignores the Request: Auditing Policy-Selected Targets in Synthetic Conversational Music Recommendation (When-the-Label) |
| 6/10 | Whole-Pool Setwise Reranking with Long-Context Language Models (WP-Setwise / DualEnd) |
| 6/10 | Measuring, Revealing and Mitigating Harmful Content Propagation in Recommender Systems (MitiHarm) — City University of Hong Kong, IEEE TPAMI, arXiv 2611.15160 — [github.com/Zhang-xiaokun/MitiHarm](https://github.com/Zhang-xiaokun/MitiHarm) |
| 5.5/10 | PRISM: Purified Representation and Integrated Semantic Modeling for Generative Sequential Recommendation |
| 5/10 | Evolving Structural Unfairness Diagnosis in Dynamic Recommendation Graphs via Counterfactual Learning (CLiF-DyG) — Nanjing University of Aeronautics and Astronautics, arXiv 2612.22090 — [anonymous.4open.science/CLiF-DyG](https://anonymous.4open.science/r/CLiF-DyG/) |
| 5/10 | Adaptive Item-based Collaborative Structures via Noise Rescheduling in Diffusion for Generative Recommendation (ANR-DiffRec) |
| 5/10 | Conversational Recommendation over Live E-Commerce Catalogues with Self-Refreshing Retrieval |
| 5/10 | Decoupled Learning and Selection in Slate Recommendation for Privacy and Stability Under Noisy Scores (Decoupled Slate) — University of Bergen / City University of Macau, RecSys 2026, arXiv 2609.29453 — [github.com/mlgorithm/decoupled-slate-recommendation-recsys-2026](https://github.com/mlgorithm/decoupled-slate-recommendation-recsys-2026) |
| 5/10 | ExPerT: Personalizing LLM Responses to Users' Domain Expertise via Query-Wise Semantic and Keystroke Behavioral Cues (ExPerT) |
| 5/10 | From Feature Interaction to Feature Transport - A Unified Block for Scalable Recommendation Models (CRAFT) |
| 5/10 | Gwhere: Guess Where You Go — Generative Next Point-of-Interest Recommendation in Amap (Gwhere) |
| 5/10 | Hyperbolic RQ-VAE enhanced Generative Recommendation with Differential-Length Codebook Strategy (HG-Rec) |
| 5/10 | Information-Guided Selective Modality-Interest Alignment for Multimodal Recommendation (AMUR) |
| 5/10 | LBR: Towards Mitigating Length Bias in Large Language Models for Recommendation (LBR) |
| 5/10 | OneReason Technical Report |
| 5/10 | Progressive Alignment of Recommender Foundation Model through Multi-Phase Post-Training (Progressive FM Post-Training) |
| 5/10 | SelfDR: Self-Distillation from Reasoning for LLM-Based Recommendation (SelfDR) |
| 5/10 | SimGR: Escaping the Pitfalls of Generative Decoding in LLM-based Recommendation (SimGR) |
| 5/10 | Think2Go: Generative Next POI Recommendation with LLM Reasoning (Think2Go) |
| 4/10 | Cascading Relevance-driven Recommendation Network for CTR Prediction in Trigger-Introduced Recommendation (CRRN) |
| 4/10 | Give the Long-tail More SPACE: Promoting Provider Fairness in Next POI Recommendation (SPACE) |
| 4/10 | GLASS: Coarse-to-Fine Long-term Interest Modeling for Generative Recommendation |
| 4/10 | Multi-Decoder OneRec: Controllable Generative Retrieval for Multi-Objective Industrial Recommendation |
| 4/10 | RecRec: Recursive Refinement for Sequential Recommendation |
| 4/10 | Towards Efficient Reasoning in LLM-Based Recommender Systems via Model Merging (REAM) |
| 4/10 | TRACER: Balancing Stability-Plasticity-Cognitivity Trilemma for LLM Enhanced Continual Recommendation (TRACER) |
| 3/10 | Cheaper is Better: A Discount-Aware Network for Conversion Rate Prediction in E-commerce Recommendation System (DANet) |
| 3/10 | EPIC: Explicit Posterior Item Conditioning for Semantic ID Diffusion Recommendation (EPIC) |
| 3/10 | InforID: Adaptive Semantic Capacity Allocation for Parallel Generative Recommendation (InforID) |
| 3/10 | PVTG / Personalized Video Thumbnail Generation |
| 3/10 | SAGE: Semantic Attribute Graphs for Multi-Entity Visual Retrieval (SAGE) |
| 3/10 | STORM: Stepwise Token Optimization with Reward-Guided Beam Search |
| 3/10 | Tail-Aware Adaptive-k: Query-Adaptive Context Selection for Retrieval-Augmented Generation (TAA-k) |
| 3/10 | TimeRoute: Time-Aware Modality Routing and Diffusion for Multi-Modal Recommendation (TimeRoute) |
| 2/10 | Verifiable Reasoning for LLM-based Generative Recommendation (VRec) |
| 1/10 | TSPORec: Token Selection via Preference Optimization for LLM-Based Sequential Recommendation (TSPORec) |

**Count:** 344 papers as of December 29.

---

## By Keyword

### Beam Search Decoding
- Blocking Is Not Enough: Real-Time Item Filtering for Generative Recommendation (BADGER) — Independent Researcher / University of Southern Queensland / RMIT University, arXiv 2612.44000 (demand-aligned SID codebook + purchase-frequency table rescales surviving beam branches under real-time item filtering)
- Generalizable Generative Recommendation with Relationship-Aware Code Indices (GenGR) — Leiden University / National University of Singapore, arXiv 2612.40566 (adaptive neighborhood decoding redistributes next-code probabilities before beam expansion)
- Diffusion Generative Retrieval of Ordered Slates (DiffROS) — Meta, arXiv 2612.31790 (denoises a full-slate canvas in parallel at each SID level with constant decoding depth, compared against beam-searched autoregressive decoding)
- N-best Verifier for Semantic-ID Generative Retrieval (NBV) — Meta, arXiv 2612.27573 (post-train a tiny verifier on the generator's implemented N-best beam pool for serving-aligned multi-positive ranking)
- LoreGR: Lorentz Prefix Entailment Cones for Hyperbolic Generative Product Retrieval (LoreGR) — USTC / Meituan, AAAI 2027, arXiv 2612.09884 (geodesic prefix-path logit calibration before beam expansion)
- BAD: Backtracking Autoregressive Decoding in Generative Recommendation (BAD) — Zhejiang University / Alibaba Group, arXiv 2612.07775 (frozen backtracking head with Markov-chain implicit backtracking, beam-search compatible)
- Beyond Late Fusion: Reciprocal Critique and Revocable Decoding for Multimodal Generative Recommendation (RECAP) — Kuaishou / BUPT, WSDM 2027, arXiv 2612.04884 (reciprocal-critique localization with revocable prefix repair back into the fixed-width beam)
- Jev-GR: Autoregressive Semantic ID Prediction with a Decision LLM for Generative Recommendation (Jev-GR) — Tianjin University / Hohai University, arXiv 2611.41084 (branching-prefix scoring with catalog-constrained beam search)
- LAMP: Language-Aligned Multi-Intent Parallel Decoding of Semantic IDs for Generative Recommendation (LAMP) — HKUST / Trip.com, arXiv 2611.41409 (single-pass full-code scoring that avoids autoregressive beam pruning)
- Towards Efficient Whole Page Ranking with One-Pass Inference (MIS) — Meta Platforms, Inc., arXiv 2611.05542
- FedCGR: Federated Cross-Domain Generative Recommendation (FedCGR) — CIKM 2026
- GenRec / LLM-Backed Ranker — Netflix
- Closing the Indexing-Decoding Gap in Multimodal Generative Retrieval via Prefix Retention Optimization (PRO)
- GCRS: Generative Conversational Recommender System
- Generative Recommendation for Large-Scale Advertising (GR4AD)
- ThinkGR: Integrating Chain-of-Thought into Generative Retrieval
- LLaDA-Rec: Discrete Diffusion for Parallel Semantic ID Generation in Generative Recommendation
- MiniOneRec: An Open-Source Framework for Scaling Generative Recommendation
- Unified Value Alignment for Generative Recommendation in Industrial Advertising (UniVA)
- Objective Shaping with Hard Negatives: Windowed Partial AUC Optimization for RL-based LLM Recommenders
- PROMISE: Process Reward Models Unlock Test-Time Scaling Laws in Generative Recommendations
- SCOReD: Student-Aware CoT Optimization for Recommendation Distillation (SCOReD)
- SmartGR: Hierarchy and Beam-Aware Knowledge Distillation for Generative Recommendation (SmartGR)
- [STATIC] Vectorizing the Trie: Efficient Constrained Decoding for LLM-based Generative Retrieval on Accelerators
- STORM: Stepwise Token Optimization with Reward-Guided Beam Search
- APAO: Bridging the Training-Inference Gap in Generative Recommendation via Adaptive Prefix-Aware Optimization (APAO)
- GR2 Technical Report (GR2)
- UniSGR: Unified Framework for Semantic ID Generation and Ranking (UniSGR)
- PauseRec: Implicit Reasoning for LLM-based Generative Recommendation (PauseRec)
- HoloRec: Holistic Encoding and Interleaved Reasoning for Generative Recommendation (HoloRec)
- AsymRec: Asymmetric Generative Recommendation via Multi-Expert Projection and Multi-Faceted Hierarchical Quantization (AsymRec)
- DeGRe: Dense-supervised Generative Reranking for Recommendation (DeGRe)
- DaV-Gen: End-to-End Generative Retrieval via Draft-and-Verify (DaV-Gen)
- OneReason Technical Report (OneReason)
- Learning Decomposed Contextual Token Representations from Pretrained and Collaborative Signals for Generative Recommendation (DECOR)
- GenRec: A Preference-Oriented Generative Framework for Large-Scale Recommendation (GenRec)
- LASAR: Latent Adaptive Semantic Aligned Reasoning for Generative Recommendation (LASAR)
- GateSID: Adaptive Gating for Balancing Semantic and Collaborative Signals in Recommendation (GateSID)
- NEO: A Unified Language Model for Large Scale Search, Recommendation, and Reasoning (NEO)
- FORGE: Forming Semantic Identifiers for Generative Retrieval in Industrial Datasets (FORGE)
- Conditional Memory Enhanced Item Representation for Generative Recommendation (ComeIR)
- The Best of Both Worlds: Harmonizing Semantic and Hash IDs for Sequential Recommendation (H²Rec)
- IBA / IG Budget Allocation -- Chongqing U / Griffith U
- RecRec / Recursive Reasoning -- U Glasgow / Amazon / CMU / NUS
- Gryphon / Item-Level Scoring -- Yandex
- PrefixMem / SID Encoder -- Pinterest
- BONSAI / Decoding Trie Optimization -- MSU / Snap
- GenRecEdit: Adapting Model Editing for Generative Recommendation with Cold-Start Items (GenRecEdit)
- GBLA: Gated Bidirectional Linear Attention for Generative Retrieval (GBLA)
- DRQ: Understanding SID Tokenizer Failures via Decoupled Residual Quantization (DRQ)
- HiSAC: Hierarchical Sparse Activation Compression for Recommenders (HiSAC)
- Beyond Item IDs: Scaling Short-Form-Video Recommendation via Semantic-Native Long Sequence Modeling
- RankGR: Rank-Enhanced Generative Retrieval with Listwise Direct Preference Optimization in Recommendation (RankGR)
- OneBar: An End-to-End Content-Grounded Generative Query Recommendation Framework for E-Commerce Video Feeds (OneBar)
- TokenMinds: Pretrained User Tokens and Embeddings for User Understanding in Large Recommender Systems (TokenMinds)
- RecGPT-V3 Technical Report (RecGPT-V3)
- Topology-Aware Tokenization for Generative Recommendation (TopoTok)
- TSGR: Taobao Search Generative Retrieval (TSGR)
- BARGE: Bridging the Structural Gap — Adapting Autoregressive Generation for Recommendation (BARGE)
- DLMRec: Diffusion Language Model for Recommendation (DLMRec)
- CapsID: Soft-Routed Variable-Length Semantic IDs for Generative Recommendation (CapsID)
- GLASS: Coarse-to-Fine Long-term Interest Modeling for Generative Recommendation (GLASS)
- DIG: Discrimination Is Generation — Unifying Ranking and Retrieval from a Tokenizer Perspective (DIG)
- CaLIR: Category-Guided Latent Intent Reasoning for Generative Retrieval in E-Commerce (CaLIR)
- SynGR: Cross-Modal Synergy for Generative Recommendation (SynGR)
- DREAM: Dynamic Refinement of Early Assignment Mappings (DREAM)
- SimGR: Escaping the Pitfalls of Generative Decoding in LLM-based Recommendation (SimGR)
- OneFeed: A Unified Generative Framework for Feed Content Enhancement and Query Generation (OneFeed)
- CogRec: Structure-Cognitive Fast-and-Slow Reasoning for Generative Recommendation (CogRec)
- LaRec: Unleashing LLM-based Latent Reasoning for Generative Recommendation (LaRec)
- OxygenREC-v2: Internalizing Discrimination into Generative Recommendation (OxygenREC-v2)
- EGR: Embedding-Native Generative Retrieval with a Shared LLM (EGR)
- Grevo: A Unified Generative Recommendation Framework with Evolutionary Item Indexing (Grevo)
- VaLiDRec: Variable-Length LLM-Aligned Semantic IDs for Generative Recommendation (VaLiDRec)
- TopoGR: Revealing and Preserving Latent Structure of Semantic ID in Generative Recommendation (TopoGR)
- The Case Against Generation for Retrieval: Discriminative Language Models as Effective Retrievers (Discriminative Retrieval)
- Multi-Decoder OneRec: Controllable Generative Retrieval for Multi-Objective Industrial Recommendation (Multi-Decoder OneRec)
- WhisperRec: Latent Reasoning for Efficient Foundation Recommendation Models (WhisperRec)
- PSG: Pair-Space Generation for Efficient Generative Reranking (PSG)
- DIRECTOR: Dynamic Index-based Recommendation with Transport-Optimized Retrieval (DIRECTOR)
- Feedback-Grounded Policy Discovery / Understanding-Action Gap -- Tianjin U / Kuaishou / HKUST(GZ)
- LoopMemGR / Closed-Loop Experience Memory -- Alibaba
- Restoring Collaborative Signals via Personalized NL -- JD.com / McGill
- HiLaR / Hierarchical Latent Reasoning -- XJTLU / Xiaohongshu / PKU / BJTU
- SPARC / Sequence-aware Progressive Attribute Routing -- Alibaba
- RGD / Reward Guided Decoding -- Kuaishou / CAS IIE
- LGRID / Generative Disentanglement for SID -- Kuaishou
- Intent-Driven SID Generation for News -- Tencent (ACL 2026)
- SID-MLP / Efficient Distilled GenRec -- UCSD / Snap
- TwiSTAR / Adaptive Reasoning -- Tsinghua
- IMFuse / Multi-Layer Fusion -- Zhejiang U
- Dual-purpose Semantic IDs / Dual-purpose SID -- YouTube / Google (RecSys 2026)
- UGR / Uncertainty-aware GenRec -- USTC (KDD 2026)
- RAGR / Review-Augmented GenRec -- Dalian / CityU / Huawei (TOIS 2026)
- PauseRec / Implicit Reasoning -- UVA / Snap
- Gryphon / Item-Level Scoring -- Yandex
- SnapLGR / LLM-Based GR -- Snap Inc.
- Think2Go / Generative POI Rec -- Dalian UT / KDD 2026 Oral
- EvoReason / Self-Evolving Latent Reasoning -- Kuaishou / Shenzhen U
- HRPO / Hierarchical Residual Policy Optimization -- CityU / Kuaishou / KDD 2026
- GRACE / Generative Recommender Acceleration Engine -- Meta
- OMEGA / Collaborative Memory Augmentation -- Renmin / ByteDance / KDD 2026
- LIME-Rec / Auditing Semantic Gains -- Hunan U
- SmartGR / Hierarchy-Aware KD for GR -- Zhejiang U
- UniR² / Unifying Genrec Recall + Ranking -- Kuaishou / CAS IIE
- DEGR / Dual Exploration Generative Re-Ranking -- JD.com / KDD 2026
- SIDReasoner / Reasoning over SIDs -- NUS / USTC / Tencent / KDD 2026
- CARD / Non-Uniform Quantization Visual SID -- UESTC / SWUFE / SIGIR 2026
- DIGER / Differentiable Semantic ID -- U Glasgow / Shandong / Amazon / SIGIR 2026
- S2GR / Stepwise Semantic-Guided Reasoning -- Kuaishou / KDD 2026
- Gryphon-v2 / Generate-and-Rank with Rollout Distillation -- Yandex
- UniGD / Unified Generative-Discriminative Framework -- Kuaishou
- PinRec / Unified Generative Retrieval for Pinterest -- Pinterest (KDD 2026)
- SA2CRQ / Adaptive Semantic Quantization -- JD.com / HIT / PKU / CAS IIE (SIGIR 2026)
- OneLive / Dynamically Unified Generative Live-Streaming -- Kuaishou
- DualGR / Long+Short Interest GR -- USTC / Kuaishou (WWW 2026)
- GRC / Generation-Reflection-Correction -- Alibaba / Wuhan U (KDD 2026)
- SID Staleness / Mitigating Collaborative SID Staleness -- ITMO / VK (SIGIR 2026)
- MDGR / Masked Diffusion GR -- Alibaba International
- MaskGR / Masked Diffusion GR -- Snap Inc.
- Progressive FM Post-Training -- Webtoon (RecSys 2026)
- HD-Rec / Generative Cross-Domain Rec -- CityU / Kuaishou
- SID Understanding / Item-Supported Decoding -- UIUC
- TM20K / 20K Sequence Modeling -- ByteDance
- Preserving Item Semantics for Free / Centroid SID Init -- Snap Inc. / UMich
- PushDualGen / LLM SID Push Rec -- Kuaishou
- Octen-WebGR: Scaling Generative Retrieval to 200 Million Web Pages (Octen-WebGR) — Octen, arXiv 2610.35256
- SLIDE: Search-to-List Item Distillation for Single-Rollout Generative Retrieval (SLIDE) — Alibaba (Taobao & Tmall Group), arXiv 2610.34764
- MetaStrategy / Generative LLM Ranking Strategy -- Alibaba (Taobao)
- TSPORec / Token Selection SeqRec -- ZJU / ByteDance
- IntHQ / Multi-Task Generative Rec -- Amap / Alibaba
- InforID / Adaptive SID Capacity Allocation -- UCAS / CASIA
- HCGRec / Hint-Conditioned GenRec -- SJTU / Huawei Noah's Ark Lab (CIKM 2026)
- Token-Level Credit Assignment / Generative Document Retrieval -- Shandong U
- DrIG / Dual-role Identifiers Multimodal Generative Retrieval -- U Tsukuba
- FlashTrie / GPU-Accelerated Constrained Beam Search -- Microsoft / Nvidia
- TGR / Tencent Generative Recommendation — Unified Generation and Reasoning (TGR)
- hLLM / Single Pass Decoding for Generative Reranking -- Meta
- WIDE / Wildcard Inference with Dynamic Expansion for Cross-Modal Generative Retrieval -- Jilin University
- TAAL / Mitigating Early Beam Pruning via Temporal Autoregressive Alignment -- Harbin Institute of Technology
- OneLA / Scaling Linear-Attention Decoding to Large Beams -- HKU / Kuaishou
- UniPolicy: Unified Objective-Specific Policies for Generative Search Advertising (UniPolicy) — Meituan

- MuSeR: Scalable Long-sequence Recommendation with Multi-interest Modeling (MuSeR) — Baidu / CityU HK / CUHK (hierarchical beam-search retrieval)

- Beyond the Beam: Constructive Repair and Candidate Completion for Generative Recommendation (Beyond the Beam) — Beijing Institute of Technology

- FLASH: Rethinking Semantic ID Construction for Generative Recommendation (FLASH) — U Illinois Chicago / NeurIPS 2026 (SimHash + parallel decoding)

- Beyond Semantic IDs: Finite-Beam Reachability and Continuous-Query Generation in Generative Recommendation (Beyond Semantic IDs) -- Yu Sun et al. (affiliation undisclosed on arXiv); arXiv 2610.12977 (continuous-query paradigms remove the SID finite-beam reachability constraint)

- Personalized LLM Recommendation with Semantic IDs: Autoregressive Beam Search vs. Multi-Token Prediction (Netflix SID Study) — Netflix, NeurIPS 2026 PALM Workshop
- Computed, not Memorized: Bit-Factorized Identifiers for Efficient Generative Retrieval (Bit-Factorized) — Leiden University / Radboud University
- Generative Recommenders Forget the Long Tail: Restoring Memorization in Retrieval and Ranking (CAPE) — University of Science and Technology of China & Ant Group, arXiv 2610.29298
- ReGen: Controllable Generative Recommendation via Guided Token Refinement (ReGen) — Xi'an Jiaotong-Liverpool University / University of Liverpool / The Hong Kong Polytechnic University, arXiv 2610.28642
- Separating Thinking from Spelling for Efficient Generative Recommendation (Deco) — Skolkovo Institute of Science and Technology / AIRI / HSE University, arXiv 2610.32980
- From Item Scores to Semantic Tokens: Test-Time Collaborative Adaptation for Generative Recommendation (TCBSA) — Tencent, arXiv 2610.32098

- PailitaoMMSearch2.0: Scaling Generative Retrieval to Unified End-to-End Multimodal Search (PailitaoMMSearch2.0) — Alibaba (Taobao), arXiv 2610.36958

- PFA: Attention Can Be Progressively Focused in Long-Sequence Generative Recommendation (PFA) — Zhejiang University / Alibaba Group, arXiv 2610.39273
- BEAR: Towards Beam-Search-Aware Optimization for Recommendation with Large Language Models (BEAR) — Zhejiang University / The Chinese University of Hong Kong, Shenzhen / Hangzhou City University, arXiv 2601.22925
- ZeroGR: Filtering-First Constrained Decoding for Generative Recommendation (ZeroGR) — The University of Hong Kong / Kuaishou / Peking University, arXiv 2611.04715
- Where Beam Search Loses Top-Ranked Items: First-Step Coverage in Generative Recommendation — Ant Group, arXiv 2611.01072
- Search-Aware On-Policy Self-Distillation with Sibling Alignment for Generative Recommendation (SA-OPSD) — Kuaishou Technology / University of Amsterdam / HUST, arXiv 2611.01568
- RoutingTrie: Metadata Routing for Constrained Generative Retrieval (RoutingTrie) — Shopify, arXiv 2611.11016
- LEGIT: Live Eligibility Gating over Identifier Tries for Constrained Decoding of Heterogeneous Pages (LEGIT) — Uber Technologies, Inc., arXiv 2611.10357
- FAIDER: Fairness-Aware Item-Level Decoding for Large Language Model Recommenders (FAIDER) — UIUC, arXiv 2611.10285 — item-level constrained decoding with conformal fairness calibration
- ReSID: Rethinking Long-Tail Retrieval in Generative Recommendation through Item Reachability (ReSID) — Alibaba International / Nankai University, arXiv 2611.16404 [opensource; popularity-debiased beam search + partial SID matching]
- From Tokens to Behaviors: Rethinking Generative Recommendation for User Trajectory Prediction (TraGR) — Tongji University / CUHK / Kuaishou, arXiv 2611.16159 (parallel behaviour-level SID decoding replaces serial token decoding)
- TriGen: A Generative Paradigm for Trigger-Induced Recommendation (TriGen) — Alibaba International, arXiv 2611.16395 (position-specific trigger guidance at every SID decoding level)
- MIDA: Multi-Interest Decoding with Adaptive Aggregation for Session-based Recommendation (MIDA) — University of Technology Sydney, arXiv 2610.34192 (encoder-agnostic decoder-side interest clustering replaces recency-biased last-item decoding)
- RecMem: Recurrent Memory Compression for Long-Sequence Generative Recommendation (RecMem) — Shanghai Jiao Tong University / Taobao & Tmall Group of Alibaba, arXiv 2611.17921 (16 fixed memory slots + 216-token decoder context replace long-history decoding)
- Keep it Simple! A Multiple-Choice Task can Benefit Generative Recommendation (KiS) — National Taiwan University / Coupang, arXiv 2611.19320 (multiple-choice auxiliary task injects BPR-style negative/relative-ranking signals into SID generation)
- CARE: Contrastive-Anchored Residual Encoding with Listwise Reconstruction for Retrieval-Oriented Semantic IDs (CARE-SID) — Tencent, arXiv 2611.20721 (query-document contrastive alignment + listwise reconstruction distillation make SID tokenizers retrieval-aware)
- TokenFormer V2: Breaking the Resolution-Complexity Dilemma in Unified Recommendation (TokenFormer V2) — Tencent, arXiv 2611.19074 (full-resolution local-global token layout preserves every behaviour token under strict serving budgets)
- Cluster-Guided Decoding with Trust-Region Constraints for Personalized Recommendation (CG2R) — Amazon, arXiv 2611.22163
- Efficient Wide-Beam Generative Retrieval with Model-Native Trie Decoding and Shared-Context Attention (Trie-Head) — LinkedIn, arXiv 2611.22309
- IntentGR: Enhancing Intent for End-to-End Personalized Generative Retrieval in Search (IntentGR) — Zhejiang University / Alibaba International, WSDM 2027 Findings, arXiv 2611.22788
- Optimize the Cob, Then the Kernel: Optimizing Beam Search for Generative Recommendation Inference (Cob/Kernel) — Huawei Technologies Co., Ltd., arXiv 2611.23339 (Tree Attention beam concatenation + vocabulary-constrained decoding on Ascend NPUs)
- CONCORD-Rec: Catalog-Conditioned Modality Utility for Semantic-ID Diffusion Recommendation (CONCORD-Rec) — Tencent / UCAS / BUPT, arXiv 2611.23710 (reliability-gated discrete SID diffusion over exact feasible catalog support)
- LQ-Rec: Late Quantization for Sequential Recommendation (LQ-Rec) — Toyota Motor North America / UC San Diego, ICDM 2026, arXiv 2611.25256 (output-side residual quantization removes O(bM) beam-search encoder passes; anytime SID-length compression)
- CACO: Coverage-Aware Coordinated Optimization for Continuous Generative Retrieval (CACO) — Hunan University, arXiv 2611.25738 (coordinated flow-matching / diffusion query generation for complementary parallel ANN coverage)
- Speculative Decoding for Semantic-ID-Based Generative Recommendations (SIDECAR) — Etsy Inc., arXiv 2611.32855 (tree-attention draft scoring with certified exact top-K and branch-and-bound fallback)
- Learning Generative Ranking Policies for Whole-Page Optimization — Meta Platforms, Inc., arXiv 2611.25527 (whole-page policy improvement generator beats prefix-score beam search at every tested width)
- MaLaCo: Masked Latent Completion for Efficient Generative Recommendation (MaLaCo) — Walmart Global Tech, arXiv 2612.17464 (single bidirectional history completion then trie-constrained SID generation in a small head; 24.9x cheaper at beam 50)
- Factorizing Sequences for Generative Recommendation (PAIR) — University of California, San Diego, arXiv 2612.17611 (symmetric co-occurrence shapes SID prefixes, directed transition counts re-rank beam survivors)
- Challenges and Solutions: Scaling LLM-Native Generative Retrieval to Large-scale In-Feed Recommendations — Meta, WSDM 2027, arXiv 2612.27628 (one rationale conditions the entire beam and collapses diversity; reasoning moved to foundation training)
- ReqSteer: Say What You Want, Skip What You Don't: Steering Generative Recommenders via Decoupled Reading and Descendant Look-Ahead — City University of Hong Kong / Shenzhen Technology University / HK Polytechnic University, arXiv 2612.29876 (cumulative descendant look-ahead over the finite SID catalog trie before beam pruning)

### RL / Reinforcement Learning
- GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User Retention in Short-Video Recommendation (GR-MARC) — Harbin Institute of Technology, Shenzhen, arXiv 2612.41843 (delayed multi-attribution reward model + group χ²-DRO + GRPO session-level calibration, +0.048% online retention)
- Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach (SIRIUS) — University of Science and Technology of China, ICML 2026, arXiv 2612.43339 (pseudo-negatives shrink the ε-insensitive region of DPO/SimPO pairwise updates) [opensource]
- Does Reinforcement-Learned Reasoning Make LLM Rerankers Generalise? A Reproducibility Study of Rank-R1 (Rank-R1 Repro) — Independent Researcher, United States, ECIR 2027, arXiv 2612.36112 (replicates GRPO vs SFT setwise rerankers on one 24 GB GPU and shows GRPO's generalization gain vanishes on new temporal/conversational benchmarks)
- Optimal Spend Perturbation for Campaign Budget Allocation (OSP) — NAVER Corporation, arXiv 2612.38547 (zero-sum random spend perturbations with convexly optimized variances balance exploration cost against marginal-return estimation error for drifting campaign curves)
- SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback (SARAF) — National University of Singapore / Singapore Management University, arXiv 2612.40880 (AI labeler preference dataset tunes LLM reasoning augmentation via DPO)
- Preference Optimization for LLM-Native Music Recommendation — Meta Platforms, arXiv 2612.34227 (DPO outperforms GRPO and SDPO from a shared SFT anchor under sparse reward, with rollout-diversity diagnosis)
- From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement in Generative Recommendation (S2T-PO) — City University of Hong Kong / Kuaishou Technology, KDD 2027, arXiv 2612.35210 (traces each SID token's contribution to long-term page value) [opensource]
- DG-HCA: Dual-Granularity Hierarchical Credit Assignment for Generative Recommendation (DG-HCA) — Harbin Institute of Technology, Shenzhen, ICLR 2027, arXiv 2612.34367 (ranking-driven reasoning credit plus target-path SID credit grounded in Constrained Beam Search feedback)
- GameHook: Hook First, Play Real: Balancing Personalization and Gameplay Fidelity in Game Video Advertising (GameHook) — USTC / Kuaishou Technology / NUS, arXiv 2612.23903 (two-stage SFT + RL with a reward model trained on 14M real-world user interaction records)
- How to Train Your Recommender: Ensuring Long-term Fairness (How to Train Your Recommender) — Deakin University, arXiv 2612.16045 (temporal category-aware fairness constraint inside RL-based recommenders) [opensource]
- One Model, Two Query Worlds: Unifying Keyword and Natural-Language Query Understanding at NetEase Cloud Music (OneModel) — NetEase Cloud Music / Zhengzhou University, arXiv 2612.16518 (field-isolated GRPO masks updates to expansion tokens with a core-parsing drift guardrail)
- Let the Weak Judge: Annotation-Free Process Rewards for Multimodal E-commerce Relevance (WISE-GRPO) — Shanghai Jiao Tong University / Xiaohongshu, arXiv 2612.16666 (weak-committee evidence-recoverability process reward with no step-level annotation)
- Fill in the Blanks: Efficient Cloze-Based User Profiling for Personalized Recommendation (ClozeRec) — Nanyang Technological University, AAAI 2027, arXiv 2612.16498 (GRPO over cloze-template masks with tree-attention rollout, ~160x cheaper)
- LTV-GPT: A Generative Framework for Any-Horizon Customer Lifetime Value Prediction (LTV-GPT) — MBZUAI / Taobao & Tmall Group, WSDM 2027, arXiv 2612.11153 (distribution-aware RL on generated value trajectories with zero/amount decoupled reward)
- DecisionRank: On-Policy Distillation for Decision-Model Rerankers (DecisionRank) — Meta / Purdue University, arXiv 2610.42128 (item-space on-policy distillation from a generative teacher into first-token decision scores)
- Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching (Job-Person SLM) — 51job, Inc., arXiv 2612.04106 (SFT cold start followed by GSPO RL with reward-verifiability analysis)
- CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users (CURE) — SK Telecom / KAIST, NeurIPS 2026, arXiv 2612.04785 (user-level joint normalization anchors noisy cross-domain rewards to in-domain GRPO signals) [opensource]
- RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval (RLEF) — Meta Platforms, Inc. / University of Virginia, WSDM 2027 Findings, arXiv 2612.03359 (rank-based reward scored against the frozen serving index)
- Improving Sequential Recommendation through Reinforced Serendipitous Guidance from LLMs (RESELL) — Shandong University / Kuaishou, WSDM 2027, arXiv 2612.03849 (GRPO aligns distilled serendipitous intents with retrieval utility, LLM-free serving) [opensource]
- REI: Learning Ideation from Repository Evolution (REI) — Alibaba Group, arXiv 2611.33183 (SPOD method-family debiasing in GRPO-style ideation)
- CC-Gittins: Cost-Efficient Pareto Recommendation for LLM Agentic Workflows (CC-Gittins) — Columbia University / Microsoft, NeurIPS 2026 RAAAI (multi-objective cost-coupled bandit)
- PEARL: Prediction Error-Adaptive Regularized Learning for Selective Forgetting under Partial Preference Drift (PEARL) — AWS, arXiv 2611.05842 (prediction-error-adaptive neural contextual bandit reverses confidence only along drifted feature directions)
- G-CAST: Governed Continual Self-Training for E-Commerce Agents under Evolving Demands (G-CAST) — Alibaba Group, arXiv 2611.17814 (reward-routed self-training + governed reward evolution, deployed on 1688 Yuancai)
- ShopMind: A Mental World Model for Personalized and Realistic E-commerce User Simulation (ShopMind) — Peking University / Alibaba Group, arXiv 2611.11897 [opensource; Behavior Critic reward model + short-horizon rollouts]
- VARG: Value-Aware and Ranking-Aligned Generative Retrieval for Dynamic E-commerce Search (VARG) — Taobao & Tmall / USTC (Prefix-GRPO)
- Generate to Explore, Select to Exploit: Aligning LLM-based Headline Generation with Personalized Recommendation (GESE) — Baidu (GSPO)
- Safety as a Constraint: Fine-Tuning a LLM Recommender to Explain Itself — Netflix / UPenn (constrained GRPO)
- TATK: Triple-Aware Top-K Learning with Knowledge-Grounded Verification for LLM-based Sequential Recommendation (TATK) — ECUST / SIAT CAS (EMNLP 2026)
- EAGER: Enrich-and-Align Generative Query Recommendation from Clicked Items in E-commerce Search (EAGER) — Alibaba International
- Ask to Be Sure / Entropy-Reduction Reward for Multi-Turn LLM Rec — Amazon (CIKM 2026)
- ConnectionMind / Social Graph LLM Rec — Meta / MSU
- Efficient and Robust Online Learning to Rank in Decentralized Systems (RankGuard)
- Beyond Static Best-of-N: Bayesian List-wise Alignment for LLM-based Recommendation (BLADE)
- Bridging Passive and Active: Enhancing Conversation Starter Recommendation via Active Expression Modeling (PA-Bridge)
- Bringing Reasoning to Generative Recommendation Through the Lens of Cascaded Ranking (CARE)
- Adaptive Loss Balancing for Noise-Robust GRPO in Generative Recommendation (AdaGRPO)
- Causal Direct Preference Optimization for Distributionally Robust Generative Recommendation (CausalDPO)
- Diffusion-GR2: Diffusion Generative Reasoning Re-ranker (Diffusion-GR2)
- Don't Let Bandit Feedback Pull Continual LLM-Recommender Updates Off Target (ABPO)
- DynamicPO: Dynamic Preference Optimization for Recommendation
- Factorized Latent Reasoning for LLM-based Recommendation (FLR)
- Fairness Attacks on Recommender Systems
- Federated Variational Preference Alignment with Gumbel-Softmax Prior for Personalized User Preferences (FedVPA-GP)
- Affective Music Recommendation: A Rollout-Based World Model for Offline Preference Optimization (AMRS)
- Effective Reinforcement Learning for Agentic Search by Recycling Zero-Variance Queries During Training
- Generative Large-Scale Pre-trained Models for Automated Ad Bidding Optimization (GRAD)
- Generative Reasoning Re-ranker (GR2)
- Graph-GRPO: Dependency-Aware Credit Assignment for Generative E-commerce Search Relevance
- Harmonizing Semantic and Collaborative in LLMs: Reasoning-based Embedding Generator for Sequential Recommendation (ReaEmb)
- Taiji: Pareto Optimal Policy Optimization with Semantics-IDs Trade-off for Industrial LLM-Enhanced Recommendation (Taiji)
- MiniOneRec
- Mixture-of-Experts Knowledge Graph Retrieval-Augmented Generation for Multi-Agent LLM-based Recommendation (MixRAGRec)
- MuChator: Enabling Active Music Discovery via Conversational Music LLMs in Douyin Music
- Mult-DPO: Multinomial Direct Preference Optimization for Recommender Systems
- Unified Value Alignment for Generative Recommendation in Industrial Advertising (UniVA)
- Self-Distilled Reinforcement Learning for Co-Evolving Agentic Recommender Systems (CoARS)
- UniNote: A Unified Embedding Model for Multimodal Representation and Ranking
- Objective Shaping with Hard Negatives
- Once Generated, Ranked / End-to-End Generative Slate Recommendation (OGR) — Kuaishou
- OneMall
- OneBar: An End-to-End Content-Grounded Generative Query Recommendation Framework for E-Commerce Video Feeds (OneBar)
- OneRec-Think
- OneRec-V2
- OpenOneRec
- ProMax: Exploring the Potential of LLM-derived Profiles
- Rank-GRPO
- Reasoning over Semantic IDs Enhances Generative Recommendation (SIDReasoner)
- Rec-R1
- ReCast
- ReRec: Reasoning-Augmented LLM-based Recommendation Assistant
- RPORec: Reinforced Preference Optimization for Reasoning-Augmented Recommendations
- RSIR: Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control (RSIR)
- SCOReD: Student-Aware CoT Optimization for Recommendation Distillation (SCOReD)
- SAGER: Self-Evolving User Policy Skills for Recommendation Agent
- SAPO: Step-Aligned Policy Optimization for Reasoning-Based Generative Recommendation
- Expressiveness Limits of Autoregressive Semantic ID Generation in Generative Recommendation (Latte)
- Planning over Matrix-Factorization MDPs for Candidate Generation (MF-MDP Planning)
- ProRL: Effective Reinforcement Learning for Proactive Recommendation via Rectified Policy Gradient Estimation (ProRL)
- Long-Term Optimization for Large-Scale Generative Retrieval with Off-Policy REINFORCE
- LBR: Towards Mitigating Length Bias in Large Language Models for Recommendation (LBR)
- DeGRe: Dense-supervised Generative Reranking for Recommendation (DeGRe)
- PauseRec: Implicit Reasoning for LLM-based Generative Recommendation (PauseRec)
- OneReason Technical Report (OneReason)
- AgentX: Towards Agent-Driven Self-Iteration of Industrial Recommender Systems (AgentX)
- Recommendation as Generation: Unifying Personalized Video Generation and Recommendation at Industrial Scale (RaG)
- GenRec: A Preference-Oriented Generative Framework for Large-Scale Recommendation (GenRec)
- LASAR: Latent Adaptive Semantic Aligned Reasoning for Generative Recommendation (LASAR)
- ManCAR: Manifold-Constrained Latent Reasoning with Adaptive Test-Time Computation for Sequential Recommendation (ManCAR)
- RankGR: Rank-Enhanced Generative Retrieval with Listwise Direct Preference Optimization in Recommendation (RankGR)
- OneBar: An End-to-End Content-Grounded Generative Query Recommendation Framework for E-Commerce Video Feeds (OneBar)
- RECAP: Feedback-Driven Streaming Semantic User Profiles for Short-Video Recommendation (RECAP)
- Long-History User Transformers for Real-Time Ad Ranking
- DLMRec: Diffusion Language Model for Recommendation (DLMRec)
- DREAM: Dynamic Refinement of Early Assignment Mappings (DREAM)
- SimGR: Escaping the Pitfalls of Generative Decoding in LLM-based Recommendation (SimGR)
- SSR-GRPO / Supervised Retrieval-GRPO with Semantic IDs -- Alibaba
- Think-to-Personalize / Reasoning + GRPO Personalized Dense Retrieval -- USTC / Meituan (CIKM 2026)
- STEPS / Self-Triggered Agentic Push -- ByteDance / PKU
- LaRec: Unleashing LLM-based Latent Reasoning for Generative Recommendation (LaRec)
- OxygenREC-v2: Internalizing Discrimination into Generative Recommendation (OxygenREC-v2)
- RecoReward: Recommender-Guided Multimodal Description Generation for Recommendation (RecoReward)
- Multi-Decoder OneRec: Controllable Generative Retrieval for Multi-Objective Industrial Recommendation (Multi-Decoder OneRec)
- WhisperRec: Latent Reasoning for Efficient Foundation Recommendation Models (WhisperRec)
- PSG: Pair-Space Generation for Efficient Generative Reranking (PSG)
- DIRECTOR: Dynamic Index-based Recommendation with Transport-Optimized Retrieval (DIRECTOR)
- Feedback-Grounded Policy Discovery / Understanding-Action Gap -- Tianjin U / Kuaishou / HKUST(GZ)
- HiLaR / Hierarchical Latent Reasoning -- XJTLU / Xiaohongshu / PKU / BJTU
- RGD / Reward Guided Decoding -- Kuaishou / CAS IIE
- TwiSTAR / Adaptive Reasoning -- Tsinghua
- UGR / Uncertainty-aware GenRec -- USTC (KDD 2026)
- UniR² / Unifying Genrec Recall + Ranking -- Kuaishou / CAS IIE
- PauseRec / Implicit Reasoning -- UVA / Snap
- Think2Go / Generative POI Rec -- Dalian UT / KDD 2026 Oral
- EvoReason / Self-Evolving Latent Reasoning -- Kuaishou / Shenzhen U
- GALA / Generative Aligned Multimodal -- Alibaba (ICDE 2026)
- RecHarness / Bandit Agentic Harness -- Kuaishou
- HRPO / Hierarchical Residual Policy Optimization -- CityU / Kuaishou / KDD 2026
- Exp-RSFT / Exponential Reward-Weighted Fine-Tuning -- Netflix
- DEGR / Dual Exploration Generative Re-Ranking -- JD.com / KDD 2026
- SIDReasoner / Reasoning over SIDs -- NUS / USTC / Tencent / KDD 2026
- S2GR / Stepwise Semantic-Guided Reasoning -- Kuaishou / KDD 2026
- Gryphon-v2 / Rollout Distillation GenRec -- Yandex
- UniGD / CAGE Gradient Coordination -- Kuaishou
- PinRec / Outcome-Conditioned Generation -- Pinterest (KDD 2026)
- OneLive / Multi-Objective Policy Optimization -- Kuaishou
- DualGR / Long+Short Interest GR -- USTC / Kuaishou (WWW 2026)
- GRC / Generation-Reflection-Correction GRPO -- Alibaba / Wuhan U (KDD 2026)
- Progressive FM Post-Training / Three-Phase RL Alignment -- Webtoon (RecSys 2026)
- MetaStrategy / Generative LLM Ranking Strategy -- Alibaba (Taobao)
- TSPORec / Token Selection SeqRec -- ZJU / ByteDance
- PushDualGen / LLM SID Push Rec -- Kuaishou
- HCGRec / Hint-Conditioned GenRec -- SJTU / Huawei Noah's Ark Lab (CIKM 2026)
- Token-Level Credit Assignment / Generative Document Retrieval -- Shandong U
- Gwhere / Generative Next-POI with EAKTO RL -- Amap / Alibaba
- TAGR / Temporally Adaptive Generative Recommendation (IOPO) -- Kuaishou / Tsinghua
- RecGPT-Mobile-V2 / On-Device Query Prediction with Reasoning-Cost RL -- Alibaba (Taobao)
- DCEO / Direct Causal Effect Optimization (actor-critic) for Long-Term User Value -- Alibaba (Taobao & Tmall)
- Astar / Self-Evolving Industrial AI Evolution-Direction Proposal (mid-training + SFT + RL) -- Alibaba (Lazada) / Zhejiang University
- DASO / Difficulty-Aware Semantic-ID Optimization (GRPO rollout-allocation) -- Meta / Penn State — [Also published on 2026-09-23]
- CoGR / It Takes Two to Match: Co-Evolving Generative Retriever with Reinforcement Learning -- UNC Chapel Hill / Apple
- WMG-RL / World Model-Guided Reinforcement Learning via Counterfactual User Engagement Simulation -- CUHK / ByteDance / Zhejiang University
- DMRL / Document-Mediated Reinforcement Learning for Skill Optimization in Advertising Recommendation -- SJTU / Kuaishou
- MemRetriever / Learning to Search, Reflect, and Retrieve from Long-Term Memory (GRPO) -- MemTensor
- Evo-Rec / 3-stage SID-alignment to Best-of-N SFT to ranking-aware GRPO -- Emory U / Microsoft / Cornell
- UniPolicy / Objective-Specific Multi-Policy Alignment with Multi-Policy Beam Search -- Meituan
- Personalized and Trust-Aware Health Recommendation Policies for a Construction Workplace (Trust-Aware Health Rec) — University of Illinois Urbana-Champaign (model-free RL)

- GRP / Snap's Generative Recommendation Paradigm - mGRPO reward-guided post-training, progressive E2E deployment (GRP) - Snap Inc.
- ReMem / Multi-memory GRPO for Long-Context Recommendation Agents (ReMem) - Hong Kong Polytechnic University / NTU
- KUAISHOU Explorer LLM-Rec Challenge 2026: Reasoning Generative Recommendation (OneRec-V2 / OneReason) — Kuaishou (SIGIR 2026 challenge; OneReason uses advanced RL to make CoT reasoning beneficial) — [arxiv](https://arxiv.org/abs/2609.39828)
- SPRINT: Single-Step Generative Recommendation via Average Probability Velocity (SPRINT) — University of Technology Sydney (single-pass SID generation)
- ReliGRec: Reliability-Oriented LLM-Based Generative Recommendation via User-Risk-Aware Prompt Routing (ReliGRec) — Central South University / Beihang / South China Univ. of Tech.

- Reinforcement Learning with Conformal Action Sets: An Application to Sequential Recommendation (RLCP) — University of Pennsylvania, arXiv 2610.08743

- DiffuReason: Bridging Latent Reasoning and Generative Refinement for Sequential Recommendation (DiffuReason) — Tencent (Think-then-Diffuse + GRPO), arXiv 2602.09744

- Personal-Agent Mediated Recommendation with Cross-Platform User History (MediateRec) — UC San Diego / Meta (PAMO policy-optimization mediation) — arXiv 2610.07588

- From Valid to Useful: Post-Verification Acquisition for Recursive Self-Improving Recommendation (DA-RSIR) -- Meta; arXiv 2610.04302 (BALD / MC-dropout post-verification acquisition for recursive self-improving rec)

- MLLMRec-R1: Incentivizing Reasoning Capability in LLMs for Multimodal Sequential Recommendation (MLLMRec-R1) — Hefei University of Technology (GRPO)
- SafeCRS: Personalized Safety Alignment for LLM-Based Conversational Recommender Systems (SafeCRS) — UIC / UIUC / Amazon, Safe-GDPO, KDD 2026
- RAR: Retrieval Augmented Conversational Recommendation with Reinforcement Learning (RAR) — UIUC / Google DeepMind / UC San Diego
- WeGR: Unified Generative Retrieval for Industrial Search Systems in WeChat (WeGR) — Tencent (WeChat), DHPO
- Personalized LLM Recommendation with Semantic IDs: Autoregressive Beam Search vs. Multi-Token Prediction (Netflix SID Study) — Netflix (RL post-training)

- Many Right Answers, One Training Example / Removing Responder Noise from GRPO for LLM Recommenders (ReMaRk) — Nanyang Technological University
- SemPOI-RL: Aligning LLM Semantic Reasoning for Interpretable Out-of-Town POI Sequential Generation (SemPOI-RL) — Beihang University
- Reasoning Reranking with Semantic IDs as the Sole Item Representation (ReRankID) — Google / University of Toronto, arXiv 2610.22797
- RPSD: Retrieval-Privileged On-Policy Self-Distillation with Optimal Transport (RPSD) — Nagoya University / Shenzhen University / Sichuan Agricultural University / Guangdong Laboratory of AI and Digital Economy / Tongji University, arXiv 2610.37281
- IB-GRPO: Aligning LLM-based Learning Path Recommendation with Educational Objectives via Indicator-Based Group Relative Policy Optimization (IB-GRPO) — East China Normal University, arXiv 2601.14686
- Unified Generative Ranking for Heterogeneous E-commerce Recommendation (UGR-Hetero) — Alibaba Group, arXiv 2610.39426 (permutation preference optimization + candidate-aware autoregressive decoding)
- R2QRec: Learning Recommendation Queries from Retrieval Feedback — Kuaishou Technology / Hong Kong Baptist University, arXiv 2610.39984 (GRPO + RRF + LoRA)

- ReuseGR: Offline-Online Decoupled Generative Retrieval via Adaptive Prefix Reuse (ReuseGR) — Xidian University / Alibaba International, WWW 2027
- OneTrans-GSR: A Generative Slate Ranking Paradigm Unifying Reranking and Mix-Ranking with One Autoregressive Transformer (OneTrans-GSR) — ByteDance, arXiv 2611.04720

- What Gets Hacked in a Collaborative Reward for LLM Recommenders: The Part That Does Not Depend on the User (LLM4Rec-CF-Bias) — UC San Diego, arXiv 2611.07588 [opensource]
- Generative Search and Recommendation at Shopify (SID-LLM) — Shopify, arXiv 2611.08804 [RL improves judged search relevance]
- TS-GEAR: Taobao Shangou GEnerative Ad Retrieval (TS-GEAR) — Alibaba Group, arXiv 2611.12180 [GMPO / GRPO]
- RedMall: Generative Recommendation for Large-Scale E-commerce (RedMall) — Xiaohongshu / Tongji University, arXiv 2611.08519 (GRPO + auxiliary LambdaRank for list-wise generative ranking)
- CascadeRec: Deployed Adaptive LLM Compute Allocation for Multi-Tenant Content Recommendation (CascadeRec) — Workday AI Research, arXiv 2611.08566 [opensource; segment-gated inference routing]
- Learning to Adjudicate: Verifier-Guided Multi-Agent Reasoning for E-Commerce Relevance (CADRE) — Tsinghua University / Alibaba International, arXiv 2611.02758 (multi-turn GRPO + successful-experience replay)
- MILES-Rec: Uncovering Implicit Intents from Mobility Behaviors for Cross-Domain POI Recommendation (MILES-Rec) — AMAP / Alibaba Group, arXiv 2610.41319 (intent-aligned GRPO + two-level credit assignment)
- SimRec: Learning to Search, Ask, and Recommend from Simulated Interaction (SimRec) — Zhejiang University / Tsinghua University / Hikvision, arXiv 2611.15426 [opensource; GRPO over the full tool-use trajectory]
- ReAlign: Reward-Guided Preference Alignment for Generative Re-Ranking (ReAlign) — Intuit Credit Karma, arXiv 2611.15445 (reward-guided post-training of a candidate-aware autoregressive generator)
- KuaiRecV2: Benchmarking Large-Scale Continual Learning for Diversified and Multi-task Recommendation (KuaiRecV2) — USTC / Kuaishou, NeurIPS 2026, arXiv 2611.16795 (multi-task reward balancing rubric)
- Beyond Temporal Proximity: Explanatory World Models for Credit Assignment in Reinforcement Learning (EWM) — Spotify / University of Cambridge, arXiv 2610.13504 (explanation-based reward redistribution for long-horizon generative recommenders)
- Learning Complementary Agent Groups via Task Hypergraphs for Next-POI Recommendation with Missing Modalities (CATH) — Swinburne University of Technology, arXiv 2610.25801 (cost-aware policy optimization over LLM agent-group selection)
- Learning to Reason with Predictive Gains for Generative Recommendation (GainReason) — Renmin University of China / Alibaba International, arXiv 2611.21441 [opensource; sentence-level Predictive Gain rewards replace flat GRPO final-performance rewards]
- Exploration of Reinforcement Learning in Generative Recommendation Models (GBPO) — USTC / Kuaishou, arXiv 2611.19742 (gradient-bounded, sign-symmetric, confidence-weighted policy optimization for GR)
- Reflection Is Not Always Worth It: Budgeted Reflection Allocation for Recommendation Agents (BRAVE) — UBC / HK PolyU, WSDM 2027, arXiv 2611.19847 [opensource; budgeted LLM reflection allocation from recommender-side uncertainty]
- More Than a Score: Reinforcement Learning with Verbalized Feedback for Generative Recommendation (VerRec) — Tencent Inc. / NUS / CUHK, arXiv 2611.22410
- Better Rankers, Worse Retrievers: The Hidden Cost of RL Post-Training in Generative Recommendation — HKUST / Trip.com Group, arXiv 2611.22838
- PGPO: Prototype-Guided Progressive Obfuscation for Privacy-Preserving LLM-Enhanced Recommendation (PGPO) — Zhejiang University, EMNLP 2026, arXiv 2611.23236 [opensource; GRPO with dissimilarity / structural-consistency / semantic-constraint rewards]
- MARS Technical Report (MARS-TR) — Taobao & Tmall Group / Alibaba, arXiv 2611.24006 (Confidence-aware SFT + FAPO + GRPO with Sandbox replay for per-user pipeline orchestration)
- Learning Generative Ranking Policies for Whole-Page Optimization — Meta Platforms, Inc., arXiv 2611.25527 (whole-page policy improvement with per-position complete-page targets; outperforms representative RL algorithms)
- Cost-Aware Agentic Feature Optimization System for Fleet-Scale Ranking Models — Meta, Inc., arXiv 2611.26531 (LLM Researcher agent tunes feature selection in 10-25 async trials under cost caps; launched with +0.20% online metric)
- IncVNM: An Interactive Recommender System with Incrementally Learned von Neumann-Morgenstern Utility — Xi'an Jiaotong University, arXiv 2611.01786 (entropy-regularized sampling policy trades exploitation of learned utility against preference exploration)
- OneQuery: Unified Sequence-to-Structure Generation for Multilingual E-commerce Query Understanding — Xiamen University / Alibaba Group, WSDM 2027 Findings, arXiv 2611.33653 (schema-constrained sequence-to-structure generation with multi-task RL alignment)

- MT-STAR: Spatio-Temporally Aware Generative Recommendation for Meituan's Local-Life Services (MT-STAR) — Meituan, arXiv 2611.36946 (beam-guided preference optimization under request-dependent spatiotemporal accessibility)
- HPD: Hierarchy-Preserving Masked Discrete Diffusion for Generative Recommendation (HPD) — Meta / University of Illinois Urbana-Champaign, arXiv 2611.37093 (catalog-constrained coarse-to-fine beam decoding)

- OEAR: Experience-Driven Online Learning for Agentic Recommender Systems (OEAR) — Griffith University / Chongqing University / The University of Queensland, arXiv 2611.36008 (on-policy distillation of reusable runtime experience into the agent backbone)
- Aligning Where It Matters: Critical-Branch Preference Optimization for LLM-based Generative Recommendation (CB-DPO) — Renmin University of China / Tencent PCG, arXiv 2612.01649 (DPO at the first divergent SID branch with a guaranteed critical-margin increase)
- KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory (KuaFu-Credit) — Tencent, arXiv 2612.01942 (per-turn GRPO credit via counterfactual memory differencing and penalty curriculum)
- Personalized Query Suggestion via Reinforcement Learning with a Production Search Engine in the Loop (QuerySuggestion-RL) — Emory University / Roblox Corporation, arXiv 2612.02013 (live search engine as RL environment with per-query and set-level coverage rewards)
- Learning Semantic and Co-engagement Aware Embedding for Item-to-Item Recommendation (Co-engagement MLLM I2I) — Meta Inc., KDD 2027, arXiv 2612.10396 (RL alignment of the base MLLM to real co-engagement patterns)
- COPE: Continual Personalization of LLMs under Sparse User Feedback via User Embeddings and Self-Evaluation (COPE) — USTC / Qwen Business Unit of Alibaba, arXiv 2609.26853 (self-evaluation proxy rewards for continual per-user optimization)
- Lost in the Expansion: Anchor-Guided Tuning for Expansion-Robust LLM Reranking (AGLET) — UESTC / EdUHK / Western Sydney University / A*STAR, AAAI 2027, arXiv 2612.18476 (LoRA-GRPO against a frozen shallow-pool anchor penalizes evidence displacement in listwise reranking)
- CHARMED: Coordinating Harnesses and Agentic Retrieval for Medication Recommendation (CHARMED) — UX Factory, Inc., arXiv 2612.17860 (GRPO post-training with fixed harness evidence lifts 1.7B agentic medication selector F1 from 0.4465 to 0.4931)

- Lim-PO: Replacing Reinforcement Learning with Fine-Tuning for Generative Recommendation (Lim-PO) — Fudan University, arXiv 2612.19841 (theorem that SFT reproduces GRPO/RLOO effects in no-thinking generative recommenders at lower cost)
- HabitSim: Habit-Aware LLMs for User Simulation in Short-Video Recommendation (HabitSim) — USTC / Renmin University of China / Kuaishou Technology, arXiv 2612.21573 (habit-stock surrogate reward optimized with GRPO over session-level watch-time trajectories)
- Cascade-Balanced Optimization: Learning to Interact with Rules for E-commerce Relevance Modeling (CBO) — Beihang University / Dewu, arXiv 2612.22992 (cascade-balanced GRPO over variable-depth rule-interaction trajectories)
- Trust-Aware Bandits: Trust-Aware Recommenders in Multi-Armed Bandits (Trust-Aware Bandits) — Stanford University / University of Maryland / Ben-Gurion University of the Negev, arXiv 2612.21285 (trust state prevents UCB/MOSS/Thompson trust collapse and linear regret)
- Neighborhood-Based Collaborative Filtering Bandits (CF Bandits) — University of Antwerp / Froomle, LNCS 16067, arXiv 2612.22584 (similarity-reweighted contextual bandit with a global prior for cold-start users)
- LLM2VM: Constrained Distillation of LLM Recommenders into Value Models — Meta, arXiv 2612.30726 (RankDAgger plus RL on user-feedback rewards, then guarded distillation into a microseconds-on-CPU value model)
See [Full keyword index](docs/by_keyword.md) for all other categories.

---

## By Affiliation

See [Papers by Affiliation](docs/by_affiliation.md).

