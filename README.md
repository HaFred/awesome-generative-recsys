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
        CC-Gittins -- Columbia University / Microsoft
        DynamicPO -- USTC
        CARE -- NUS / USTC
      Ranking & Reranking
        InvariRank -- RMIT
        DealRank -- Mixedbread / NII
        Yuanbao-Reranker -- Yuanbao Search, Tencent
        Agentic Waterfall -- 2012 Laboratories, Huawei
        Familiarity-Aware -- Tsinghua University
        AGLET -- UESTC / A*STAR
        FacetRec -- UCAS / XJTLU
    Representation Layer: Model Training & Optimization
      Frameworks & Benchmarks
        MiniOneRec -- USTC
        R2-SFT -- USTC / Kuaishou
        OpenOneRec -- Kuaishou
        RecRM-Bench -- Shenzhen U
        RPCBench -- Jilin University
        AlignGPR -- UESTC
        DivCDR -- Hong Kong Baptist University / Shenzhen University
        RecUQ -- UW-Madison / UCLA / Northwestern
        SimTrace -- Shopify / Columbia University
        Finding the Right Balance -- UQTR
        ReadRec -- University of Chinese Academy of Sciences
      Efficient Decoding
        STATIC -- Google
      Diffusion Generation
      Optimization & Scaling
        Tencent Advertising -- Tencent
        RecScale -- University of Illinois Chicago / Amazon
    Feature Layer: Item Representation & Tokenization
      Semantic ID & Tokenization
        Latte -- UCSD
        FORGE SID -- Zhejiang U / Alibaba
        TMGRec -- South China University of Technology
      Feature Quality & Safety
        CRAFT -- Beihang University
        CLiF-DyG -- Nanjing University of Aeronautics and Astronautics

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

### Papers December 15

*Tuesday, December 15, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read "Showing new listings for Tuesday, 15 December 2026" (cs.IR 35 new / 10 cross / 24 replacement; 1,558 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window was live and strongly on-topic. Twelve genuinely new, strictly on-topic recommendation papers cleared the 5-paper floor with NO fallback / `date_list`; all were verified absent from the 1,309-ID master dedup set (README + both docs indexes + monthly archives). WebSearch corroborated the gen-rec set; generic RAG, dense-retrieval, robotics and non-recommendation ranking work were excluded. **5 are open-source**: ReadRec / 2612.21451 (9/10, 40-file Apache-2.0 package with configs, checkpoints, docs and CI tests), CRAFT / 2612.20940 (8/10, 60-file MIT feature-selection repo with data scripts and a full baseline suite), FacetRec / 2612.19766 and TMGRec / 2612.21865 (both 7/10, complete train/eval packages without LICENSE — TMGRec's is an anonymous 4open.science release) and CLiF-DyG / 2612.22090 (5/10, anonymous 11-file utilities-and-eval release with no full training code), so By Opensource goes 307 -> 312; the advertised `StupidThree/TopoSID` repo is empty (0 files, stale push) and scores 0/10. The 30-leaf mindmap adds ReadRec, CRAFT, FacetRec, TMGRec and CLiF-DyG and drops the three tied-lowest 8/10 leaves (ADEPT, COPE, Intersectional Fairness / BIAS) plus two 9/10 Reasoning & RL leaves (BLADE, SPRINT), with all three layers surviving (Decision 11 / Representation 14 / Feature 5). Five replacement submissions — Cross-Domain Diagnosis / 2612.09812, LPR-Diff / 2612.10336, Co-engagement MLLM I2I / 2612.10396, LTV-GPT / 2612.11153 (bumped to `re-hit: 2`) and OneModel / 2612.16518 — got `[Also published on 2026-12-15]` side notes instead of duplicates. Housekeeping needs no archive move (cutoff Dec 5, README oldest Dec 5).*

1. **FacetRec: Composing Preference Facets for Sequential Recommendation (FacetRec)**
   * Affiliation: University of Chinese Academy of Sciences / Xi'an Jiaotong-Liverpool University — *(Zesheng Li, Chengchang Pan, Zhixuan Qi, Honggang Qi)*
   * Link: [arxiv.org/abs/2612.19766](https://arxiv.org/abs/2612.19766)
   * Venue: arXiv preprint, cs.IR (submitted 12 Dec 2026)
   * TL;DR: Instead of one scoring summary per user, FacetRec carries complementary preference facets through the final encoder layer and lets each candidate draw the facets that support it via log-sum-exp composition.
   * Key techniques:
     - Latest-context and history-mean queries allocate evidence competitively inside the last Transformer layer, forming multiple preference facets
     - Log-sum-exp composition scores each candidate from the facets that match it; next-item cross-entropy trains the whole model jointly
     - Adds only 132 stored parameters and cuts measured matrix/attention FLOPs by 15.18% on Beauty while lifting Hit@20 up to 17.93% and NDCG@20 up to 18.47%
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [github.com/LIZESHENG13/FacetRec](https://github.com/LIZESHENG13/FacetRec): 18-file installable `facetrec` package with encoder, model, data, train, evaluation, inference, ablations, controls and sensitivity modules plus a clear README; no LICENSE and no bundled data, otherwise reproducible.
     - **Novelty: 7/10** — competitive evidence allocation into discrete preference facets with log-sum-exp per-candidate readout is a distinct architecture from single-vector sequential scoring.
     - **Fairness: 0/10** — no bias, exposure or demographic analysis.
     - **Robustness: 7/10** — four datasets (Beauty, Toys, Sports, Yelp), component ablations, facet-count controls and FLOP/parameter accounting; still short-sequence academic benchmarks.
     - **Impact: 6/10** — consistent SOTA margins but no venue or deployed system stated.

2. **TopoSID: Topological Pairwise Alignment for Semantic ID in Generative Recommendation (TopoSID)**
   * Affiliation: Zhejiang University — *(Sirui Chen, Yi Xu, Hao Deng, Yuan Gao, Yu Zhang, Xiaoyi Zeng, Jinxin Hu, Can Wang, Jiawei Chen)*
   * Link: [arxiv.org/abs/2612.20909](https://arxiv.org/abs/2612.20909)
   * Venue: AAAI 2027; arXiv preprint, cs.IR/cs.LG (submitted 13 Dec 2026)
   * TL;DR: TopoSID injects multi-hop collaborative and attribute topology into Semantic IDs through a parameter-free similarity score, lifting an advertising platform's revenue 1.77% and GMV 4.64% at zero added inference latency.
   * Key techniques:
     - Builds an interaction graph and an attribute graph capturing collaborative and attribute-based item relationships
     - Defines a parameter-free multi-order topological similarity from multi-hop walk overlap, proven equivalent in expectation to GCN propagation without training a graph network
     - Uses that score as pairwise alignment objectives on SID codebook similarities, layered on RQ-VAE quantization
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — the advertised `StupidThree/TopoSID` repository is empty (0 files, last push June 2026); no public code available.
     - **Novelty: 8/10** — a parameter-free topological score provably equivalent to GCN propagation, used as pairwise SID alignment rather than pointwise reconstruction, is a genuinely new quantization objective.
     - **Fairness: 0/10** — no bias or exposure analysis despite the advertising deployment.
     - **Robustness: 8/10** — gains hold across multiple tokenizer backbones and datasets, plus a live online A/B with revenue, ROI and GMV deltas at zero latency cost.
     - **Impact: 8/10** — AAAI 2027 with a production advertising A/B reporting concrete business metrics.

3. **Latent Readouts for LLM-Based Recommendation (ReadRec)**
   * Affiliation: University of Chinese Academy of Sciences — *(Zesheng Li, Shan Chen, Chengchang Pan, Honggang Qi)*
   * Link: [arxiv.org/abs/2612.21451](https://arxiv.org/abs/2612.21451)
   * Venue: arXiv preprint, cs.IR (submitted 12 Dec 2026; 10 pages)
   * TL;DR: ReadRec appends a handful of learned readouts to the history prompt so the title decoder forms latent preference states as it reads, reaching 2.65-2.68x the online throughput of IntuRec with 50.2% fewer pipeline parameters.
   * Key techniques:
     - Appends four learned readout positions after the interaction history; causal attention turns each shared readout into a history-dependent state
     - A single decoder generates catalogue item titles, jointly trained with next-title prediction on the readouts and decoder
     - Derives readout dependence on historical tokens and title-supervision updates; adds 6,144 parameters to a 1.5B decoder
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — [github.com/LIZESHENG13/ReadRec](https://github.com/LIZESHENG13/ReadRec): 40-file Apache-2.0 package with pinned dependencies, configs, checkpoints manifest, results, docs, CITATION.cff, CI workflow and unit tests — exceptionally complete and reproducible.
     - **Novelty: 7/10** — learned tail readouts as a compact latent-state bottleneck inside the title decoder is a clean alternative to hidden-state feedback or preliminary generation.
     - **Fairness: 0/10** — no fairness or exposure analysis.
     - **Robustness: 7/10** — three product domains, two decoding settings, 12 head-to-head comparisons and measured A800 throughput, though confined to academic catalogue data.
     - **Impact: 6/10** — strong efficiency gains but no venue or live deployment reported.

4. **Lim-PO: Replacing Reinforcement Learning with Fine-Tuning for Generative Recommendation (Lim-PO)**
   * Affiliation: Fudan University — *(Ziyun Huang)*
   * Link: [arxiv.org/abs/2612.19841](https://arxiv.org/abs/2612.19841)
   * Venue: arXiv preprint, cs.IR (submitted 12 Dec 2026)
   * TL;DR: A theorem proves that supervised fine-tuning can fully reproduce a family of RL algorithms (including GRPO) in no-thinking generative recommenders at much lower cost, with weights determined only by probabilities of nonzero-reward trajectories.
   * Key techniques:
     - Main theorem: for GRPO/RLOO-style objectives, SFT reproduces their effect in no-thinking SID generators, with the SFT weight function depending solely on trajectory probabilities under nonzero reward
     - Targets the sparse-reward regime — on Amazon, GRPO after SFT yields at least one nonzero reward in only 5.51% of 32-rollout groups
     - Names the family Lim-PO and demonstrates significant training-performance and efficiency gains
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code; single-author theoretical paper with no repository in abstract, PDF or GitHub.
     - **Novelty: 9/10** — a formal equivalence between SFT and GRPO-family RL alignment for no-thinking generative recommenders is a sharp, non-obvious theoretical result.
     - **Fairness: 0/10** — not addressed.
     - **Robustness: 7/10** — theorem backed by proofs and experiments across multiple algorithms and Amazon domains, but a single-author theoretical work without external replication.
     - **Impact: 7/10** — reframes post-training algorithm design for generative recommendation around data structure rather than RL machinery.

5. **HabitSim: Habit-Aware LLMs for User Simulation in Short-Video Recommendation (HabitSim)**
   * Affiliation: University of Science and Technology of China / Renmin University of China / Kuaishou Technology — *(Zhipeng Yi, Ruizi Wang, Chen Xu, Chuyuan Wang, Xiaoshuang Chen, Kaiqiao Zhan, Yongqi Liu, Wenjie Wang)*
   * Link: [arxiv.org/abs/2612.21573](https://arxiv.org/abs/2612.21573)
   * Venue: arXiv preprint, cs.IR (submitted 13 Dec 2026; 24 pages)
   * TL;DR: Grounded in habit-formation economics, HabitSim trains an LLM short-video user simulator with GRPO on session-level watch-time trajectories, modelling cross-session persistence that prior item-level simulators miss.
   * Key techniques:
     - Surrogate reward couples concave intra-session gratification with a session-level habit bonus driven by the user's accumulated habit stock
     - Multi-task denoising module extracts a calibrated engagement target from noisy click and completion feedback
     - Reliability-weighted hybrid reward interpolates population and personalised utility by per-user data support; SFT init then GRPO over session trajectories
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available.
     - **Novelty: 8/10** — importing habit-stock theory into an LLM user simulator and optimising whole session-level watch-time trajectories with GRPO is a fresh framing.
     - **Fairness: 0/10** — no fairness analysis; personalisation weighting is data-support driven, not equity driven.
     - **Robustness: 7/10** — two real-world datasets and video-, session- and distribution-level metrics, but simulator fidelity is bounded by the logging process.
     - **Impact: 6/10** — credible path to cheaper offline strategy evaluation with Kuaishou data, no venue stated.

6. **Personalized Visual Representation Alignment for Generative Multimodal Recommendation (PerVRA)**
   * Affiliation: Korea University / KAIST — *(Seonwoo Choi, Kibum Kim, Chanyoung Park, Donghyun Kim)*
   * Link: [arxiv.org/abs/2612.21787](https://arxiv.org/abs/2612.21787)
   * Venue: WACV 2027; arXiv preprint, cs.IR/cs.AI/cs.CV/cs.MM
   * TL;DR: PerVRA fixes two VLM recommender blind spots — generic CLIP features that ignore personal taste and visual signals underused in later LLM layers — with two dedicated contrastive modules.
   * Key techniques:
     - Personalized Visual Representation Learning (PVRL) module learns user-specific visual features from interaction history via its own contrastive objective
     - Personalized Multimodal Alignment (PMA) module explicitly aligns visual and text features so visual signals survive into later LLM layers
     - Dual contrastive training evaluated on Amazon and H&M Fashion across diverse personalised tasks with ablations isolating each module
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available.
     - **Novelty: 7/10** — separating personalised visual representation learning from multimodal alignment, each with its own contrastive objective, is a targeted architectural fix.
     - **Fairness: 0/10** — not addressed.
     - **Robustness: 7/10** — two real-world datasets, multiple personalised tasks and module ablations, but limited to fashion-style domains.
     - **Impact: 6/10** — WACV 2027 paper addressing a real VLM-recommender failure mode.

7. **Enhancing Transition Pattern Memorization and Generalization in Generative Recommendation (TMGRec)**
   * Affiliation: South China University of Technology — *(Yuhao Ke, Hongsen Chen, Jingye Li, Xinbo Chen, Binquan Wu, Boyuan Li, Bin Deng, Xidi Cai, Shaowei Zhang, Qianli Ma)*
   * Link: [arxiv.org/abs/2612.21865](https://arxiv.org/abs/2612.21865)
   * Venue: arXiv preprint, cs.IR (submitted 12 Dec 2026)
   * TL;DR: TMGRec balances SID autoregression's weak item distinctions against the dominance of unseen transitions by combining a global semantic-interest readout, SID-prefix local transitions and a plug-and-play collaborative retrieval memory bank.
   * Key techniques:
     - TMGRec-B encodes histories with textual soft tokens condensed into a global semantic interest via query-based aggregation and semantic contrastive learning
     - The decoder models local collaborative transitions using recent items' SIDs as a conditional prefix, sharpening memorisation
     - CRAG builds a retrievable memory bank of semantic interest, target item and predictions, fusing local/global retrieval by relevance, reliability and confidence
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — anonymous 4open.science release (AllRec_TMGRec-8C06, 58 files) with LICENSE/NOTICE, pinned env.yml, data adapters and complete TMGRec-B and TMGRec/CRAG pipelines plus a detailed README; anonymous hosting and no bundled data temper reusability.
     - **Novelty: 7/10** — explicitly separating generalisable global interest from local SID-prefix transitions and adding a confidence-gated collaborative memory bank is a substantive combination.
     - **Fairness: 0/10** — no bias or exposure analysis.
     - **Robustness: 8/10** — beats 26 baselines on four datasets by 26.4% relative N@10, with CRAG shown plug-and-play across models.
     - **Impact: 7/10** — strong empirical result on a central memorisation-versus-generalisation tension, no venue stated.

8. **FiGen: Fine-Grained Generation for Interaction-Enhanced Pre-Ranking in Short-Video Search (FiGen)**
   * Affiliation: Kuaishou Technology — *(Xiaohua Qi, Zan Li, Xiaoze Jiang, Jingwei Zhuo, Kaiqiao Zhan, Xuanping Li)*
   * Link: [arxiv.org/abs/2612.22932](https://arxiv.org/abs/2612.22932)
   * Venue: AAAI 2027; arXiv preprint, cs.IR (submitted 14 Dec 2026)
   * TL;DR: FiGen recasts two-tower cross-side alignment as conditional generation, synthesising fine-grained candidate-level representations for late interaction and serving hundreds of millions of Kuaishou Search users daily.
   * Key techniques:
     - Bidirectional Q2V and V2Q generators synthesise candidate-level representations carrying Inter-Level semantics and Intra-Level variations
     - Target-aware cross-attention aggregates the most informative generated semantics for late interaction without breaking two-tower serving efficiency
     - Validated on public and industry benchmarks plus an online Kuaishou A/B; deployed at full scale
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available.
     - **Novelty: 7/10** — generative alignment replacing discriminative averaged-representation matching for pre-ranking is a meaningful reframing.
     - **Fairness: 0/10** — no fairness analysis.
     - **Robustness: 8/10** — public and industry benchmarks, online A/B and a deployment serving hundreds of millions of daily active users.
     - **Impact: 8/10** — AAAI 2027 with production deployment and reported user-satisfaction gains.

9. **SAFIB: Spectral Adaptive Fusion with Information Bottleneck for Incomplete Multimodal Recommendation (SAFIB)**
   * Affiliation: Anhui University — *(Lei Zhang, Sangqi Zhu, Jianxin Zhang, Yuanyuan Ge, Haipeng Yang, Fubo Sun, Hongke Zhao, Likang Wu)*
   * Link: [arxiv.org/abs/2612.19560](https://arxiv.org/abs/2612.19560)
   * Venue: AAAI 2027; arXiv preprint, cs.IR (submitted 12 Dec 2026)
   * TL;DR: SAFIB treats missing modalities in the frequency domain, decomposing graph-enhanced multimodal representations into spectral bands and using an information bottleneck to suppress unstable or noisy components.
   * Key techniques:
     - Modality-wise spectral band decomposition where different frequency orders capture semantics at distinct granularities
     - Spectral band masking with consistency regularisation reduces sensitivity to unstable frequency components
     - Adaptive fusion with frequency-domain information bottleneck plus a cross-modal spectral alignment objective
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available.
     - **Novelty: 7/10** — frequency-domain information bottleneck with band-level reliability modelling is a distinct take on incomplete-modality recommendation.
     - **Fairness: 0/10** — not explicitly addressed.
     - **Robustness: 8/10** — three datasets under both missing-modality and cold-start settings with band-masking and ablation evidence.
     - **Impact: 6/10** — AAAI 2027 contribution to a practical robustness problem.

10. **CRAFT: Correcting Credit Misattribution through Structure-Guided Reallocation for Feature Selection in Recommender Systems (CRAFT)**
   * Affiliation: Beihang University — *(Huishi Luo, Suixin Zhang, Wei Chen, Yiqing Wu, Longrui Chen, Fuzhen Zhuang, Hao Geng)*
   * Link: [arxiv.org/abs/2612.20940](https://arxiv.org/abs/2612.20940)
   * Venue: AAAI 2027 (extended version); arXiv preprint, cs.IR
   * TL;DR: CRAFT breaks score-only feature selection's early lock-in by learning a differentiable feature-dependency graph and reallocating counterfactual credit along its edges.
   * Key techniques:
     - Parameterises inter-feature dependencies differentiably and propagates representations over the learned graph, co-optimised with the recommendation objective
     - Counterfactual interventions over feature sets estimate joint synergy and interference effects
     - Hierarchical credit reallocation along dependency paths corrects early-score lock-in and structural redundancy
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/Chrissie-Law/CRAFT-Feature-Selection](https://github.com/Chrissie-Law/CRAFT-Feature-Selection): 60-file MIT repo with download/preprocess scripts, 20+ baseline selectors, graph layers, configs and a structured README with framework/results figures.
     - **Novelty: 7/10** — differentiable dependency graph plus counterfactual joint-effect credit reallocation moves beyond independent scalar feature scores.
     - **Fairness: 0/10** — not addressed; the learned graph is offered as interpretability, not a fairness audit.
     - **Robustness: 8/10** — four public datasets across five backbones with consistent gains.
     - **Impact: 7/10** — AAAI 2027 paper targeting a real large-scale industrial feature-selection bottleneck.

11. **Evolving Structural Unfairness Diagnosis in Dynamic Recommendation Graphs via Counterfactual Learning (CLiF-DyG)**
   * Affiliation: Nanjing University of Aeronautics and Astronautics — *(Yicong Li, Daheng Zhu, Cheng Chen, Kaize Shi, Shuaiqi Liu, Shuai Xu, Tianzi Zang)*
   * Link: [arxiv.org/abs/2612.22090](https://arxiv.org/abs/2612.22090)
   * Venue: arXiv preprint, cs.LG
   * TL;DR: CLiF-DyG diagnoses how structural unfairness forms over time in dynamic recommendation graphs by contrasting factual and counterfactual structural trajectories and localising responsible edges.
   * Key techniques:
     - Constructs factual and minimally intervened counterfactual graph trajectories within a temporal horizon
     - Compares prediction distributions via energy distance to extract temporal diagnostic signals and global disparity
     - Learns local edge responsibility scores for targeted, sparsity- and smoothness-constrained structural intervention
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 5/10** — anonymous 4open.science release (CLiF-DyG, 11 files) with a method overview, temporal-split and ranking-eval utilities, tests and a settings entry point, but only "selected research utilities" rather than full model and intervention code.
     - **Novelty: 7/10** — shifting fairness analysis from static snapshots to the temporal formation mechanism of disparity is a distinct diagnostic angle.
     - **Fairness: 9/10** — fairness is the central contribution: explainable diagnosis plus responsibility-guided intervention that reduces disparity.
     - **Robustness: 6/10** — three public datasets with competitive hit-based performance retained after intervention, but limited to graph-based synthetic-feature settings.
     - **Impact: 6/10** — actionable fairness diagnostics for dynamic platforms; no venue stated.

12. **Purpose-Aware Product Ranking via LLM-Annotated Aspect Ratings: A User-Centric Evaluation (AspectRank)**
   * Affiliation: University of Duisburg-Essen / University of Twente — *(Kunal Kunal, Norbert Fuhr, Andrea Papenmeier)*
   * Link: [arxiv.org/abs/2612.20691](https://arxiv.org/abs/2612.20691)
   * Venue: arXiv preprint, cs.IR/cs.HC (submitted 12 Dec 2026; 8 pages)
   * TL;DR: AspectRank derives purpose-aware product ratings from LLM-annotated reviews and shows, in a 50-person user study, nDCG@10 gains for Student and Professional shopping purposes over a Bayesian-average baseline.
   * Key techniques:
     - Annotates 50,949 reviews over 4,834 products into six user-purpose categories with an LLM, validated against 1,500 manual labels (LLM-human Cohen's kappa 0.58)
     - Computes purpose-aware ratings by weighting review count, purpose-specific rating and overall product rating
     - Interleaved user study (N=50) reporting significant Student (+0.058 nDCG@10) and Professional (+0.044) improvements
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code or dataset release linked.
     - **Novelty: 6/10** — LLM purpose labelling of reviews into a ranking signal is a straightforward but sensible reuse of LLM annotations.
     - **Fairness: 2/10** — user-centric treatment of diverse shopping purposes, but no group-fairness or exposure audit.
     - **Robustness: 6/10** — manual validation and a controlled interleaved study, though one product category (laptops) and a modest sample.
     - **Impact: 5/10** — preprint with a user-centred evaluation but limited scale and no deployment.

---

### Papers December 14

*Monday, December 14, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read "Showing new listings for Monday, 14 December 2026" (cs.IR 15 new / 8 cross / 6 replacement; 711 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window was live and non-empty. Eight genuinely new, strictly on-topic papers cleared the 5-paper floor with NO fallback / `date_list`; all were verified absent from the 1,226-ID master dedup set (README + both docs indexes + monthly archives). WebSearch corroborated the gen-rec set; generic RAG, dense-retrieval and diffusion-fundamentals work were excluded. Two are open-source: AGLET / 2612.18476 (9/10, 50-file Apache-2.0 repo with install, quick-start, train and eval code, LoRA-GRPO objective) and Intersectional Fairness / 2612.17352 (8/10, 62-file repo with raw/processed recruitment data and five RQ scripts but no LICENSE), so By Opensource goes 305 -> 307; the advertised `jonasD3V/musicspace` repo 404s and scores 0. The 30-leaf mindmap adds AGLET and Intersectional Fairness and drops Decoupled Slate (5/10) and LLM-as-Judge (6/10), with all three layers surviving. No re-hits: none of the 213 replacement submissions matched a README-indexed ID. Two new listings carry stale v1 dates (Intersectional Fairness 8 Sep, MaLaCo 29 Sep) but are primary, non-cross-listed new cs.IR submissions; the `/new` marker takes precedence. Housekeeping needs no archive move (cutoff Dec 4, README oldest Dec 5).*
1. **An Empirical Study of Intersectional Fairness and Bias Mitigation in Job Recommendation Systems**
   * Affiliation: University of Koblenz — *(Resmin Hossain, Stefania Zourlidou, Tai Le Quy, Frank Hopfgartner)*
   * Link: [arxiv.org/abs/2612.17352](https://arxiv.org/abs/2612.17352)
   * Venue: BIAS Workshop @ ECML PKDD 2026
   * TL;DR: Single-attribute fairness audits miss significant intersectional bias in transformer job recommenders, and category-aware pre-processing is the most consistent mitigation.
   * Key techniques:
     - Audits transformer-based job recommendation over gender, race, age group and experience level jointly
     - Uses demographic parity, conditional demographic parity and equal opportunity on intersectional groups
     - Compares multiple bias-mitigation strategies and finds category-aware pre-processing most stable across measures
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/tailequy/intersectional-fairness](https://github.com/tailequy/intersectional-fairness): 62 committed files with raw/processed recruitment data, ground-truth mappings and runnable RQ1-RQ3 scripts; README is only a title plus workshop link and there is no LICENSE, and the last push predates submission (Jul 2026).
     - **Novelty: 6/10** — empirical rather than algorithmic, but the intersectional multi-attribute framing goes beyond the usual single-protected-attribute audit in job rec.
     - **Fairness: 10/10** — the paper is entirely about intersectional demographic parity, conditional parity and equal opportunity, plus mitigation comparison.
     - **Robustness: 6/10** — three fairness families and several mitigations, but evidence rests on one recruitment dataset.
     - **Impact: 6/10** — BIAS@ECML PKDD 2026 workshop; actionable for high-stakes hiring pipelines.

2. **MaLaCo: Masked Latent Completion for Efficient Generative Recommendation**
   * Affiliation: Walmart Global Tech — *(Meysam Alishahi, Daniel Varivoda, Jayant Sachdev, Hasan Pourmahmood-Aghababa, Kaiyi Zhang, Yogananda Domlur Seetharama, Siddharth Pratap Singh, Chittaranjan Tripathy)*
   * Link: [arxiv.org/abs/2612.17464](https://arxiv.org/abs/2612.17464)
   * Venue: arXiv preprint, cs.IR (submitted 29 Sep 2026)
   * TL;DR: One bidirectional history-completion pass plus a small trie-constrained autoregressive head cuts beam-50 generative retrieval cost by 24.9x while improving deep recall.
   * Key techniques:
     - Factorizes masked-diffusion SID decoding so beam hypotheses never re-enter the full history backbone
     - Trie-constrained SID generation confined to a compact autoregressive head; 9.984 ms single-request latency vs 24.453 ms for LLaDA-Rec
     - Collision-aware SID pipeline: balanced residual quantization, last-level dedup, learned candidate refinement and catalog-level assignment cuts excess collisions from 18.12-31.04% to at most 0.0122%
     - Stable catalog extension inserts the newest quartile without changing existing IDs (1.6% Recall@10 shortfall vs full refit)
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repo in the paper or PDF, no matching GitHub repository).
     - **Novelty: 8/10** — clean separation of bidirectional history completion from beam-dependent head decoding, plus a genuinely practical collision-free extensible SID construction.
     - **Fairness: 1/10** — no bias or exposure analysis; catalog-level assignment is stability-oriented, not equity-oriented.
     - **Robustness: 8/10** — four Amazon catalogs, beam width 50, deep-recall cutoffs, latency on one A100 and an item-arrival extension split.
     - **Impact: 8/10** — Walmart Global Tech industrial generative retrieval with a 24.9x amortized cost reduction.

3. **Factorizing Sequences for Generative Recommendation (PAIR)**
   * Affiliation: University of California, San Diego — *(Ahmad Bin Rabiah, Xiangyi Chen, Julian McAuley)*
   * Link: [arxiv.org/abs/2612.17611](https://arxiv.org/abs/2612.17611)
   * Venue: arXiv preprint, cs.IR (submitted 10 Dec 2026)
   * TL;DR: PAIR uses the same consecutive-item pairs twice — symmetrically to shape shared SID prefixes, directionally to re-rank beam survivors — yielding +5.0-15.1% NDCG@10.
   * Key techniques:
     - PairCode tokenizer pools consecutive pairs in either order with item-text similarity to learn relational embeddings, then clusters for the first SID token and residual-quantizes the rest
     - Directed transition counts re-rank the candidates that survive beam search; reversing the direction hurts
     - Truncates older history items to their first token, which pools more predictive evidence than full SIDs
     - Rare-target beam survival is 2.8-6.2x that of RQ-VAE by the final decoding step
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no code link in abstract, HTML or PDF; no matching GitHub repository).
     - **Novelty: 8/10** — a sharp observation that prefix sharing is symmetric while next-item prediction is directional, turned into two distinct uses of one co-occurrence signal.
     - **Fairness: 2/10** — no explicit fairness audit; large rare-item gains indirectly improve long-tail visibility.
     - **Robustness: 8/10** — three Amazon Reviews datasets, tokenizer-only and re-ranking ablations, direction-reversal control and beam-survival analysis.
     - **Impact: 8/10** — from Julian McAuley's group, with a clean mechanism that transfers to other hierarchical decoding tasks.

4. **Code×KT: A Unified Framework for Programming Knowledge Tracing by Bridging Code Semantics and Collaborative Signals**
   * Affiliation: Renmin University of China — *(Shuaishuai Zu, Jihao Zhao, Biao Qin)*
   * Link: [arxiv.org/abs/2612.18091](https://arxiv.org/abs/2612.18091)
   * Venue: WSDM 2027
   * TL;DR: Dynamic Code Warping isolates meaningful code-edit deltas and QRoPE injects collaborative ID signals into attention, lifting four mainstream KT models to new SOTA on four datasets.
   * Key techniques:
     - Dynamic Code Warping (DCW) measures semantic distance between adjacent code submissions
     - DCW-guided token reweighting amplifies iterative-refinement "delta" information under a DCW regularization loss
     - Question-Aware Rotary Position Embedding (QRoPE) injects ID-embedding collaborative signals directly into downstream attention
     - Theoretical properties of DCW/QRoPE and gradient analysis of the regularization loss
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repo in paper or PDF).
     - **Novelty: 6/10** — the DCW/QRoPE coupling of code semantics with collaborative ID signals is new to programming KT, though it builds on standard KT backbones.
     - **Fairness: 1/10** — no bias/fairness study.
     - **Robustness: 7/10** — four real-world datasets, four KT backbones and theory-backed ablations.
     - **Impact: 7/10** — accepted at WSDM 2027; relevant to educational recommendation and behaviour modelling.

5. **CEMA: Cross-Entity Multimodal Alignment for Local-Life Note Retrieval at AMAP**
   * Affiliation: Alibaba Group / AMAP — *(Yi Zou, Siyuan Wang, Zhuang Yan, Pengjie Wang)*
   * Link: [arxiv.org/abs/2612.18101](https://arxiv.org/abs/2612.18101)
   * Venue: arXiv preprint, cs.IR (submitted 11 Dec 2026; submitted to IEEE)
   * TL;DR: A two-stage note/POI/product alignment model serves full AMAP discovery-traffic with +2.94% card PV_CTR and millisecond online retrieval over tens of millions of items.
   * Key techniques:
     - Stage 1 adapts a vision-language backbone with six generative tasks tying note content, venue attributes, spatial cues and product semantics
     - Stage 2 trains a shared encoder with weighted contrastive alignment over note clicks, product clicks and POI navigation, using geographic/category structured negatives
     - Daily incremental offline encoding and precomputed neighbor lists keep online retrieval identifier-based and millisecond-scale
     - Production A/B: +2.94% PV_CTR, +2.25% UV_CTR, +2.51% clicks/user and improved feed novelty; three months at full traffic
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (the only GitHub URL in the paper is the open-location-code dependency).
     - **Novelty: 7/10** — unifies three entity types in one embedding space with generative pretext tasks, going beyond standard note-to-note multimodal retrieval.
     - **Fairness: 2/10** — novelty of the feed is measured, but no demographic or provider-side fairness analysis.
     - **Robustness: 8/10** — multiple model scales, both retrieval directions, tens of millions of notes/POIs and a sustained production deployment.
     - **Impact: 8/10** — statistically significant production A/B lifts on AMAP homepage discovery feeds.

6. **Lost in the Expansion: Anchor-Guided Tuning for Expansion-Robust LLM Reranking (AGLET)**
   * Affiliation: University of Electronic Science and Technology of China / Education University of Hong Kong / Western Sydney University / A*STAR — *(Jiacheng Zhu, Bing Li, Chenfeifei Zhu, Junda Lu, Wei Cui, Jiawei Du)*
   * Link: [arxiv.org/abs/2612.18476](https://arxiv.org/abs/2612.18476)
   * Venue: AAAI 2027
   * TL;DR: AGLET treats candidate expansion as gain-harm evidence trade-off and trains a LoRA-GRPO objective against a frozen shallow-pool anchor, improving 4B/7B listwise rerankers without changing inference format.
   * Key techniques:
     - Gain-harm decomposition separates newly found evidence from displacement of evidence already recovered in the shallow pool
     - Frozen shallow-pool backbone provides the training anchor; LoRA-GRPO rewards improvements and penalizes evidence displacement
     - Plug-and-play: unchanged inference-time input/output, advantage persists on deeper candidate pools
     - Improves evidence retention and reduces harm, i.e. robustness to candidate-pool expansion
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — [github.com/BdLI-group/AGLET](https://github.com/BdLI-group/AGLET): 50-file Apache-2.0 repo with CITATION.cff, README documenting install, quick-start, training and evaluation scripts, download/rerank/preprocess code and a 9 Dec 2026 push; only limitation is a small codebase built on external vLLM/verl stacks.
     - **Novelty: 8/10** — reframes expansion as an evidence-displacement problem and anchors RL rewards to a frozen shallow-pool ranking, beyond generic listwise reranker training.
     - **Fairness: 2/10** — no demographic fairness; robustness is to evidence displacement rather than group bias.
     - **Robustness: 8/10** — consistent gains over 4B and 7B rerankers and across increasingly deep candidate pools, with explicit retention/harm analysis.
     - **Impact: 8/10** — AAAI 2027, RL-based reranking with released code and a broadly applicable plug-and-play objective.

7. **musicspace: Interactive Visualization of Music Recommendation Embedding Spaces**
   * Affiliation: Ostbayerische Technische Hochschule Amberg-Weiden — *(Shober Akbari, Sebastian Kleber, Jonas Konzack, Mattis Schulte, Christoph P. Neumann)*
   * Link: [arxiv.org/abs/2612.18630](https://arxiv.org/abs/2612.18630)
   * Venue: Technical Report CL-TR-2026-01 (arXiv preprint, cs.AI)
   * TL;DR: musicspace turns opaque music recommender embeddings into a navigable map, exposing regions that ranked feeds systematically leave unseen to rebuild listener trust.
   * Key techniques:
     - Replaces a ranked opaque feed with a directly navigable visualization of the full music embedding space
     - Makes systematically under-recommended regions visible, motivated by ghost-artist and Perfect Fit Content controversies
     - Positions transparency and auditability as first-class recommendation-interface properties
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no code available; the advertised `jonasD3V/musicspace` URL 404s and the author's GitHub account has no such repository.
     - **Novelty: 6/10** — an interface-level rather than model-level intervention, unusual in a field dominated by ranking papers.
     - **Fairness: 7/10** — explicitly targets platform opacity, suppressed artists and listener trust, though without quantitative exposure-fairness metrics.
     - **Robustness: 3/10** — technical-report prototype with no reported user study or large-scale evaluation.
     - **Impact: 4/10** — a small technical report with a clear accountability angle but no deployed system or measured outcome.

8. **CHARMED: Coordinating Harnesses and Agentic Retrieval for Medication Recommendation**
   * Affiliation: UX Factory, Inc. — *(Kyungkeon Chung, Hyejin Lee, Junyoung Park)*
   * Link: [arxiv.org/abs/2612.17860](https://arxiv.org/abs/2612.17860)
   * Venue: arXiv preprint, cs.LG (submitted 11 Dec 2026)
   * TL;DR: A deterministic execution harness plus GRPO post-training lifts a 1.7B agentic medication recommender from 0.4465 to 0.4931 admission-averaged F1 while eliminating invalid actions.
   * Key techniques:
     - EHR pipeline combining small-model planning/selection with deterministic execution control and candidate compression
     - Strong harness raises Qwen3-1.7B candidate recall 0.9105 -> 0.9565 and cuts invalid-action terminations from 243 to zero
     - Direct recovery beats retries and duplicate blocking; top-30 compression cuts selector input length 63.0% but costs recall
     - Fixed-evidence GRPO raises admission-averaged F1 from 0.4465 (SFT) to 0.4931; MIMIC-IV and MIMIC-III evaluation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repo link in the paper or PDF; only Hugging Face model dependencies).
     - **Novelty: 7/10** — harness-level systems design (deterministic control, compression, direct recovery) treated as a first-class lever for agentic recommendation quality.
     - **Fairness: 2/10** — patient-safety reliability is studied, but no group fairness analysis.
     - **Robustness: 8/10** — invalid-action elimination, two MIMIC cohorts, and explicit compression/recovery failure-mode ablations.
     - **Impact: 6/10** — practical agentic-recommender infrastructure for small models in a high-stakes domain, from an industry lab.

---

### Papers December 13

*Sunday, December 13, 2026. At 23:05 HKT all five `/list/<cat>/new` pages still read "Showing new listings for Friday, 11 December 2026" (arXiv does not announce on weekends), so the strict 24-hour window yielded 0 genuinely new on-topic papers. The full fallback chain was disclosed: (1) `date_list = [2026-12-03, 2026-12-04]` (missing date sections inside the current README) — both dates were re-searched through the monthly cs.IR / cs.LG / cs.AI listings and yielded only off-topic retrieval and RAG work; (2) papers from the second date-section title (`### Papers December 11`) through today were checked against Friday's announcement, already mined by the Dec 11 and Dec 12 runs; (3) a last-three-month, title-filtered monthly-listing pool (cs.IR / cs.LG / cs.AI, Sep-Dec) plus WebSearch and curated blog cross-checks supplied eight on-topic papers. All eight were verified absent from the 1,293-ID master dedup set (README + both docs indexes + all monthly archives). **2 are open-source**: COPE / 2609.26853 (7/10, 7,229-file repo with a dedicated `codes/recipe/cope` implementation on top of vendored verl, LICENSE under `codes/`) and Decoupled Slate / 2609.29453 (5/10, README plus a zipped submission bundle with diagnostic scripts but no LICENSE), so By Opensource goes 303 -> 305; the 30-leaf mindmap adds both and drops EQUIP (6/10) and NSPB Benchmark (8/10), with all three layers surviving (Decision 13 / Representation 14 / Feature 3). No re-hits: no replacement submission of an already-indexed paper surfaced. Housekeeping archives `### Papers December 2` to `docs/archive_by_month/2026_12.md`, leaving Dec 5 - Dec 13 date sections in reverse chronological order.*
1. **LoRA-Generating Hypernetworks for Efficient On-Device LLM Generative Personalization (LoRA-HN)**
   * Affiliation: Google — *(Sean Augenstein, Li Ding, Jihwan Lee, Keith Rush, Andrey Zhmoginov)*
   * Link: [arxiv.org/abs/2609.24979](https://arxiv.org/abs/2609.24979)
   * Venue: arXiv preprint, cs.LG (submitted 21 Sep 2026)
   * TL;DR: A shared hypernetwork turns a user's context tokens into a personalized LoRA entirely on-device, buying PEFT-style weight adaptation at ICL-like inference cost.
   * Key techniques:
     - Trains one hypernetwork that maps context tokens to a user-specific low-rank adaptation in forward passes only
     - Reuses the target LLM's own weights inside the hypernetwork to keep on-device storage minimal
     - Avoids context-window growth and the latency penalty that comes with in-context learning
     - Evaluated on long-form text generation personalization against ICL and PEFT baselines
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; a Google on-device research prototype
     - **Novelty: 8/10** — synthesizing a LoRA from user context on-device is a clean break from both prompt-only and server-side fine-tuning personalization
     - **Fairness: 3/10** — personalization is user-local but the paper reports no bias, diversity or demographic analysis
     - **Robustness: 7/10** — several representative personalization datasets with the harder long-form generation setting and direct ICL/PEFT comparisons
     - **Impact: 7/10** — directly addresses mobile on-device generation constraints, an area with fast industrial uptake

2. **COPE: Continual Personalization of LLMs under Sparse User Feedback via User Embeddings and Self-Evaluation (COPE)**
   * Affiliation: University of Science and Technology of China / Qwen Business Unit of Alibaba — *(Ruike Cao, Fugen Yao, Liang Dong, Jian Xu, Guanjun Jiang, Li Xiao)*
   * Link: [arxiv.org/abs/2609.26853](https://arxiv.org/abs/2609.26853)
   * Venue: arXiv preprint, cs.LG (submitted 22 Sep 2026)
   * TL;DR: Learnable per-user embeddings plus self-generated proxy rewards let an LLM keep adapting under sparse feedback without burning context space on prompts.
   * Key techniques:
     - Assigns each user a learnable personalized embedding integrated into one update step
     - Uses model self-evaluation as a proxy reward so training continues when explicit feedback is absent
     - Couples preference capture, self-evaluation calibration and response optimization in a single framework
     - Remains complementary to retrieval-augmented prompting and is tested under shifting preferences and alternative evaluators
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [github.com/Quark-Medical/COPE](https://github.com/Quark-Medical/COPE), 7,229-file repo with a dedicated `codes/recipe/cope` implementation, configs and agent loops; code-level LICENSE exists but no root LICENSE and the bulk is vendored verl, so reproducibility is good but the release is heavy and only lightly documented for COPE itself
     - **Novelty: 7/10** — self-evaluation as a proxy reward for continual user-embedding updates is a useful twist on static preference tuning
     - **Fairness: 4/10** — targets diverse user preferences rather than homogenized alignment, but no formal fairness metric is reported
     - **Robustness: 7/10** — shifting preferences, alternative evaluators and stable general capabilities are all probed; sparse feedback is the stated setting
     - **Impact: 7/10** — continual LLM personalization under sparse feedback is a practical problem for every deployed assistant

3. **AgentApp: Bridging Personalized and Collective Patterns for Mobile App Usage Prediction via Collaborative LLM Agents (AgentApp)**
   * Affiliation: Hunan University / The Hong Kong Polytechnic University / Institute of Automation, Chinese Academy of Sciences — *(Bo Liu, Tong Li, Miao Xiao, Lik-Hang Lee, Ning Yang, Zhu Xiao, Zhuo Tang)*
   * Link: [arxiv.org/abs/2612.14827](https://arxiv.org/abs/2612.14827)
   * Venue: arXiv preprint, cs.AI (submitted 9 Dec 2026)
   * TL;DR: A cloud-center multi-agent system combines reusable collective app-usage patterns with local long/short-term user memory, lifting ACC@1 by over 11% on two real datasets.
   * Key techniques:
     - Center-side collective pattern builder maintains a behavioral knowledge base of shared usage patterns
     - User-side profiler keeps long- and short-term memories of habits and intent
     - Context-aware predictor adaptively fuses collective and personalized evidence
     - Adaptive collaboration reflector updates both the knowledge base and local memories while tuning agent coordination
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available
     - **Novelty: 7/10** - cloud/local collaborative LLM agents for next-app prediction is a fresh framing of an established recommendation task
     - **Fairness: 3/10** — no bias or exposure analysis; collective patterns could amplify majority behavior
     - **Robustness: 7/10** — two real-world datasets plus robustness and transferability analysis of the shared knowledge base
     - **Impact: 6/10** — useful mobile-service application with clear accuracy gains but no production deployment claim

4. **GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents (GAPMem)**
   * Affiliation: Redbear — *(Tao Yu, Deliang Wen, Ke Sun, Yu Wang)*
   * Link: [arxiv.org/abs/2612.05422](https://arxiv.org/abs/2612.05422)
   * Venue: arXiv preprint, cs.AI (v1 3 Dec 2026, v2 7 Dec 2026)
   * TL;DR: Preference memory is gated by explicit applicability boundaries before retrieval, so an agent stops applying stable preferences in the wrong scenario.
   * Key techniques:
     - Separates explicit dialogue preferences from implicit preferences consolidated out of existing memories
     - Links each preference to source evidence and observed context with typed graph relations for applicability, exclusions, conflicts and updates
     - Filters preferences by boundary constraints before activation and ranking
     - Scenario-aware retrieval reaches F1 0.8235 and evidence-based retrieval 1.0000 strict checklist coverage on three CUPID cases
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available
     - **Novelty: 7/10** — treating preference scope as a first-class graph constraint is a distinctive memory-formation design
     - **Fairness: 4/10** — exclusions and scope limits curb over-generalization, but no demographic fairness evaluation is performed
     - **Robustness: 4/10** — the authors explicitly limit this to an exploratory three-case study with model-based judgments and no independent validation of the graph constraints or end-to-end personalization
     - **Impact: 4/10** — interesting agenda for agent memory, but evidence is too small to claim broad influence yet

5. **Beyond Raw Engagement: A Counterfactual Observability Framework for Recommender Systems at Netflix (Netflix Observability)**
   * Affiliation: Netflix — *(Chaoran Guo, Ding Tong, Ting-Po Lee, Scarlet Chen)*
   * Link: [arxiv.org/abs/2609.22747](https://arxiv.org/abs/2609.22747)
   * Venue: arXiv preprint, cs.IR (submitted 19 Sep 2026)
   * TL;DR: Netflix reframes recommender observability as counterfactual measurement, separating content quality from model behavior, presentation bias and audience reach for creators and developers.
   * Key techniques:
     - Estimates what the recommender and downstream engagement would have been without a specific item or model decision
     - States three stakeholder-centered observability principles for content creators and model developers
     - Covers bias reduction, relativity and incrementality in one measurement foundation
     - Applies to both single-stage and cascading recommenders and has been deployed across several Netflix systems
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; internal Netflix measurement framework
     - **Novelty: 8/10** — a unified counterfactual observability contract across full recommendation pipelines is more than a metric swap
     - **Fairness: 7/10** — directly tackles presentation bias and the misleading signals it creates for creators
     - **Robustness: 8/10** — validated through several production deployments over multiple years
     - **Impact: 9/10** — large-scale practitioner framework from Netflix with immediate industry relevance

6. **Baseline and Incremental: User, Item, and Request Debiasing in Instagram Feed Ranking (Baseline+Incremental)**
   * Affiliation: Meta — *(Hsin-Chiang Chen, Hao Wang, Gedi Zhou, Mingze Gao, Abhishek Kumar, Yiben Yang, Haoyu Wang, Hongjing Xia, et al.)*
   * Link: [arxiv.org/abs/2610.27423](https://arxiv.org/abs/2610.27423)
   * Venue: arXiv preprint, cs.IR (submitted 20 Oct 2026)
   * TL;DR: Instead of deleting baselines, Instagram Feed keeps the raw engagement prediction and adds a separately weighted incremental term, unifying three debiasing families in one deployed operator.
   * Key techniques:
     - Expresses viewer-habit, item-popularity and request-context debiasing as one parameterized operator with a design procedure for choosing a point in it
     - Routes format bias into a debiased label chosen by the same procedure
     - Four-arm production ablation (neither term, each alone, both): the two-term arm wins 11 of 13 judged term/metric pairs and 17 of 26 direct contrasts are significantly in its favor
     - Operator has served Feed for most of a year and Meta has adopted it across surfaces, apps and both ranking stages
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; production Meta ranking system
     - **Novelty: 7/10** — preserving baseline alongside incrementality contradicts the standard "remove the baseline" playbook and is backed by a clean operator view
     - **Fairness: 9/10** — explicitly debiases viewer habit, item popularity, request context and media format with production evidence
     - **Robustness: 9/10** — controlled four-arm ablation on impressions, 13 judged pairs, 26 contrasts and nearly a year of production use
     - **Impact: 9/10** — deployed across Meta surfaces and both ranking stages, with sessions and DAU as the reported business metrics

7. **Understanding and Mitigating Training Instability in Large-Scale Recommender Systems: A Cascade Perspective (G-W-L Cascade)**
   * Affiliation: Google — *(Yuening Li, Zeyu Wang, Zhen Zhang, Jiayi Liu, Zhimeng Jiang, Yuji Roh, Weikai Xu, Mingyan Gao, Onkar Dalal, Chuan He, Liang Liu)*
   * Link: [arxiv.org/abs/2610.14394](https://arxiv.org/abs/2610.14394)
   * Venue: arXiv preprint, cs.IR (submitted 9 Oct 2026)
   * TL;DR: Google formalizes the gradient-to-weight-to-loss divergence cascade in industrial short-form-video recommenders and maps each mitigation to the stage it protects.
   * Key techniques:
     - Empirical analysis of instability triggers such as distribution shift and model scaling pressure in a billion-interaction-per-day SFV recommender
     - Formalizes the G-W-L cascade: gradient explosion propagates to weight explosion and ends in loss explosion
     - Organizes countermeasures into gradient control, weight/activation stabilization and loss shaping
     - Validates the structured framework on a major industrial SFV recommendation system
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; internal Google system study
     - **Novelty: 7/10** — the staged cascade taxonomy turns scattered stability tricks into a diagnostic framework
     - **Fairness: 2/10** — no bias or exposure concerns are addressed; the focus is purely training stability
     - **Robustness: 9/10** — systematic trigger analysis plus validation on a real large-scale, non-stationary recommender
     - **Impact: 8/10** — immediately useful to any team running continuously updated industrial recommenders

8. **Decoupled Learning and Selection in Slate Recommendation for Privacy and Stability Under Noisy Scores (Decoupled Slate)**
   * Affiliation: University of Bergen / City University of Macau — *(Sam Urmian, Qinyi Liu, Mohammad Khalil)*
   * Link: [arxiv.org/abs/2609.29453](https://arxiv.org/abs/2609.29453)
   * Venue: ACM RecSys 2026; arXiv preprint, cs.LG (submitted 24 Sep 2026)
   * TL;DR: Formalizes slate recommendation as randomized score learning followed by deterministic selection, yielding a privacy-scope contract and a certifiable score-to-slate stability bound under noisy scores.
   * Key techniques:
     - Shows differential privacy passes through selection and its audit trace by post-processing only when selector inputs are public, independent or separately accounted for
     - Derives a logged margin certificate: score-induced objective movement below half the smallest greedy decision margin leaves the ordered slate unchanged
     - Fixed-margin tests give an empirical exponent slope of -0.220 versus the -1/4 independent-noise reference
     - Real-anchor experiments on OULAD, MovieLens-25M and Amazon Musical Instruments show anchor weight reduces ranking churn; certificate checks on OULAD and EdNet validate the inequality
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 5/10** — [github.com/mlgorithm/decoupled-slate-recommendation-recsys-2026](https://github.com/mlgorithm/decoupled-slate-recommendation-recsys-2026), a clear README plus the zipped submission bundle with diagnostic scripts and an appendix PDF; no LICENSE and no directly browsable source tree, so reproduction needs manual unzipping and data acquisition
     - **Novelty: 8/10** — the privacy-scope contract plus logged margin certificate is a precise, non-obvious result for slate selection
     - **Fairness: 6/10** — end-to-end differential privacy and auditability are addressed, though not distributional exposure fairness
     - **Robustness: 8/10** — certificate validation on two datasets, three real-anchor datasets and closed-loop simulations with bounded target drift
     - **Impact: 6/10** — accepted at RecSys 2026 and useful as a safety contract, but deliberately not a universal utility claim

---

### Papers December 12

*Saturday, December 12, 2026. At 23:05 HKT all five `/list/<cat>/new` pages still read “Showing new listings for Friday, 11 December 2026” (arXiv does not announce on weekends), so the strict 24-hour window yielded 0 genuinely new on-topic papers. The full fallback chain was disclosed: (1) `date_list = [2026-12-03, 2026-12-04]` (missing date sections in the current README), (2) papers from the second date-section title (`### Papers December 10`) through 12 Dec, and (3) a last-three-month `cat:cs.IR` Atom pool plus WebSearch. Eight on-topic papers were found, all verified absent from the 1,285-ID master dedup set (README + both docs indexes + all monthly archives); generic RAG, dense-retrieval and agent-memory work were excluded. **2 are open-source**: Non-Stationary Preferences Benchmark / 2612.10421 (8/10, 374-file RecSys 2026 suite with eight online learners, configs and synthetic/real data, no LICENSE) and EQUIP / 2612.09108 (6/10, 10-file AAAI 2027 RecBole implementation with one bundled dataset, no LICENSE), so By Opensource goes 301 -> 303; the 30-leaf mindmap adds both under Representation and drops How to Train Your Recommender (6/10) and AgentCR (8/10), with all three layers surviving (Decision 12 / Representation 15 / Feature 3). No re-hits: no replacement submission of an already-indexed paper surfaced in the Friday listing. Housekeeping archives `### Papers December 1` to `docs/archive_by_month/2026_12.md`, leaving Dec 2 - Dec 12 date sections in reverse chronological order.*
1. **AgeSafer: Aligning Interests and Age-appropriate Regulation in Child-oriented Trustworthy Recommendation Systems (AgeSafer)**
   * Affiliation: Beijing University of Technology / National Center for Children's Health / Ant Group / Jilin University — *(Jianrui Hui, Zhi Cai, Chao Guo, Yao Yao, Aihua Wang, Jingyi Feng, Zhixiang Yang, Zijian Zhang, Youru Li)*
   * Link: [arxiv.org/abs/2612.16555](https://arxiv.org/abs/2612.16555)
   * Venue: arXiv preprint, cs.LG with cs.IR and cs.AI cross-lists (announced 11 Dec 2026)
   * TL;DR: Model-agnostic age-aware safe recommendation adds regulation-guided pseudo-samples so child safety improves without sacrificing accuracy.
   * Key techniques:
     - Builds an age-aware user profile from recent interactions and retrieves safety rules conditioned on age, preference cues and candidate-item risk
     - Trains a pseudo-sample generator to jointly score un-interacted pairs for preference relevance and age appropriateness
     - Uses a bounded gating mechanism to blend backbone accuracy predictions with safety-oriented predictions from the augmented backbone
     - Model-agnostic deployment on two real-world datasets with reduced exposure to age-inappropriate items
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 7/10** — turns safety rules into augmentation labels instead of a post-hoc item filter
     - **Fairness: 9/10** — core contribution is age-appropriate exposure protection with an explicit accuracy trade-off guard
     - **Robustness: 7/10** — consistent across two datasets and multiple recommendation backbones
     - **Impact: 7/10** — directly relevant to child-facing platforms and regulator-facing safety requirements

2. **Learning Semantic and Co-engagement Aware Embedding for Item-to-Item Recommendation (Co-engagement MLLM I2I)**
   * Affiliation: Meta Inc. — *(Jingbing Wang, Zihan Liu, Yan Yan, Hongwei Wang, Guangtao Wang, Xia Zhang, et al.)*
   * Link: [arxiv.org/abs/2612.10396](https://arxiv.org/abs/2612.10396)
   * [Also published on 2026-12-15] — re-hit: 1
   * Venue: KDD 2027 Applied Data Science Track; arXiv preprint, cs.IR (submitted 9 Dec 2026)
   * TL;DR: MLLM item embeddings trained with co-engagement reasoning lift I2I retrieval watch time by 31.5% in a live Meta A/B test.
   * Key techniques:
     - In-batch contrastive learning over carefully curated positive item pairs as the primary embedding objective
     - Auxiliary pair-level reasoning predicts whether two items attract similar engagement beyond semantic similarity
     - Two auxiliary implementations: distillation from a larger teacher MLLM, and RL alignment to real co-engagement patterns
     - Multi-task design generalizes to cold-start content; +3.6% overall watch time in the live experiment
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 8/10** — turns behavioural co-engagement into an MLLM reasoning objective rather than a separate collaborative embedding
     - **Fairness: 6/10** — cold-start gains help long-tail items, but exposure and popularity bias are not explicitly audited
     - **Robustness: 8/10** — offline benchmarks plus a large-scale live A/B test on a short-video platform
     - **Impact: 9/10** — KDD 2027 applied track with reported production-scale watch-time gains

3. **LiveCast: Probabilistic Future-State Forecasting for Survival-Based Watch-Time Prediction (LiveCast)**
   * Affiliation: Kuaishou Technology — *(Xiaolan Zhu, Yuchen Wang, Xueliang Wang, Yifan Wang, Chengwen Fan, Xiaoyu Zhang, et al.)*
   * Link: [arxiv.org/abs/2612.11107](https://arxiv.org/abs/2612.11107)
   * Venue: arXiv preprint, cs.IR (submitted 10 Dec 2026)
   * TL;DR: Marginalizes watch time over forecast live-stream trajectories so post-entry uncertainty is part of the survival model.
   * Key techniques:
     - Multi-scale historical encoder captures both long-term baselines and short-term state evolution
     - Probabilistic future-state forecaster emits multiple candidate trajectories with confidence scores
     - Discrete-time survival predictor models stage-wise exit hazards with stage-specific trajectory effects
     - Intra-trajectory temporal correspondence and inter-trajectory distribution correspondence preserve uncertainty; asynchronous dual-stream training aligns supervision
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 7/10** — bridges trajectory forecasting and survival analysis for live-stream retention
     - **Fairness: 4/10** — no demographic or exposure-fairness study
     - **Robustness: 8/10** — explicitly models state uncertainty instead of relying on exposure-time snapshots
     - **Impact: 8/10** — watch-time prediction is central to production short-video recommendation

4. **Breaking the Tie: Personalized Reranking for Relevance-Saturated Educational User-Generated Content Search (Quizlet PR)**
   * Affiliation: Quizlet / UCLA — *(Anbang Wu)*
   * Link: [arxiv.org/abs/2612.08491](https://arxiv.org/abs/2612.08491)
   * Venue: AIMLSystems 2026; arXiv preprint, cs.IR (submitted 4 Dec 2026)
   * TL;DR: A personalized LambdaMART reranker over doubled candidate pools lifts Quizlet Search-to-Study by 2.70% in a 5.8M-session randomized test.
   * Key techniques:
     - Deploys personalized LambdaMART on top of strong semantic retrieval for relevance-saturated head queries
     - Retrieves and reranks a candidate pool twice the displayed result set size
     - Offline ablation shows user features are load-bearing; user subject-affinity dominates while the semantic score ranks 32nd
     - Seven-day measurement confirms sustained study-time and engaged-learner gains
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; production case study from Quizlet
     - **Novelty: 5/10** — solid engineering combination of known reranking and user features rather than a new method
     - **Fairness: 6/10** — personalization helps heterogeneous learners; no explicit exposure-fairness analysis
     - **Robustness: 9/10** — large randomized online experiment with a one-week holdover window and offline feature ablation
     - **Impact: 8/10** — concrete production result on a large educational search platform

5. **Theoretical Grounds for Popularity Bias in Two-Tower Models Trained with Cosine-Based Loss (Two-Tower Bias Theory)**
   * Affiliation: Wildberries / Russ — *(Andrey Atamanyuk)*
   * Link: [arxiv.org/abs/2612.08068](https://arxiv.org/abs/2612.08068)
   * Venue: ICDM 2026 Research Track, short paper; arXiv preprint, cs.IR (submitted 4 Dec 2026)
   * TL;DR: Proves sufficient conditions under which cosine-trained two-tower updates inflate popular-item embedding norms and dominate retrieval scores.
   * Key techniques:
     - Derives conditions for embedding updates to be orthogonal to the current vector and therefore monotonically increase its norm
     - Gives explicit popularity-bias guarantees for InfoNCE, asymmetric two-tower architectures and plain SGD on the item side
     - Corrects the common misconception that gradient orthogonality alone implies norm inflation for deep encoders
     - Geometry-first empirical study confirms frequency-norm coupling and the effect of violating each premise
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 8/10** — a clean theoretical account of a widely observed retrieval pathology
     - **Fairness: 9/10** — directly explains popularity bias at the embedding-dynamics level
     - **Robustness: 8/10** — theorem plus controlled experiments that test every stated premise
     - **Impact: 7/10** — ICDM 2026 short paper with practical implications for two-tower recommender training

6. **Revisiting Graph Collaborative Filtering: A Propagator-Conditioned Optimization Perspective (EQUIP)**
   * Affiliation: University of Science and Technology of China / National University of Defense Technology / iFLYTEK AI Research — *(Lingfeng Liu, Hongyu Gu, Ying Sun, Shijin Wang, Chao Wang)*
   * Link: [arxiv.org/abs/2612.09108](https://arxiv.org/abs/2612.09108)
   * Venue: AAAI 2027; arXiv preprint, cs.IR (submitted 4 Dec 2026)
   * TL;DR: Recasts fixed graph propagation as optimization conditioning and yields a parameter-free propagator that improves ranking convergence.
   * Key techniques:
     - Propagator-Conditioned Optimization formulates fixed-propagator CF as low-rank PSD kernel learning over ranking measurements
     - Analyzes expected margins, early row-wise gradient pressure and the geometry of ranking comparisons
     - EQUIP uses prior-neutral inter-type support, sampler-aware exposure normalization and regularized polar equalization without extra trainable parameters
     - Validated on four public benchmarks with better conditioning and weaker exposure-gradient coupling
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 6/10** — [github.com/LingFeng-Liu-AI/EQUIP](https://github.com/LingFeng-Liu-AI/EQUIP): 10-file official AAAI 2027 release with `equip.py`, `train.py`, a Douban-Book dataset and a technical supplement; README explains structure, but there is no LICENSE, requirements file or broad dataset coverage (pushed 5 Dec 2026)
     - **Novelty: 7/10** — reframes propagator design from representation shaping to optimization conditioning
     - **Fairness: 4/10** — exposure-gradient coupling is analyzed, but no demographic or exposure fairness guarantee is claimed
     - **Robustness: 8/10** — four benchmarks, theory-backed design predictions and plug-and-play compatibility
     - **Impact: 7/10** — AAAI 2027 acceptance and a parameter-free drop-in for common graph CF backbones

7. **A Benchmark Suite for Online Learning of Non-Stationary User Preferences in Recommender Systems (NSPB Benchmark)**
   * Affiliation: University of North Carolina at Charlotte — *(Tonmoy Hasan, Wenyu Gao, Razvan Bunescu)*
   * Link: [arxiv.org/abs/2612.10421](https://arxiv.org/abs/2612.10421)
   * Venue: OARS Workshop @ ACM RecSys 2026; arXiv preprint, cs.IR (submitted 9 Dec 2026)
   * TL;DR: Benchmark measures how fast online recommenders detect preference changes, exposing a gap between rating accuracy and tracking ability.
   * Key techniques:
     - Synthetic benchmark with ground-truth preference-change labels covering shifting, broadening and conserving behaviours
     - Real benchmark built from near-duplicate Goodreads book pairs with temporal rating discrepancies as change signals
     - Implementations of eight online Bayesian learners including KF-AF, AROW and BLR variants
     - Metrics separate rating prediction, preference estimation and preference-change detection; strong predictors are not necessarily fast trackers
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/Ton-moy/nonstationary-user-preferences](https://github.com/Ton-moy/nonstationary-user-preferences): 374-file suite with eight learners, configs, synthetic data and a README quickstart; no LICENSE, the larger datasets are hosted on Google Drive and the last push was 19 Jul 2026
     - **Novelty: 6/10** — the evaluation protocol is the contribution rather than a new learner
     - **Fairness: 5/10** — no exposure or demographic fairness dimension; robustness to drift is the main safety axis
     - **Robustness: 8/10** — synthetic ground truth plus a real dataset and eight algorithm implementations
     - **Impact: 6/10** — RecSys workshop benchmark with clear practical value for online evaluation

8. **Soft Curriculum Learning for Optimizing Fresh and Generalized Recommendations (Soft Curriculum)**
   * Affiliation: Google — *(Arnab Bhadury, Siyan Zheng, Anlan Yu, Palaksh Rungta, Jiawei Li, Changping Meng, et al.)*
   * Link: [arxiv.org/abs/2609.35783](https://arxiv.org/abs/2609.35783)
   * Venue: ACM RecSys 2026; arXiv preprint, cs.IR (submitted 9 Sep 2026)
   * TL;DR: In-graph loss annealing replaces data filtering to break popularity feedback loops without starving accelerators.
   * Key techniques:
     - Soft curriculum implemented with loss annealing and in-graph weight adjustments instead of rigid data rejection
     - Dynamic curriculum pacing compatible with continuous training pipelines and stable hardware utilization
     - Evaluated on SASRec, two-tower retrieval and large-scale continuous ranking models
     - Online A/B tests lift overall satisfaction and fresh-content consumption without throughput degradation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository is linked from the paper
     - **Novelty: 7/10** — makes curriculum learning practical for industrial continuous-training systems
     - **Fairness: 7/10** — explicitly targets head-item feedback loops and long-tail/fresh-content exposure
     - **Robustness: 8/10** — three model families plus live A/B tests with no throughput regression
     - **Impact: 9/10** — RecSys 2026 industrial paper with direct short-video platform deployment

---

### Papers December 11

*Friday, December 11, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read “Showing new listings for Friday, 11 December 2026” (cs.IR 8 new / 10 cross / 12 replacement; cs.AI 89 new, cs.LG 116 new, cs.CL 64 new), so the strict 24-hour window was live and on-topic. Ten strictly on-topic, genuinely new recommendation papers surfaced — above the 5-paper floor, so no fallback / `date_list` was needed — all verified absent from the 1,200-ID master dedup set (README + docs indexes + monthly archives). WebSearch corroborated the day’s set; generic RAG, dense retrieval, agent-memory, clinical-retrieval and non-recommendation ranking work were excluded. **1 is open-source**: How to Train Your Recommender / 2612.16045 (6/10, anonymous 4open.science release containing all model code, hyperparameters and preprocessed datasets), so By Opensource goes 300 -> 301; the 30-leaf mindmap adds it under Feature Quality & Safety and drops EvoUSR (8/10), with all three layers surviving (Decision 13 / Representation 13 / Feature 4). Objective vs. Subjective / 2612.14174 resurfaced as a replacement submission and got an `[Also published on 2026-12-11]` side note with `re-hit: 1`. Housekeeping archives `### Papers November 30`, leaving Dec 1 - Dec 11 date sections in reverse chronological order.*

1. **One Model, Two Query Worlds: Unifying Keyword and Natural-Language Query Understanding at NetEase Cloud Music (OneModel)**
   * Affiliation: NetEase Cloud Music / Zhengzhou University — *(Huiyun Liu, Zhongtian Hua, Cuirong Sun, Hanrui Wang, Zhongqian Xie)*
   * Link: [arxiv.org/abs/2612.16518](https://arxiv.org/abs/2612.16518)
   * [Also published on 2026-12-15] — re-hit: 1
   * Venue: arXiv preprint, cs.IR (submitted 10 Dec 2026; announced 11 Dec 2026)
   * TL;DR: A self-hosted 4B generative model unifies keyword parsing and natural-language music search, with field-isolated GRPO optimizing expansion tokens against live retrieval without drifting core parsing.
   * Key techniques:
     - Single structured schema covers intent, structured constraints, core keywords and multi-path semantic expansion for both Main Search and MusicMind
     - Bidirectional alignment synthesizes verified expansion labels for broad keyword queries and gates MusicMind retrieval with Main Search consumption priors
     - Music-domain continual pretraining with a probe-guided curriculum upweights hard examples and downweights suspected annotation noise
     - Field-isolated GRPO masks policy/KL updates to expansion tokens, rewards post-search consumption from the live index and applies a core-parsing drift penalty; intent accuracy 87.63 -> 93.20%, consumption coverage 13.68 -> 19.65%, live CTR +0.32% at ~200ms
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — field-isolation is a clean answer to the RL-vs-parsing conflict in unified query understanding
     - **Fairness: 2/10** — no group or exposure fairness analysis; long-tail entity gains are reported only as accuracy
     - **Robustness: 9/10** — offline and online A/B on two production interfaces, explicit drift guardrail and latency budget
     - **Impact: 8/10** — deployed generative search model with 19% relative consumption lift and 1-2s -> ~500ms latency cut

2. **From Stable Semantics to Fine-grained Signals: Hierarchical Semantic Residual Learning for Scalable, Robust and Predictable Recommendation (HSRL)**
   * Affiliation: Meta — *(Yue Zhang, Jingyi Guan, Fei Jia, Hangjun Xu, Yucheng Liu, Vinodh Kumar Sunkara, Parsa Saadatpanah, Vijay Pappu)*
   * Link: [arxiv.org/abs/2612.15929](https://arxiv.org/abs/2612.15929)
   * Venue: arXiv preprint, cs.AI (submitted 10 Dec 2026; announced 11 Dec 2026)
   * TL;DR: Coarse semantic tiers provide a stable prediction anchor while regularized lightweight residual tiers absorb volatile fine-grained signals, improving Meta ads retrieval and ranking under a predictability metric.
   * Key techniques:
     - Coarse-to-fine semantic hierarchy (e.g. department -> category -> subcategory -> material) with high-capacity shared computation at the stable tier
     - Within residual tiers a distilled lightweight proxy of the coarse model interacts with the fine module, preventing gradient domination so genuine residuals are learned
     - Tier-aware signal regularization quarantines volatile short-term IDs in late tiers with strong feature dropout
     - Hybrid semantic clustering plus learning-based K-means caps compute clusters, sharing expensive computation; A/A variance on semantically identical ads measures predictability
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (internal Meta system, no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — the distilled proxy inside residual tiers and A/A-variance predictability objective go beyond standard multi-tower ensembles
     - **Fairness: 2/10** — advertiser-perceived predictability is discussed, but no group or provider exposure audit
     - **Robustness: 9/10** — offline and online A/B at retrieval and ranking stages, with explicit stability, cold-start and CPU/GPU accounting
     - **Impact: 9/10** — production-validated general framework at Meta ads scale addressing scaling, sparsity and instability together

3. **RoLGaL: Robust Learning for CVR Prediction via Guardrail-Guided Labeling (RoLGaL)**
   * Affiliation: Meta — *(Xiaoli Gao, Qiuping Xu, Amir Roshankar, Rong Jin)*
   * Link: [arxiv.org/abs/2612.15876](https://arxiv.org/abs/2612.15876)
   * Venue: AdKDD 2026 workshop at KDD 2026; arXiv preprint, cs.LG / cs.IR (submitted 9 Dec 2026; announced 11 Dec 2026)
   * TL;DR: Denoised adjusted labels are confined to an auxiliary head of a shared-bottom CVR model, hardening continual training against non-stationary label noise without touching serving calibration or latency.
   * Key techniques:
     - One-step diffusion-style probabilistic relaxation produces soft denoised targets from observed binary conversion labels
     - Guardrail judgment compares the recovered label with a frozen-checkpoint prediction in log-odds; risky samples fall back to the guardrail label
     - K parallel auxiliary heads with different sensitivities feed an averaged auxiliary loss, while the primary head trains on raw labels
     - Auxiliary heads are discarded at serving: +0.25% AUC / -0.55% LogLoss on Criteo, +0.31% / +0.34% AUC at 1% / 5% injected noise, +0.23% live revenue metric and deployment on 10+ production models
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — decoupling robustness from calibration via an auxiliary-only denoising head is a pragmatic, well-scoped design
     - **Fairness: 2/10** — no demographic or exposure fairness analysis; label noise is treated as a systems problem
     - **Robustness: 9/10** — chronological streaming evaluation, noise stress tests, guardrail ablation and live A/B across 10+ models
     - **Impact: 9/10** — AdKDD 2026 with statistically significant production revenue lift and large-scale rollout

4. **Fill in the Blanks: Efficient Cloze-Based User Profiling for Personalized Recommendation (ClozeRec)**
   * Affiliation: Nanyang Technological University — *(Hongren Wang, Tianjun Wei, Yingpeng Du, Jie Zhang)*
   * Link: [arxiv.org/abs/2612.16498](https://arxiv.org/abs/2612.16498)
   * Venue: AAAI 2027; arXiv preprint, cs.IR (submitted 10 Dec 2026; announced 11 Dec 2026)
   * TL;DR: Free-form LLM user profiles are distilled into a finite cloze-template base, and a tiny RL policy selects which templates to fill, cutting RL rollout cost by over 160x while beating free-form baselines.
   * Key techniques:
     - Iteratively distills and merges LLM-written free-form profiles into a saturated domain-aware base of K cloze templates (K=15 MovieLens, K=20 Amazon Books)
     - A 1.97M-parameter MLP policy trained with GRPO emits binary masks over dimensions, rewarded by a frozen LLM ranker's NDCG plus a bilateral range penalty
     - Tree-attention rollout merges all sampled masks sharing template prefixes into one forward pass instead of B separate generations
     - Slot-only inference decodes just the short filled values, avoiding autoregressive generation and HBM-bound communication overhead
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract or GitHub search; PDF HTML conversion unavailable)
     - **Novelty: 9/10** — the form-free-not-semantic-free insight plus tree-attention GRPO rollout is a genuinely new efficiency axis for LLM recommenders
     - **Fairness: 2/10** — no fairness or exposure analysis
     - **Robustness: 7/10** — two benchmarks and template saturation evidence, but the fixed template base may cap expressiveness outside profiled domains
     - **Impact: 8/10** — AAAI 2027 acceptance with large training/inference savings and better accuracy than state-of-the-art profiling

5. **Let the Weak Judge: Annotation-Free Process Rewards for Multimodal E-commerce Relevance (WISE-GRPO)**
   * Affiliation: Shanghai Jiao Tong University / Xiaohongshu — *(Hongjie Zheng, Jiahao Chao, Zhiqiang Liu, Yan Shao, Jilong Wang, Shi Qiu, Yang Luo, Ping Yi)*
   * Link: [arxiv.org/abs/2612.16666](https://arxiv.org/abs/2612.16666)
   * Venue: arXiv preprint, cs.AI / cs.IR / cs.LG (submitted 10 Dec 2026; announced 11 Dec 2026)
   * TL;DR: An annotation-free process reward judges each reasoning prefix by whether a weak-model committee can recover the ground-truth label from its evidence, suppressing forced associations in multimodal relevance GRPO.
   * Key techniques:
     - At each intermediate step the policy's upfront answer is masked and an independent weak-model committee continues from the prefix
     - Reward is granted only when the committee recovers the true label, so evidence recoverability rather than surface form drives credit
     - Answer-first policy and think-first evaluator prevent answer leakage; progressive weights emphasise late integrative decisions
     - Best accuracy in all eight settings (four benchmarks x two backbones), +1.5 to +4.8 points over outcome-only GRPO; vLLM rollout with group size 8
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — evidence-recoverability as a free process reward neatly sidesteps step-level annotation cost
     - **Fairness: 2/10** — no fairness audit; relevance-label noise is not analysed
     - **Robustness: 8/10** — two backbones, four benchmarks and leakage controls, though ~3.7x wall-clock of outcome-only GRPO
     - **Impact: 7/10** — practical relevance-ranking recipe for e-commerce, still an unrefereed preprint

6. **Open-Ended Autonomous Model Research for Recommendation Systems (RECTHRY)**
   * Affiliation: Google — *(Ziqi Chen, Mohamed Hammad)*
   * Link: [arxiv.org/abs/2612.16576](https://arxiv.org/abs/2612.16576)
   * Venue: NeurIPS 2026 Autonomous Machine Learning Research workshop; arXiv preprint, cs.AI / cs.LG (submitted 10 Dec 2026; announced 11 Dec 2026)
   * TL;DR: A hypothesis-driven autonomous agent searches recommender model designs in three tiers and batch-parallel trials, beating LLM agents on two sequential-retrieval benchmarks and improving a production model.
   * Key techniques:
     - Explicit hypotheses, ideas and executable candidates replace scalar search signals, so a noisy score cannot kill a promising idea
     - Hypothesis Manager maintains bounded active hypotheses with safeguard rules (single failures do not archive, implementation failures stay at candidate tier)
     - Four structured operators (Explore, Refine, Compose, Tune) propose coordinated batches evaluated in parallel by sandboxed coding subagents
     - Shared lineage graph links trial outcomes across tiers for interpretable, human-steerable cross-round reasoning; 250 trials per benchmark
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — hypothesis-as-search-signal with a lineage graph is a distinct alternative to score-driven MLE agents
     - **Fairness: 1/10** — no fairness or exposure considerations
     - **Robustness: 7/10** — three benchmarks with 250 trials each plus a production application, but offline metrics remain noisy
     - **Impact: 7/10** — Google workshop paper demonstrating real autonomous recsys model iteration

7. **HydraLTV: Heterogeneous Behavior-Conditioned Diffusion for Lifetime Value Prediction in Ride-Hailing Platforms (HydraLTV)**
   * Affiliation: Hong Kong University of Science and Technology (Guangzhou) / Independent Researcher / University of Macau — *(Chenyu Lu, Zhihui Li, Song Zhang, Liqiang Dong, Yingbing Wu, Ningning Ding)*
   * Link: [arxiv.org/abs/2612.16191](https://arxiv.org/abs/2612.16191)
   * Venue: AAAI 2027; arXiv preprint, cs.AI / cs.LG (submitted 10 Dec 2026; announced 11 Dec 2026)
   * TL;DR: A heterogeneous context encoder aligns intra-user and inter-user behaviours while a hurdle-gated increment diffusion head models multi-horizon LTV as a monotonic non-negative trajectory.
   * Key techniques:
     - User-centred heterogeneous context graph over POI, temporal and spatial nodes, plus a conditional user-user graph of comparable users, built once and cached
     - Encoder aligns cross-grained intra-user behaviours with inter-user similarities for unified representations
     - Hurdle gate separates active from inactive horizons; denoiser models joint distribution of non-negative increments so predictions stay monotonic
     - Sensitivity analysis over neighbour count and diffusion grid; 4.1% average NMAE reduction over strongest baseline on two real-world datasets
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — behaviour-conditioned diffusion with hurdle-gated monotone multi-horizon increments is new to LTV prediction
     - **Fairness: 2/10** — no group or provider fairness analysis
     - **Robustness: 8/10** — two real-world datasets and explicit sensitivity to inference configuration, though platform-specific data
     - **Impact: 7/10** — AAAI 2027 with direct relevance to long-term user-value optimisation in ride-hailing

8. **CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation (CUPA)**
   * Affiliation: Jilin University / JD.COM — *(Ke Chen, Kai Wang, Boning Xu, Yi Mao, Xin Zhu, Jie He, Zhangang Lin, Ching Law, Xiaosong Han)*
   * Link: [arxiv.org/abs/2612.16098](https://arxiv.org/abs/2612.16098)
   * Venue: arXiv preprint, cs.AI / cs.LG (submitted 10 Dec 2026; announced 11 Dec 2026)
   * TL;DR: CUPA turns advertiser-side rebate targeting into a direct uplift objective, using LLM-written counterfactual response profiles and doubly robust residuals as dense behavioural supervision.
   * Key techniques:
     - Direct post-incentive response-uplift decomposition trains separate response and uplift heads, making the treatment effect an explicit target
     - An LLM reasons about each advertiser under incentivized and non-incentivized scenarios to build paired counterfactual response profiles
     - Pairwise LLM preferences are refined by factual residuals from a cross-fitted doubly robust score for behaviourally grounded supervision
     - Evaluated on 1,074,601 industrial records and IHDP with ground-truth treatment effects; best uplift ranking among compared methods
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — advertiser-side incentive uplift with LLM counterfactual profiles extends well beyond consumer-coupon work
     - **Fairness: 3/10** — incentive allocation equity is not audited, though the treatment-effect framing is relevant to it
     - **Robustness: 8/10** — million-scale industrial data plus a semi-synthetic benchmark with known effects and cross-fitted scoring
     - **Impact: 7/10** — large-scale deployed-style advertiser incentive setting, but no venue acceptance stated

9. **How to Train Your Recommender: Ensuring Long-term Fairness (How to Train Your Recommender)**
   * Affiliation: Deakin University — *(Tahsin Alamgir Kheya, Thommen George Karimpanal, Mohamed Reda Bouadjenek, Sunil Aryal)*
   * Link: [arxiv.org/abs/2612.16045](https://arxiv.org/abs/2612.16045)
   * Venue: arXiv preprint, cs.IR / cs.AI (submitted 10 Dec 2026; announced 11 Dec 2026)
   * TL;DR: A temporal, category-aware fairness constraint is built into RL-based recommenders to control both consumer- and provider-side exposure as bias compounds over the interaction trajectory.
   * Key techniques:
     - Formulates fairness dynamically, penalizing biased category exposure as the recommendation policy evolves instead of a static one-shot correction
     - Constraint jointly covers consumer and provider sides, multi-valued sensitive attributes and item categories
     - Integrated directly into reinforcement-learning recommenders so long-term relevance and fairness are optimized together
     - Evaluation on ML100K, ML1M and a curated genre-enhanced LastFM1K across several models; genre-enhanced dataset released for category-aware fairness research
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 6/10** — [anonymous.4open.science/r/how_to_train_your_recommender-D344](https://anonymous.4open.science/r/how_to_train_your_recommender-D344/README.md) advertises all model code, hyperparameters and preprocessed datasets; anonymous double-blind release limits permanence and documentation, matching the SAGE-PAIR 6/10 precedent
     - **Novelty: 7/10** — category-aware temporal constraint on RL recommenders closes a real gap between consumer- and provider-side temporal fairness
     - **Fairness: 10/10** — exposure fairness over the full recommendation trajectory is the central contribution
     - **Robustness: 7/10** — three datasets and several backbones with explicit assumption and harm statements, though offline-only
     - **Impact: 6/10** — solid fairness infrastructure with released data, but no venue acceptance or deployed validation

10. **Beyond Asset Recurrence: Transition-Specific Evaluation for Signed Next-Basket Recommendation (Signed Next-Basket)**
   * Affiliation: National Taiwan University / National Institute of Informatics — *(Ji-Yuan Lo, Chung-Chi Chen)*
   * Link: [arxiv.org/abs/2612.16568](https://arxiv.org/abs/2612.16568)
   * Venue: arXiv preprint, cs.IR (submitted 10 Dec 2026; announced 11 Dec 2026)
   * TL;DR: A diagnostic shows that signed next-basket systems can look strong on all-target recall while merely repeating buy actions on familiar assets, and proposes transition-specific metrics.
   * Key techniques:
     - Studies a five-day broker-branch cohort where 99.70% of targets are previously seen assets but 44.85% switch their last recorded side
     - Shows all-target and switch-target signed recall rank systems very differently (Kendall tau = -0.200, 95% CI [-0.333, -0.111]); 3 of 4 strongest all-target systems fall below Random on switches
     - Retrieval-direction decomposition localises the deficit to side assignment after a switch asset is retrieved
     - Recommends reporting all-target, continuation and switch recall together with switch-asset retrieval and conditional direction accuracy
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — sign transitions expose an evaluation blind spot invisible to standard next-basket metrics
     - **Fairness: 2/10** — no demographic fairness analysis; the concern is evaluation validity
     - **Robustness: 8/10** — bootstrap confidence intervals, stricter target definitions and an entity-preserving null across ten systems
     - **Impact: 6/10** — sharp diagnostic protocol for financial recommendation, but a single five-day cohort and no proposed model

---

### Papers December 10

*Thursday, December 10, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read “Showing new listings for Thursday, 10 December 2026” (cs.IR 11 new / 11 cross / 7 replacement; 761 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window was live and on-topic. Six strictly on-topic, genuinely new recommendation papers surfaced — above the 5-paper floor, so no fallback / `date_list` was needed — all verified absent from the 1,269-ID master dedup set (README + docs indexes + monthly archives). WebSearch corroborated the day’s set; generic RAG, dense retrieval, patent-search agents and non-recommendation ranking work were excluded. **0 are open-source**: Title-Style Exposure advertises `github.com/devinfenn/AAAI2027`, but the repo holds an empty README and no code, so By Opensource stays at 300 and the 30-leaf mindmap is unchanged (Decision 12 / Representation 12 / Feature 6). LTV-GPT / 2612.11153 resurfaced as a replacement submission and got an `[Also published on 2026-12-10]` side note with `re-hit: 1`. Housekeeping archives `### Papers November 29`, leaving Nov 30 - Dec 10 date sections in reverse chronological order.*

1. **Do Re-ranking Weights Selected on Interaction Logs Respect an Accuracy Budget? Evidence from KuaiRec (KuaiRec Re-ranking Audit)**
   * Affiliation: University of Maine at Presque Isle — *(Zhe Dong)*
   * Link: [arxiv.org/abs/2612.13864](https://arxiv.org/abs/2612.13864)
   * Venue: arXiv preprint, cs.IR / cs.LG (submitted 8 Dec 2026; announced 10 Dec 2026)
   * TL;DR: On KuaiRec\u2019s nearly fully observed matrix, diversity/calibration weights tuned on logged feedback break a 2% NDCG@10 accuracy budget far more often than weights tuned on full feedback.
   * Key techniques:
     - Uses the near-complete 1,411-user \u00d7 3,327-video KuaiRec matrix as a ground-truth check on offline re-ranker tuning
     - Picks the \u03bb maximising diversity among liked items subject to a 2% NDCG@10 loss for 14 recommenders with MMR or calibrated re-ranking, checked over 100 held-out user splits
     - Log-tuned weights exceed the budget in 38% of checks and double it in 23%, versus 20% and 5% with full feedback; positive-play models reach 56% twofold excess
     - Uniform 1% subsamples rank base models well (Kendall\u2019s \u03c4 = 0.79 for NDCG) yet misjudge the sign of a re-ranker\u2019s NDCG effect in 28% of comparisons
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — reframes an ordinary \u03bb-tuning step as an identification problem with a measurable, hidden accuracy cost
     - **Fairness: 7/10** — exposes systematic mis-specification for users absent from logs and for longer-video items, but is not a group-fairness audit
     - **Robustness: 8/10** — 14 recommenders, two re-rankers, 100 splits, duration-adjusted labels and subsample diagnostics on one near-complete platform matrix
     - **Impact: 7/10** — directly useful offline-evaluation guidance, though an unrefereed single-platform preprint

2. **A Text-Attentive GCN for Scholarly Paper Recommendation on the AMiner Citation Network (Text-Attentive GCN)**
   * Affiliation: BPIT, GGSIPU — *(Naman Chawla, Rachna Jain)*
   * Link: [arxiv.org/abs/2612.13931](https://arxiv.org/abs/2612.13931)
   * Venue: arXiv preprint, cs.IR (submitted 8 Dec 2026; announced 10 Dec 2026)
   * TL;DR: A citation/co-author GCN fused with a TF-IDF text-attention branch ranks papers by cosine similarity in a cluster-supervised embedding space.
   * Key techniques:
     - Builds a paper graph from shared authors and citations, with TF-IDF abstract features and bibliographic metadata per node
     - GCN encodes relational structure while a text-attention branch reweights abstract terms; outputs are fused into one paper embedding
     - Trains on k-means pseudo-labels because the AMiner subset has no human relevance judgements; ranks by embedding cosine similarity
     - Reports 92.2% pseudo-label validation accuracy, MRR 0.902, NDCG 0.927 and AUC-ROC 0.882 on a ~10k-paper random subset
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 5/10** — conventional GCN-plus-attention fusion with cluster pseudo-labels; the main contribution is pipeline integration
     - **Fairness: 2/10** — no exposure, popularity or demographic fairness analysis
     - **Robustness: 5/10** — proxy relevance definition, random subset instead of the full 629k-paper network, and no human judgement or user study
     - **Impact: 4/10** — incremental scholarly-recommendation baseline without a venue acceptance or deployment evidence

3. **Objective vs. Subjective Content Understanding: Quantifying the Gap Between World Knowledge in Foundation Models And User Behavior For Short-Video Engagement Forecast (Objective vs. Subjective)**
   * Affiliation: Meta — *(Hao Yu, Yuanfeng Li, Zhenheng Yang, Yang Gao, Chenghui Yu, Robert Jing, Matt Neal, Jianyu Wang, Rui Luo, Jagadish Ramamurthy, Hongyu Xiong, Max (Xiangjun) Fan, Adam (Yang) Song, Lars Backstrom, Fei Sha)*
   * Link: [arxiv.org/abs/2612.14174](https://arxiv.org/abs/2612.14174)
   * Venue: WSDM 2027; arXiv preprint, cs.IR (submitted 9 Dec 2026; announced 10 Dec 2026)
   * TL;DR: Frozen foundation-model content embeddings systematically under-read subjective user behaviour, with end-to-end behavioural tuning winning until roughly one hour of early engagement arrives.
   * Key techniques:
     - Makes the cold-start/generative-retrieval assumption explicit: multimodal semantic IDs from frozen encoders are treated as a proxy for interaction-derived knowledge
     - Task 1 predicts lifetime engagement rates on a graded ladder of subjective signal, comparing a learned head over frozen embeddings with end-to-end fine-tuning
     - End-to-end adaptation wins consistently; the gap is largest for the smallest backbone and narrows only partially as encoders scale from 2B to 8B
     - Task 2 autoregressively forecasts first-24-hour engagement-intensity trajectories and locates the crossover: objective knowledge is worth at most about one hour of early traffic
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — converts a widely assumed semantic/behavioural equivalence into two quantified tasks with an explicit time crossover
     - **Fairness: 5/10** — discusses distribution policy and whose behaviour defines relevance, but reports no group-level exposure or demographic audit
     - **Robustness: 8/10** — large-scale short-video data, multiple backbone sizes and both lifetime and trajectory forecasting, though from a single platform
     - **Impact: 8/10** — WSDM 2027 result from Meta that directly challenges frozen-encoder semantic IDs and cold-start retrieval design
   * [Also published on 2026-12-11] — re-hit: 1

4. **Auditing Title-Style Exposure Shifts in LLM Recommenders with Item Title Generation (Title-Style Exposure)**
   * Affiliation: Chang\u2019an University / Xidian University — *(Jie Zhao, Dengwei Feng, Ziyu Guan, Cai Xu)*
   * Link: [arxiv.org/abs/2612.14249](https://arxiv.org/abs/2612.14249)
   * Venue: AAAI 2027; arXiv preprint, cs.IR (submitted 9 Dec 2026; announced 10 Dec 2026)
   * TL;DR: Title-generating LLM recommenders systematically amplify or suppress title-style groups, and popularity cannot explain most of the shift.
   * Key techniques:
     - Builds style groups from POS patterns, syntactic structures and learned style embeddings
     - Measures divergence of generated item distributions from convex mixtures of user-history and item-pool references
     - Quantifies group-level amplification/suppression across grouping granularities and rank bands
     - Three Amazon domains show persistent shifts under all three style representations, strongest at rank 1 but not monotonically decaying; ground-truth style composition is no closer to outputs than the references
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — [github.com/devinfenn/AAAI2027](https://github.com/devinfenn/AAAI2027) is advertised in the paper but contains only an empty README (zero files of code), so there is nothing reproducible to score
     - **Novelty: 8/10** — first systematic audit of surface-form title style as an exposure channel in title-generating recommenders
     - **Fairness: 9/10** — exposure disparity is the central object of study, with reference-distribution controls and a popularity explanation test
     - **Robustness: 7/10** — three style representations, three domains, multiple granularities and rank bands, but audit-only with no mitigation
     - **Impact: 8/10** — AAAI 2027 acceptance and a concrete auditing protocol for generative recommenders that use item titles as identifiers

5. **Geometric Signatures of Compounding Error in Sequential Recommendation (Geometric Compounding Error)**
   * Affiliation: Independent Researcher — *(Pervez Shaik)*
   * Link: [arxiv.org/abs/2612.14596](https://arxiv.org/abs/2612.14596)
   * Venue: arXiv preprint, cs.IR / cs.LG (submitted 9 Dec 2026; announced 10 Dec 2026)
   * TL;DR: Autoregressive feedback loops push sequential-recommender hidden states off the clean activation manifold, and trajectory-level Ollivier\u2013Ricci curvature makes the divergence measurable.
   * Key techniques:
     - Replaces observed items with counterfactual alternatives to compare clean continuations with autoregressively generated ones
     - Tracks bending energy, straightness, distance from clean states and manifold detour ratios across three Amazon Reviews categories
     - Extends Ollivier\u2013Ricci curvature from static item neighbourhoods to distributions of counterfactual rollout endpoints via Wasserstein-1 transport
     - Trajectory curvature is negative on average in all three domains; recent-history static curvature predicts less expansive dynamics in two of them
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — transports a geometric curvature tool from static graphs to autoregressive recommendation rollouts
     - **Fairness: 2/10** — no bias, exposure or demographic analysis
     - **Robustness: 6/10** — three domains with explicit limitations, but the paper states the geometry is not causally isolated as the cause of retrieval failure
     - **Impact: 6/10** — useful stability diagnostic for sequential recommenders, without a mitigation or deployed validation

6. **Learning-Free Attribute Hypergraphs for Relational Retrieval (Attribute Hypergraphs)**
   * Affiliation: Keio University / Dai Nippon Printing Co., Ltd. — *(Tsuyoshi Yamashita, Andrew Shin, Kunitake Kaneko)*
   * Link: [arxiv.org/abs/2612.15128](https://arxiv.org/abs/2612.15128)
   * Venue: arXiv preprint, cs.IR; submitted to IEEE Access (submitted 9 Dec 2026; announced 10 Dec 2026)
   * TL;DR: Shared-attribute hypergraphs with weighted random walk, one-step transition or BM25 match or beat trained GNNs in patent, book and location retrieval without any training.
   * Key techniques:
     - Models items as hypergraph vertices joined by shared terms, classification codes, applicants, citations, readers, tags or visitors
     - Ranks candidates by weighted random walk with restart, its exact one-step transition, or BM25; nothing is trained and only a few settings are tuned
     - Matches supervised-GNN recall on 164,075 Japanese patents, beats LightGCN by 4.5 Recall@20 points on Goodbooks and reaches 18.5% on Gowalla versus LightGCN\u2019s 18.3%
     - PubMed citation recommendation gives the boundary: GraphSAGE leads by 7.2 points for new papers with only vocabulary links, still by 4.7 with half their citations
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (only a third-party Goodbooks dataset link; no implementation repo in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — systematic head-to-head case for untrained hypergraph scoring as a GNN replacement across relational retrieval tasks
     - **Fairness: 3/10** — no demographic or exposure fairness audit; the work is about train-free ranking quality
     - **Robustness: 8/10** — four domains including an explicit negative result and confidence intervals, with only a few tuned hyperparameters
     - **Impact: 7/10** — practical zero-training option for dynamic catalogues, but still an unrefereed submission

---

### Papers December 9

*Wednesday, December 9, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read “Showing new listings for Wednesday, 9 December 2026” (cs.IR 9 new / 10 cross / 11 replacement; 1,167 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window was live and on-topic. Five strictly on-topic, genuinely new recommendation papers surfaced — exactly at the 5-paper floor, so no fallback / `date_list` was needed — all verified absent from the 1,264-ID master dedup set (README + docs indexes + monthly archives). WebSearch corroborated the day's set; generic RAG, dense retrieval, agent-memory and non-recommendation ranking work were excluded. **2 are open-source**: RecScale / 2612.12107 (9/10, Apache-2.0 348-file HSTU/Mamba-2 scaling release) and EvoUSR / 2612.13269 (8/10, MIT 50-file evolution-plus-distillation package), so By Opensource goes 298 -> 300; the 30-leaf mindmap adds both and drops BPBC and LPR-Diff (both 7/10), with all three layers surviving (Decision 12 / Representation 12 / Feature 6). GRAM-RR / 2612.12974 (WSDM 2027, JD.COM) is the strongest industrial result with a live 5%-traffic A/B test. Shopee AR Re-ranking / 2612.04447 resurfaced as a replacement submission and its existing entry was bumped to `re-hit: 2` with a second `[Also published on 2026-12-09]` side note. No archive move was needed: the oldest README section is Nov 29, exactly 10 days before today.*

1. **GRAM-RR: Generative Rationale Alignment for Multi-Intent Retrieval and Ranking in E-commerce Search (GRAM-RR)**
   * Affiliation: JD.COM — *(Chunyuan Yuan, Chong Zhang, Wei Pan, Xiaoyu He, Ming Pang, Changping Peng, Law Ching)*
   * Link: [arxiv.org/abs/2612.12974](https://arxiv.org/abs/2612.12974)
   * Venue: WSDM 2027; arXiv preprint, cs.IR / cs.AI / cs.CL (submitted 8 Dec 2026; announced 9 Dec 2026)
   * TL;DR: Reward-aligned reasoning is distilled into continuous latent intents that replace semantic-ID beam decoding and drive parallel retrieval plus ranking in one student objective.
   * Key techniques:
     - Continuous latent intent generation replaces discrete Semantic ID decoding, retaining fine-grained item semantics lost to finite codebooks
     - Reward-aligned Chain-of-Thought supervision distills behavior-grounded rationale signals into intent states during training
     - Fast-Thinking Inference skips explicit CoT and ID generation, emitting multiple category-anchored intent embeddings for parallel retrieval and downstream ranking
     - Coverage-redundancy analysis selects N=4 serving branches; nine-day 5%-traffic A/B gives +0.32% impressions, +0.30% CTR, +0.51% CPC and +1.15% ad revenue, all p<0.05
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; proprietary JD.COM search-advertising system, no repo in abstract, PDF or GitHub search
     - **Novelty: 8/10** — swaps discrete SID autoregression for continuous multi-intent states while unifying rationale learning, retrieval and ranking in a single student
     - **Fairness: 4/10** — ethical section acknowledges exposure, position, popularity and commercial bias in logged behavior, but no debiasing or group-level audit is reported
     - **Robustness: 8/10** — offline benchmarks plus a live randomized nine-day A/B test, but a single search-advertising domain and one marketplace
     - **Impact: 9/10** — WSDM 2027 acceptance and statistically significant deployed revenue gains make it a strong industrial generative-retrieval reference

2. **RecScale: Stack Less, Loop More for Parameter-Efficient Scaling in Sequential Recommendation (RecScale)**
   * Affiliation: University of Illinois Chicago / Amazon / Stanford University — *(Yuqing Liu, Huiyuan Chen, Jingru Cheng, Geo Zhang, Philip S. Yu)*
   * Link: [arxiv.org/abs/2612.12107](https://arxiv.org/abs/2612.12107)
   * Venue: arXiv preprint, cs.IR; cross-listed cs.LG (submitted 7 Dec 2026; announced 9 Dec 2026)
   * TL;DR: Recursive parameter sharing with depth-specific low-rank adapters cuts sequential-recommender encoder parameters by up to 87.5% at matched effective depth while keeping NDCG@10 nearly flat.
   * Key techniques:
     - A small bank of K shared encoder blocks loops R times to reach effective depth 16 without 16 independent block parameter sets
     - Depth-specific low-rank adapters restore depth-dependent transformations that strict weight sharing cannot express
     - Instantiated on both attention-based HSTU and state-space Mamba-2 encoders; model-loop versus layer-loop ordering is analyzed
     - Four Amazon benchmarks: at depth 16, two shared blocks plus adapters give -0.94% average NDCG@10 for HSTU and +1.50% for Mamba-2 with at least 57.7% / 59.0% encoder parameter reductions
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — [github.com/KevinC2015/RecScale](https://github.com/KevinC2015/RecScale): Apache-2.0, 348 files / 127 Python modules with gin configs for all four Amazon datasets, README, assets and tests; pushed 26 Oct 2026 before the paper, raw datasets prepared externally
     - **Novelty: 8/10** — cleanly separates computational depth from independent parameterization for sequential recommenders and quantifies the sharing-versus-specialization frontier
     - **Fairness: 3/10** — no exposure, popularity or demographic fairness audit; the objective is parameter efficiency
     - **Robustness: 8/10** — four public datasets, two architecturally distinct backbones, multiple depths, adapter ranks and loop strategies; no online industrial deployment
     - **Impact: 8/10** — directly actionable scaling recipe for HSTU/Mamba-2 industrial rankers with 57-88% encoder parameter savings

3. **FUSE: From Discrete to Continuous Attribute Unlearning in Recommender Systems (FUSE)**
   * Affiliation: Hangzhou Dianzi University / Zhejiang University — *(Yuyuan Li, Kaixiang Li, Xiaohua Feng, Junjie Fang, Jiaming Zhang, Bowen Li, Tianyu Du, Qiang Zhao)*
   * Link: [arxiv.org/abs/2612.12929](https://arxiv.org/abs/2612.12929)
   * Venue: AAAI 2027 (extended version); arXiv preprint, cs.IR (submitted 8 Dec 2026)
   * TL;DR: A geometric unlearning framework removes both discrete and continuous sensitive attributes from user representations without destroying the embedding geometry that supports ranking.
   * Key techniques:
     - Unifies attribute unlearning for categorical and continuous sensitive attributes under one geometric formulation
     - Suppresses attribute-induced local geometry to break implicit functional mappings that recover continuous attributes from embeddings
     - Preserves the geometry underlying original recommendation ranking to limit representation distortion and utility loss
     - Four real-world datasets; AAAI 2027 extension with appendices A-D, 15 pages, 5 figures and 12 tables
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (abstract, PDF, GitHub repository and author-page search contain no implementation)
     - **Novelty: 8/10** — first unified treatment of continuous and discrete attribute unlearning that targets functional recoverability rather than class separability
     - **Fairness: 9/10** — privacy and attribute-inference fairness are the central objectives, with an explicit unlearning-effectiveness versus recommendation-utility trade-off
     - **Robustness: 7/10** — four real-world datasets and compatibility with discrete unlearning, but no cross-domain transfer or adversarial adaptive attack study
     - **Impact: 7/10** — AAAI 2027 acceptance and a practical route to GDPR-style attribute removal outside the discrete-attribute case

4. **EvoUSR: Self-Evolving Expert Teachers for Low-Resource User Simulation in Recommender Systems (EvoUSR)**
   * Affiliation: HiThink Research / Beijing Jiaotong University — *(Chenghao Yang, Junyi Bian, Haipang Wu, Qiang Wang, Jitao Sang)*
   * Link: [arxiv.org/abs/2612.13269](https://arxiv.org/abs/2612.13269)
   * Venue: arXiv preprint, cs.IR (submitted 8 Dec 2026)
   * TL;DR: Scarce real feedback is spent on self-rewriting executable decision rules for a frozen LLM teacher, whose distilled labels then train a lightweight user simulator.
   * Key techniques:
     - Rewrites whole rule sets from the full prediction context instead of filtering individual LLM labels one real label at a time
     - Screens each rewrite by executing it and counting repaired versus newly introduced errors on limited validation feedback
     - Frozen expert teacher labels 10,000 unlabeled scenarios; a Qwen3.5-2B student is distilled on those labels without seeing target choices
     - UserMirrorer-eval: 6,400 scenarios across 11 domains; teacher 49.41% macro accuracy (+1.87 points) and student 42.13% (+0.77 points over matched-teacher distillation)
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/chenghaoYang/evousr](https://github.com/chenghaoYang/evousr): MIT, 50 files / 23 Python modules with pyproject, docs, tests and separate evolution and distillation packages; pushed 26 Oct 2026 before submission, benchmark data external
     - **Novelty: 8/10** — reusable executable decision rules replace per-example label filtering as the scarce-feedback allocation mechanism for LLM teachers
     - **Fairness: 4/10** — reduces generic-LLM behavioral bias through behavior-grounded rules, but reports no demographic or item-group fairness audit
     - **Robustness: 7/10** — 11 domains on one public benchmark and one 2B student; no cross-benchmark or online recommendation-policy validation
     - **Impact: 7/10** — cheap user simulation enables pre-deployment testing of recommender changes with a documented distillation pipeline

5. **When the Best Items Disappear First: Availability Bias in Recommender Systems (Availability Bias)**
   * Affiliation: University of Tennessee, Knoxville / Georgia Institute of Technology — *(Wenjun Zhou, Pan Li, D.J. Wu)*
   * Link: [arxiv.org/abs/2612.13427](https://arxiv.org/abs/2612.13427)
   * Venue: arXiv preprint, cs.IR / cs.LG / econ.EM (submitted 8 Dec 2026)
   * TL;DR: Demand-driven item disappearance turns full-catalog negative sampling into a systematic penalty on the best items; an active-set estimator provably recovers true utilities.
   * Key techniques:
     - Proves the naive full-catalog estimator converges to item-specific shifted utilities determined by open duration and competition, even with unlimited data
     - Active-set estimator contrasts each chosen item only with items still open at interaction time and is proved consistent for true utilities
     - Full log of an education-crowdfunding platform plus two further demand-depleted marketplaces
     - Whole-catalog evaluation would drop the funding-progress feature from the most accurate model, deploying a model 14% less accurate that captures 9% fewer donation dollars
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF, GitHub search or author pages)
     - **Novelty: 8/10** — identifies endogenous availability as a distinct identification failure in recommender evaluation and gives a proved consistent estimator
     - **Fairness: 8/10** — exposes systematic discrimination against high-demand items caused by negative sampling and model-selection pipelines
     - **Robustness: 8/10** — formal theory backed by three platform logs and directional matches to the predicted availability mechanism
     - **Impact: 8/10** — changes negative sampling, offline evaluation and model selection practice for crowdfunding, job and housing marketplaces

---

### Papers December 8

*Tuesday, December 8, 2026. At 23:05 HKT all five `/list/<cat>/new` pages read “Showing new listings for Tuesday, 8 December 2026” (cs.IR 31 new / 17 cross / 34 replacement; 1,758 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window was live and strongly on-topic. Ten strictly on-topic, genuinely new papers surfaced — above the 5-paper floor, so no fallback / `date_list` was needed — all verified absent from the 1,179-ID master dedup set (README + docs indexes + monthly archives). WebSearch corroborated the day's set; generic RAG, dense retrieval, agent memory and non-recommendation ranking work were excluded. **4 are open-source**: AgentCR / 2612.11277 (8/10, 105-file Xiaohongshu release with 63 Python modules and 13 data artifacts, no LICENSE), ADEPT / 2612.09496 (8/10, 39-file MIT AAAI 2027 implementation), BPBC / 2612.08653 and LPR-Diff / 2612.10336 (both 7/10, AAAI 2027 code-and-data releases without LICENSE), so By Opensource goes 294 -> 298; the 30-leaf mindmap adds all four and drops the four tied-lowest 8/10 leaves (Codebook-SID Survey, SDQ, TrieRec, LeadRec), with all three layers surviving (Decision 12 / Representation 12 / Feature 6). DRAFT / 2612.11029 advertises a repo that returns 404 and scores 0/10. Four replacement submissions — R2-SFT / 2611.36031, IntReg / 2612.03208, Shopee AR Re-ranking / 2612.04447 and LeadRec / 2612.07840 — got `[Also published on 2026-12-08] — re-hit: 1` side notes instead of duplicates. Housekeeping archives `### Papers November 27`, leaving Nov 28 - Dec 8 date sections in reverse chronological order.*

1. **PAT: Popularity-Aware Tokenization for Generative Recommendation (PAT)**
   * Affiliation: Zhejiang University — *(Yue Pan, Weiqin Yang, Bohao Wang, Xinyu Wang, Jing Cao, Jiawei Chen)*
   * Link: [arxiv.org/abs/2612.08742](https://arxiv.org/abs/2612.08742)
   * Venue: arXiv preprint, cs.IR (submitted 5 Dec 2026; announced 8 Dec 2026)
   * TL;DR: A differentiable popularity-weighted token entropy regularizer fixes generative recommendation popularity bias at the upstream tokenizer, with no inference overhead.
   * Key techniques:
     - Root-cause analysis: frequency-agnostic RQ-VAE maps popular items into a narrow subset of semantic tokens whose dominance is amplified by autoregressive generation
     - EMA tracker with a corpus half-life schedule estimates global token popularity without dataset-wide scans
     - Differentiable soft assignments over K nearest codebook entries replace non-differentiable hard quantization inside the regularizer
     - Regularizer is jointly optimized with semantic reconstruction and is backbone-agnostic; three Amazon benchmarks, two GR backbones
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repo in abstract, PDF, GitHub search or author pages)
     - **Novelty: 8/10** — moves debiasing upstream to the tokenizer and supplies a differentiable entropy surrogate where prior work used post-hoc penalties or heuristic token-tree splits
     - **Fairness: 9/10** — exposure fairness is the central objective: quantified head/tail concentration and +13.03% long-tail exposure reported in the accompanying analysis
     - **Robustness: 7/10** — three public Amazon datasets and two representative backbones, but no industrial deployment or cross-domain stress test
     - **Impact: 8/10** — backbone-agnostic and inference-free fix for a well-documented failure mode of TIGER-style generative recommenders

2. **Lorentz Prefix Entailment Cones for Hyperbolic Generative Product Retrieval (LoreGR)**
   * Affiliation: University of Science and Technology of China / Meituan — *(Gaoming Zhang, Angqing Jiang, Liyuan Kong, Jianchun Song, Yuan Zhan, Wei Lin, Defu Lian)*
   * Link: [arxiv.org/abs/2612.09884](https://arxiv.org/abs/2612.09884)
   * Venue: AAAI 2027 Main Technical Track; arXiv preprint, cs.IR (submitted 6 Dec 2026)
   * TL;DR: Hyperbolic semantic IDs and geometry-calibrated prefix logits make trie-constrained beam expansion hierarchy-aware in generative product retrieval.
   * Key techniques:
     - Lorentz residual quantizer replaces Euclidean code assignment, with smooth tangent projection for a stable exponential map
     - Soft-assignment usage regularizer balances codebook utilization and limits long-tail SID collisions
     - Prefix nodes parameterized as depth-aware radial bands with transitive hyperbolic entailment cones and a pairwise structural loss
     - Decoder hidden states are aligned with geodesic prefix paths in the tangent space to calibrate next-token logits before beam expansion
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (abstract, PDF and GitHub search contain no implementation)
     - **Novelty: 9/10** — first integration of Lorentzian entailment cones into both SID construction and constrained decoding for generative retrieval
     - **Fairness: 3/10** — codebook-balancing regularizer reduces long-tail collisions, but no explicit fairness or exposure metric is audited
     - **Robustness: 7/10** — three public datasets plus one proprietary industrial dataset; no published ablation on catalog drift or beam-width sensitivity
     - **Impact: 8/10** — AAAI 2027 main track and a directly deployable calibration signal for beam-search generative retrieval

3. **Learning Path Recommendation via Self-Corrective Discrete Diffusion with Pedagogically Aware Guidance (LPR-Diff)**
   * Affiliation: KAIST / MongooseAI / Omelet — *(Jiwon Jeong, Kyuil Sim, Hyeongyu Kang, Donghee Han, Jaewoo Lee, Taeyoung Yun, Mun Yong Yi, Jinkyoo Park)*
   * Link: [arxiv.org/abs/2612.10336](https://arxiv.org/abs/2612.10336)
   * [Also published on 2026-12-15] — re-hit: 1
   * Venue: AAAI 2027; arXiv preprint, cs.IR (submitted 7 Dec 2026)
   * TL;DR: Discrete diffusion reframes learning-path recommendation as flexible-order sequence infilling so earlier pedagogical decisions can be revised.
   * Key techniques:
     - Self-correcting discrete diffusion replaces fixed left-to-right autoregressive path construction
     - Pedagogical structure-aware training injects concept similarity and prerequisite relations between learning items
     - Guidance sampling steers infilling toward concepts that improve mastery of target goals while matching current learner mastery
     - Two educational benchmarks; 34-file official implementation pushed 5 Dec 2026
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — github.com/HyeonGyu-Kang/LPR-Diff: 34 files / 23 Python modules with README and three dataset artifacts, pushed 5 Dec 2026; no LICENSE and raw data must be prepared externally
     - **Novelty: 8/10** — sequence-infilling formulation with revision of earlier positions is a real departure from autoregressive learning-path generation
     - **Fairness: 3/10** — personalizes to learner mastery but reports no demographic or provider-fairness analysis
     - **Robustness: 6/10** — two educational datasets with consistent wins, but limited domain and backbone coverage
     - **Impact: 7/10** — AAAI 2027 and a clean diffusion alternative for sequential educational recommendation

4. **Base-Preserving Boundary Calibration for LLM-Enhanced Sequential Recommendation (BPBC)**
   * Affiliation: The University of British Columbia / Hong Kong Polytechnic University / HKUST / University of Luxembourg / Universiti Malaya / The University of Hong Kong — *(Jinfeng Xu, Zheyu Chen, Ziyue Peng, Zheng Lin, Jing Yang, Zhengru Fang, Shuo Yang, Jinze Li, Wenhao Yuan, Jian Chen, Victor Leung)*
   * Link: [arxiv.org/abs/2612.08653](https://arxiv.org/abs/2612.08653)
   * Venue: AAAI 2027; arXiv preprint, cs.IR (submitted 5 Dec 2026)
   * TL;DR: A bounded, gated correction layer adjusts only uncertain top-K boundaries, preserving the base LLM-enhanced ranker where it is already well calibrated.
   * Key techniques:
     - Learns a detached candidate utility under an explicit score budget instead of another representation objective
     - Validation-selected frequency and margin gates activate the correction only at uncertain decision boundaries
     - Large-margin base orders are left unchanged by construction, limiting semantic-residual side effects
     - Evaluated on recurrent, bidirectional and self-attentive sequential backbones under a unified protocol
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — github.com/Jinfeng-Xu/BPBC: 39 files / 24 Python modules, README and four data artifacts, pushed 5 Dec 2026; no LICENSE
     - **Novelty: 7/10** — reframes semantic adaptation as boundary-local calibration with explicit risk control rather than more representation learning
     - **Fairness: 5/10** — frequency gates protect different user-frequency regions, but there is no formal provider or demographic fairness audit
     - **Robustness: 8/10** — gains across three backbone families with a unified evaluation protocol and diagnostic ablations
     - **Impact: 7/10** — AAAI 2027 and a safe plug-in for teams already serving LLM-enhanced sequential rankers

5. **Diagnosing Cross-Domain Gains in LLM-Enhanced Sequential Recommendation (Cross-Domain Diagnosis)**
   * Affiliation: Xiamen University — *(Ruiying Liu, Dandan Chen, Jingyuan Liu)*
   * Link: [arxiv.org/abs/2612.09812](https://arxiv.org/abs/2612.09812)
   * [Also published on 2026-12-15] — re-hit: 1
   * Venue: arXiv preprint, cs.IR (submitted 6 Dec 2026; announced 8 Dec 2026)
   * TL;DR: A control-heavy diagnostic shows most apparent cross-domain recommendation gains over an LLM-enhanced baseline survive only as point estimates, not identifiable preference transfer.
   * Key techniques:
     - Five controls: identity permutation, semantic permutation, inference-time source removal, auxiliary-only source training and regularization replacement
     - Covers item adapters, shared user embeddings and mixed behavior sequences with fixed LLM item embeddings
     - Multiple-comparison correction and confidence intervals on three Amazon domain pairs
     - Implementation choices change results by amounts comparable to the reported cross-domain increments
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (paper reports implementation choices but no repository in abstract, PDF or GitHub search)
     - **Novelty: 7/10** — the diagnostic-control design is more original than the models it probes, especially the regularization-replacement control
     - **Fairness: 4/10** — reports long-tail gains and checks semantic correspondence, but fairness is not the object of study
     - **Robustness: 9/10** — identity and semantic permutations, CIs and multiplicity correction make this unusually robust negative-result evidence
     - **Impact: 6/10** — important calibration for cross-domain claims, but no new model and only a 25-page preprint

6. **AgentCR: Self-Improving Agentic Recommendation by Evolving Decision Competence (AgentCR)**
   * Affiliation: Xiaohongshu Inc. / Renmin University of China — *(Wei Yang, Zihan Lin, Yiqun Chen, Xiao Zhang, Rui Zhong, Jiaxin Mao, Cheng Chen, Huan Ren)*
   * Link: [arxiv.org/abs/2612.11277](https://arxiv.org/abs/2612.11277)
   * Venue: arXiv preprint, cs.AI (submitted 7 Dec 2026; announced 8 Dec 2026)
   * TL;DR: AgentCR closes the loop between what a recommender agent knows and how it decides by internalizing behavioral outcomes into a prior-preserving ranking policy.
   * Key techniques:
     - Reflective experience retention distills rollout behavior into reusable preference knowledge that evolves personalized cognition
     - Parametric experience internalization converts outcomes into prior-preserving decision supervision for the ranking policy
     - Acquired competence is reinjected into collaborative multi-agent decision-making
     - 105-file official code release with 63 Python modules and 13 data artifacts, pushed 7 Dec 2026
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — github.com/llm-ml/AgentCR: 105 files, 63 Python modules, README and 13 data artifacts, pushed 7 Dec 2026; no LICENSE and full industrial data not redistributed
     - **Novelty: 8/10** — separating preference cognition from decision competence and training both paths is a substantive agentic-rec formulation
     - **Fairness: 4/10** — reduces harmful ranking revisions, but no fairness metric or protected-group analysis
     - **Robustness: 8/10** — public and industrial datasets with behavioral analysis showing selective intervention replaces aggressive revision
     - **Impact: 8/10** — Xiaohongshu-led agentic recommendation with an unusually complete experimental story

7. **DRAFT: Recursive Self-Improvement in Sequential Recommendation via Distribution-Aware Score Adjustment and Rademacher-Sampled Fidelity Testing (DRAFT)**
   * Affiliation: Kumoh National Institute of Technology / University of Minnesota / Kongju National University — *(Yunje Kang, Zae Myung Kim, Hyunji Jeong, Kwanghee Lee)*
   * Link: [arxiv.org/abs/2612.11029](https://arxiv.org/abs/2612.11029)
   * Venue: arXiv preprint, cs.IR (submitted 7 Dec 2026; announced 8 Dec 2026)
   * TL;DR: Popularity-aware score penalties plus Rademacher-bounded batch fidelity tests stop synthetic self-training loops from drifting into head-item concentration.
   * Key techniques:
     - Penalizes items generated more often than their share of the current training distribution
     - Batch-level sequence fidelity testing with item ranks estimated from a uniform sample sized by a Rademacher error bound
     - DRAFT-exact computes ranks over the full catalog and wins all 18 comparisons against RSIR
     - No additional model is trained; up to 7.8x faster generation than per-sequence testing
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — advertised github.com/gangyj071/DRAFT returns 404 and the author account has no DRAFT repository, so no public code is available
     - **Novelty: 7/10** — distribution-aware penalty and a principled sample-size bound for fidelity testing improve on plain RSIR verification
     - **Fairness: 6/10** — directly targets popularity concentration in synthetic data, though it is framed as accuracy preservation rather than an exposure audit
     - **Robustness: 8/10** — 18 win comparisons across three datasets and three backbones, with both approximate and exact variants
     - **Impact: 7/10** — practical fix for a failure mode of self-improving recommenders; unrefereed preprint without deployment evidence

8. **LTV-GPT: A Generative Framework for Any-Horizon Customer Lifetime Value Prediction (LTV-GPT)**
   * Affiliation: MBZUAI / Taobao & Tmall Group of Alibaba — *(Hongji Li, Haoran Bai, Putian Zhao, Chang-You Tai, Huoyu Liu, Yue Hu, Junxiong Zhu)*
   * Link: [arxiv.org/abs/2612.11153](https://arxiv.org/abs/2612.11153)
   * Venue: WSDM 2027; arXiv preprint, cs.IR (submitted 7 Dec 2026)
   * TL;DR: An order-preserving autoregressive generator models the whole daily value trajectory once, supporting cumulative LTV at any horizon under a distribution-aware RL objective.
   * Key techniques:
     - Order-preserving tokenization uses ordinal boundary losses plus an in-bin offset instead of categorical cross-entropy
     - Distribution-aware RL optimizes generated trajectories with a reward separating zero occurrence from positive amount
     - Aggregated value generation supervises consecutive-day block totals to stay invariant to purchase-timing shifts
     - One public benchmark and two industrial datasets
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract, PDF or GitHub search)
     - **Novelty: 8/10** — recasting any-horizon LTV as ordinal generative trajectories with timing-invariant block supervision is a notable shift from fixed-horizon regression
     - **Fairness: 3/10** — no fairness analysis; long-tail spenders are mentioned only as a distribution challenge
     - **Robustness: 8/10** — best overall accuracy/ranking balance on a public benchmark and two industrial datasets
     - **Impact: 7/10** — WSDM 2027 with Alibaba industrial validation and direct relevance to value-based recommendation
      * [Also published on 2026-12-10] [Also published on 2026-12-15] — re-hit: 2

9. **TG-CLEA: A Triplet Graph Attention Network with Contrastive Learning for Next Basket Recommendation (TG-CLEA)**
   * Affiliation: University of Siegen / Amirkabir University of Technology / University of Amsterdam — *(Somayeh Zamani, Hamed Talebi, Mohammad Aliannejadi, Roman Obermaisser)*
   * Link: [arxiv.org/abs/2612.08772](https://arxiv.org/abs/2612.08772)
   * Venue: arXiv preprint, cs.IR (submitted 5 Dec 2026; announced 8 Dec 2026)
   * TL;DR: Gumbel-Softmax basket denoising feeds positive, negative and anchor sub-basket graphs into a two-stage anchor-guided contrastive graph attention model.
   * Key techniques:
     - CLEA denoising generator with Gumbel Softmax filters noisy historical baskets
     - Target-adaptive extraction of relevant items yields positive and negative sub-basket sequences per basket
     - Graph attention over positive, negative and anchor sub-basket item graphs
     - Two-stage anchor-guided contrastive learning for relevance modeling
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 6/10** — github.com/SomayehZamani/TG-CLEA: 29 files with main.py, five Python modules and two datasets, title matches the paper, but no README, no LICENSE and last push 7 Oct 2024
     - **Novelty: 7/10** — combining denoised triplet sub-baskets with anchor-guided graph contrastive learning is a reasonable extension of CLEA
     - **Fairness: 3/10** — no bias or fairness evaluation beyond relevance filtering
     - **Robustness: 6/10** — three real-world datasets and comparisons, but no ablations reported in the abstract and a stale code release
     - **Impact: 5/10** — solid next-basket contribution without venue acceptance or industrial evidence

10. **ADEPT: Adaptive Dual-Path Evolution with Per-User Tuning for Graph-Based Recommendation (ADEPT)**
   * Affiliation: City University of Hong Kong / Jilin University / Southwest University / Sichuan University / USTC / CUHK-Shenzhen — *(Xiaolong Luo, Bo Liu, Zihao Huang, Shichao Zhang, Jingqi Ye, Fujun Han)*
   * Link: [arxiv.org/abs/2612.09496](https://arxiv.org/abs/2612.09496)
   * Venue: AAAI 2027; arXiv preprint, cs.IR (submitted 6 Dec 2026)
   * TL;DR: User-specific subgraph granularity, dual-path graph evolution and per-user score calibration adapt graph recommendation to heterogeneous activity levels.
   * Key techniques:
     - Adaptive Granularity Subgraph Construction learns per-user subgraph granularity from coverage-based pseudo-labels
     - Dual-Path Graph Evolution with contrastive learning preserves low-frequency commonality and high-frequency individual distinctions
     - Per-User Calibrated Multi-Signal Inference fuses structural, collaborative and semantic scores against each user score distribution
     - 39-file MIT-licensed implementation released 6 Dec 2026
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — github.com/frank66884/ADEPT: MIT licensed, 39 files / 21 Python modules with five documentation files, pushed 6 Dec 2026; bundled datasets are not included
     - **Novelty: 7/10** — per-user granularity and calibration add a useful adaptation layer on top of standard graph propagation
     - **Fairness: 4/10** — explicitly handles user heterogeneity across activity levels, but without a formal fairness metric
     - **Robustness: 7/10** — three benchmarks against ten baselines with consistent multi-metric wins
     - **Impact: 7/10** — AAAI 2027 and a well-packaged graph-recommendation release

---

### Papers December 7

*Monday, December 7, 2026. All five `/list/<cat>/new` pages read "Showing new listings for Monday, 7 December 2026" (cs.IR 7 new / 8 cross / 7 replacement; 658 unique IDs across cs.IR/AI/LG/CL/MM), so the strict 24-hour window is live and on-topic. Six strictly on-topic, genuinely new papers were found — above the 5-paper floor, so no fallback / `date_list` was needed. All six were verified absent from the 1,261-ID master dedup set (README + docs indexes + monthly archives); no re-hits occurred. WebSearch corroborated the day's set; generic RAG, dense-retrieval, diffusion fundamentals and agent-memory work were excluded. **3 are open-source**: Familiarity-Aware Score Adjustment (9/10, 78-file release with SHA-256-verified SafeTensors checkpoints and Hugging Face weights), TrieRec (8/10, 64-file benchmark with `src/grb/models/trierec.py`, configs and Beauty SIDs, no LICENSE) and LeadRec (8/10, 31-file AAAI 2027 implementation with bundled ProgrammableWeb data, no LICENSE), so By Opensource goes 291 -> 294; the 30-leaf mindmap adds all three and drops ReSID (6/10), H-CLARE (7/10) and RoBlock (7/10), with all three layers surviving (Decision 12 / Representation 12 / Feature 6). Housekeeping archives `### Papers November 26`, leaving Nov 27 - Dec 7 date sections in reverse chronological order.*

1. **BAD: Backtracking Autoregressive Decoding in Generative Recommendation (BAD)**
   * Affiliation: Zhejiang University / Alibaba Group / Hangzhou City University — *(Zhe Li, Weiqin Yang, Bohao Wang, Haibo Xing, Tongya Zheng, Zulong Chen, Can Wang, Jiawei Chen)*
   * Link: [arxiv.org/abs/2612.07775](https://arxiv.org/abs/2612.07775)
   * Venue: arXiv preprint, cs.IR (submitted 4 Dec 2026; announced 7 Dec 2026)
   * TL;DR: A frozen-backbone backtracking head lets semantic-ID generation step back from a wrong token without trial-and-error decoding, while remaining compatible with beam search.
   * Key techniques:
     - Lightweight backtracking head attached to a frozen GR backbone, with p-aware reweighting for high-forward-probability erroneous tokens
     - Implicit backtracking as a Markov chain whose closed-form stationary distribution gives a backtracking-aware forward probability
     - No sequential trial-and-error simulation; plug-and-play with standard decoding strategies including beam search
     - 4.44% average gain over state-of-the-art baselines on four datasets and three GR backbones, with online A/B validation
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (GitHub search, abstract, PDF and repository listing contain no implementation)
     - **Novelty: 8/10** — turning backtracking into a closed-form stationary-distribution correction is a genuine step beyond forward-only semantic-ID decoding
     - **Fairness: 1/10** — no exposure, popularity or group-bias analysis is reported
     - **Robustness: 8/10** — four datasets, three GR backbones, marginal decoding overhead and a large-scale online A/B test
     - **Impact: 9/10** — directly targets the >80% first-token derailment problem in generative recommendation and stays beam-search compatible

2. **Trie-Aware Transformers for Generative Recommendation (TrieRec)**
   * Affiliation: Zhejiang University / Ant Group — *(Zhenxiang Xu, Sirui Chen, Yong He, Jieyu Yang, Chuan Yuan, Ke Ding, Jing Cao, Can Wang, Jiawei Chen)*
   * Link: [arxiv.org/abs/2602.21677](https://arxiv.org/abs/2602.21677)
   * Venue: NeurIPS 2026; arXiv cs.IR (v1 Feb 2026, v2 4 Dec 2026)
   * TL;DR: Hierarchical semantic-ID tokens are modeled on their prefix trie instead of a flat stream, giving Transformers structural inductive biases for generative recommendation.
   * Key techniques:
     - Trie-aware absolute positional encoding aggregating depth, ancestors and descendants into each token representation
     - Topology-aware relative positional encoding injecting pairwise trie relations into self-attention
     - Model-agnostic, hyperparameter-free insertion into three GR backbones
     - 8.83% average improvement across four real-world datasets
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/cynthia-shengjia/Generative-Recommendation-Benchmark](https://github.com/cynthia-shengjia/Generative-Recommendation-Benchmark), 64 files including `src/grb/models/trierec.py`, `configs/trierec.yaml`, bundled Beauty SIDs, requirements and runnable CLI; pushed 3 Dec 2026, but no LICENSE and only one dataset fully bundled
     - **Novelty: 7/10** — explicit prefix-trie structural biases for GR token sequences are a clear extension of flat autoregressive modeling
     - **Fairness: 1/10** — no bias, exposure or long-tail fairness audit is included
     - **Robustness: 7/10** — three backbones and four datasets with a hyperparameter-free design, but no deployment evidence
     - **Impact: 7/10** — NeurIPS 2026 acceptance and a reusable GR benchmark release from a Zhejiang University / Ant Group team

3. **Familiarity-Aware Score Adjustment for Recommendation: An Empirical Study Across Five Tasks (Familiarity-Aware)**
   * Affiliation: Tsinghua University — *(Liang Chen)*
   * Link: [arxiv.org/abs/2612.07549](https://arxiv.org/abs/2612.07549)
   * Venue: arXiv preprint, cs.IR (submitted 4 Dec 2026)
   * TL;DR: Explicitly adjusting scores for candidates a user has already seen versus new ones gives 0.9-30.7% NDCG gains across five sequential-recommendation tasks, with a fully auditable release.
   * Key techniques:
     - Validation-selected familiar/new score offset applied on top of the same baseline architecture
     - Separate scorers per group compared with a shared encoder plus history-aware output layer
     - Evaluation on KuaiLive, Twitch-100K, Yambda-50M, VTuber and KuaiRec across three seeds
     - Per-task replay code, hash-validated tensor-only checkpoints and published test metrics
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — [github.com/LiangChen-SJTU/familiarity-aware-recommendation](https://github.com/LiangChen-SJTU/familiarity-aware-recommendation) plus [HF weights](https://huggingface.co/LiangChen121212/familiarity-aware-recommendation): 78 files / 49 Python modules, per-task train/eval/replay code, requirements and a README with SHA-256-verified SafeTensors checkpoints and CPU reproduction numbers; no LICENSE and raw datasets must be sourced externally
     - **Novelty: 6/10** — a simple, well-isolated score-adjustment baseline rather than a new architecture
     - **Fairness: 4/10** — explicitly separates familiar and new candidates, which speaks to exposure of new items, but no demographic or provider-fairness analysis
     - **Robustness: 9/10** — gains at all three seeds on every task, cross-task ablations and independently replayed test metrics
     - **Impact: 6/10** — a low-cost baseline that can change how sequential recommenders are tuned, but an unrefereed preprint without online deployment

4. **LLM-Enhanced Multi-Hypergraph Diffusion Network for API Recommendation (LeadRec)**
   * Affiliation: Ocean University of China / Shanghai Jiao Tong University — *(Haobing Liu, Haishuo Han, Yanmin Zhu, Yanwei Yu, Ruobing Jiang, Nannan Xu)*
   * [Also published on 2026-12-08] — re-hit: 1
   * Link: [arxiv.org/abs/2612.07840](https://arxiv.org/abs/2612.07840)
   * Venue: AAAI 2027; arXiv cs.IR (submitted 4 Dec 2026)
   * TL;DR: LLM descriptions are vector-quantized into recommendation-oriented codes, then refined by contrastive multi-view hypergraphs and a diffusion module for robust Web API recommendation.
   * Key techniques:
     - LLM-enhanced vector-quantized representation generation bridging semantic and recommendation spaces
     - Multi-view contrastive hypergraph convolution jointly modeling substitutable and complementary API relations
     - Diffusion refinement that hardens API representations against noisy descriptions and terminology
     - Evaluated on the real-world ProgrammableWeb mashup-API dataset
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/HaobingLiu/LeadRec](https://github.com/HaobingLiu/LeadRec), 31 files / 20 Python modules with `run.py`, model implementations, configs, requirements and bundled ProgrammableWeb CSVs; pushed 7 Dec 2026 and matching the paper, but no LICENSE and a local DeepSeek-7B-Base checkpoint is required for embeddings
     - **Novelty: 7/10** — combining VQ, dual-relation hypergraphs and diffusion refinement in one API-recommendation pipeline is a distinctive recipe
     - **Fairness: 2/10** — robustness to noisy descriptions is studied, but no provider-exposure or demographic bias audit
     - **Robustness: 7/10** — explicit noise-perturbation study and full pipeline release, though evidence is limited to a single dataset
     - **Impact: 6/10** — AAAI 2027 acceptance and a practical service-discovery task with reproducible artifacts

5. **Ranking Beyond Retrieval: Bounded Personalization, LLM Reranking and Exact-Name Resolution for Enterprise MCP Tool Discovery (Ranking Beyond Retrieval)**
   * Affiliation: PayPal, Inc. — *(Olympia Saha, Suraj Arulmozhi, Srinivasan Manoharan)*
   * Link: [arxiv.org/abs/2612.06553](https://arxiv.org/abs/2612.06553)
   * Venue: arXiv preprint, cs.IR (submitted 4 Dec 2026)
   * TL;DR: A production MCP tool-discovery gateway lifts Hit@1 from 36% to 86% by capping personalization, fusing an LLM predicate reranker with retrieval, and resolving exact names directly.
   * Key techniques:
     - Bounded personalization restricted to the retrieval top 20 and capped at 6% of the best fused score (Hit@1 36% -> 74%)
     - LLM predicate reranker issuing one yes/no relevance judgment per candidate, fused with retrieval order by reciprocal rank fusion (74% -> 86%, median 324 ms)
     - Exact-name resolution that skips search for agents already knowing the tool
     - Production constraints: byte-identical tool descriptions for permission grants and prompt caches, plus user-scoped sign-in links for execution
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (proprietary PayPal gateway; no repository in abstract or PDF)
     - **Novelty: 6/10** — practical fusion of bounded personalization, predicate reranking and exact-name routing rather than a new ranking model
     - **Fairness: 2/10** — capping the usage boost limits habitual-tool dominance, but no explicit bias or fairness evaluation
     - **Robustness: 7/10** — McNemar-tested gains, prompt-wording stability via fusion and ~29,000 execution logs, though the benchmark has only 50 queries
     - **Impact: 6/10** — a live gateway fronting 255 MCP servers and 3,021 tools, with concrete latency and token-cost measurements

6. **Interpretable Exercise Recommendation through Stochastic Control (Exercise Recommendation)**
   * Affiliation: ETH Zurich — *(Liam Cregg, John Lygeros)*
   * Link: [arxiv.org/abs/2612.07250](https://arxiv.org/abs/2612.07250)
   * Venue: arXiv preprint, cs.CY (submitted 4 Dec 2026)
   * TL;DR: A POMDP plus item-response-theory model gives interpretable exercise recommendations and doubles as a diagnostic tool for flawed questions.
   * Key techniques:
     - Partially observed Markov decision process combined with item response theory for student knowledge tracing
     - Monte Carlo tree search recommender over the interpretable belief state
     - Competitive accuracy on knowledge-tracing benchmarks with readable model parameters
     - Identifying problematic questions in the item bank for instructors
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in abstract or PDF)
     - **Novelty: 6/10** — interpretable control-theoretic recommendation is established ground, but the instructor-facing diagnostic use is a useful angle
     - **Fairness: 2/10** — no student-group fairness or bias analysis is reported
     - **Robustness: 6/10** — competitive knowledge-tracing results, but no online student study or cross-platform replication
     - **Impact: 5/10** — a narrow educational setting with a readable model and practical instructor utility, published as an unrefereed preprint

---

### Papers December 6

*Sunday, December 6, 2026. At 23:05 HKT all five `/list/<cat>/new` pages still read "Showing new listings for Friday, 4 December 2026", a window already covered by the Dec 5 run, so the strict 24-hour window yielded no new on-topic paper. The full fallback chain was applied and is disclosed here: 1) `date_list = [2026-11-28, 2026-12-03, 2026-12-04]` (Saturday and the two backlog dates; their live submissions were largely mined in the Dec 5 second pass), 2) from the second date-section title, Dec 2, through today, and 3) a last-three-month Atom/UI pool plus WebSearch and the curated CTR-scaling paper list. Ten strictly on-topic, genuinely new papers were found, all verified absent from the 1,163-ID master dedup set (README + both docs indexes + all monthly archives); no re-hits occurred. WebSearch corroborated the set; generic RAG / dense-retrieval / agent-memory and non-recommendation ranking work were excluded. **1 is open-source**: RoBlock / 2612.04890 (7/10, an 18-file FuxiCTR-compatible AAAI 2027 implementation with spectral rebalancing, HSIC decoupler and field-wise router, but no LICENSE and no bundled datasets), so By Opensource goes 290 -> 291; the 30-leaf mindmap adds RoBlock and drops SAGE-PAIR (6/10), with all three layers surviving (Decision 12 / Representation 14 / Feature 4). Housekeeping archives `### Papers November 25`, leaving Nov 26 - Dec 6 date sections in reverse chronological order.*

1. **RoBlock: Wide and Deep Scaling of Recommender Systems via Embedding Collapse Mitigation (RoBlock)**
   * Affiliation: The Hong Kong University of Science and Technology (Guangzhou) / Tencent Inc. / Renmin University of China — *(Guoming Li, Jian Yang, Junwei Pan, Shangyu Zhang, Yi Yang, Chao Zhou, et al.)*
   * Link: [arxiv.org/abs/2612.04890](https://arxiv.org/abs/2612.04890)
   * Venue: AAAI 2027; arXiv preprint, cs.LG (submitted 3 Dec 2026)
   * TL;DR: A stackable recommender building block fights embedding rank collapse in both width and depth, so deeper and wider models keep converting extra capacity into ranking quality.
   * Key techniques:
     - Rank-1 update normalization rebalances the embedding spectrum instead of merely widening the first embedding layer
     - HSIC-guided embedding decoupler extracts independent components while preserving spectral robustness
     - Field-wise multi-head router regenerates non-collapsed embedding sets inside each block
     - Sufficiency analysis for width- and depth-wise collapse mitigation plus gains that grow with model scale
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [github.com/vasile-paskardlgm/RoBlock](https://github.com/vasile-paskardlgm/RoBlock), an 18-file implementation with FuxiCTR configs, `src/roblock_layers.py`, `src/embedding_ops.py`, dataset preparation and requirements; the code matches the paper and was pushed 2 Dec 2026, but there is no LICENSE, no bundled data and only one experimental entry script
     - **Novelty: 8/10** — addressing depth-wise collapse with a stackable spectrum/decoupling/regeneration block is a clear step beyond width-only multi-embedding
     - **Fairness: 2/10** — no exposure, group or popularity-bias audit is reported
     - **Robustness: 8/10** — theoretical conditions plus extensive scale sweeps, though no online A/B result is disclosed
     - **Impact: 8/10** — AAAI 2027 acceptance and a Tencent industrial-scaling problem with notable efficiency gains

2. **Scalable Tokenization of Transactional Payment Data for Generative AI Modeling (Payment Sub-tokens)**
   * Affiliation: Mastercard Ireland — *(Ngoc Minh Tran, Arjun Dussa, Stephen P. Flinter, James Conway)*
   * Link: [arxiv.org/abs/2612.03736](https://arxiv.org/abs/2612.03736)
   * Venue: arXiv preprint, cs.CV (submitted 2 Dec 2026)
   * TL;DR: High-cardinality merchant identifiers are decomposed into fixed-length sub-tokens from a compact vocabulary, making transformer-based generative modeling of hundred-billion-row payment logs feasible without losing reconstruction fidelity.
   * Key techniques:
     - Fixed-length sub-token sequences replace one-token-per-value vocabularies for categorical payment features
     - Compact sub-vocabulary cuts vocabulary size by 40-99% on million-value merchant fields
     - Guaranteed valid transaction reconstruction at decoding time
     - Tokenization designed for Large Tabular Models over hundreds of billions of rows
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (GitHub search, paper and PDF first page contain no repository)
     - **Novelty: 7/10** — a reconstruction-guaranteed sub-token scheme is a useful adaptation of tokenization to extreme-cardinality tabular data
     - **Fairness: 2/10** — no demographic, regional or merchant-size bias analysis
     - **Robustness: 7/10** — explicit reconstruction guarantee and scale-driven evaluation, but no downstream recommender task or multi-domain replication
     - **Impact: 6/10** — practical for industrial payment modeling, yet an unrefereed cs.CV preprint without released artifacts

3. **Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking (GloP)**
   * Affiliation: Meituan — *(Lei Huang, Jingrong Xie, Peiying Wang, Jiawei Li, Xianglong Zhai)*
   * Link: [arxiv.org/abs/2612.02056](https://arxiv.org/abs/2612.02056)
   * Venue: AAAI 2027; arXiv preprint, cs.AI (submitted 1 Dec 2026, v2 3 Dec 2026)
   * TL;DR: GloP teaches pointwise LLM rerankers within-query ranking preferences during training, then removes the query grouping at inference to keep the speed of independent scoring.
   * Key techniques:
     - Query-grouped training derives all strict candidate-order preferences implied by an observed ranking
     - RankNet loss on token-derived scores combined with token cross-entropy
     - Deployment drops query grouping and the pairwise loss, recovering parallel pointwise inference
     - Plug-in objective improves 11 of 12 aggregate results for existing fine-tuned rerankers
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository in the paper, PDF or GitHub search)
     - **Novelty: 7/10** — cleanly separates comparison-aware supervision from listwise inference cost
     - **Fairness: 2/10** — no group-fairness or position-bias audit despite working on ranking order
     - **Robustness: 8/10** — three backbones across BEIR, BRIGHT and TREC-DL, with pointwise and listwise baselines plus CoT-enhanced rerankers
     - **Impact: 8/10** — AAAI 2027 acceptance and a deployable efficiency win for Meituan-scale ranking

4. **Multi-Task Post-Training of Small Language Models for Industrial Job-Person Matching: From SFT Cold-Start to Reinforcement Learning (Job-Person SLM)**
   * Affiliation: 51job, Inc. — *(Fuyuan Zhang, Xiaodong Zhong, Huabi Liang, Ping Lu, Guirong Xu, Hengyuan Cao, et al.)*
   * Link: [arxiv.org/abs/2612.04106](https://arxiv.org/abs/2612.04106)
   * Venue: arXiv preprint, cs.CL (submitted 2 Dec 2026)
   * TL;DR: A no-CoT Qwen3-4B model is cold-started with SFT and refined by GSPO so recruitment screening and ad-invitation ranking fit strict latency budgets while keeping most of a large LLM's semantic judgement.
   * Key techniques:
     - Capability ladder over JD dimension extraction, dimension-level matching and overall matching
     - One distillation pipeline supplies independent samples for SFT cold start followed by GSPO reinforcement learning
     - Exact-match rate on two structured tasks rises from 23.0/14.2 to 72.4/59.8 after SFT and 88.4/64.1 after RL
     - Online analysis shows LLM re-ranking gains concentrate in a pCVR band and vary by job family, motivating gated rollout
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (GitHub search returned no matching release)
     - **Novelty: 6/10** — the SFT-to-GSPO ladder is incremental, but the reward-verifiability analysis and gated deployment policy are useful
     - **Fairness: 4/10** — job-family subgroup outcomes are reported honestly, including negative effects for hard-skill families, though no formal fairness criterion is optimized
     - **Robustness: 7/10** — three stratified evaluation sets plus online experiments, but overall matching stays near 0.64 and RL gains depend on reward verifiability
     - **Impact: 7/10** — concrete recruitment-platform deployment with explicit latency and cost constraints

5. **CC-RankMixer: View-Centered Training of Per-Token FFNs for Industrial Ranking (CC-RankMixer)**
   * Affiliation: China Mobile / Migu Music Co., Ltd. / Nankai University / Chinese Academy of Sciences — *(Chao Ma, Shun Jia, Chuan Qin, Qiangsheng Bai, Heng Li, Yang Zhang, et al.)*
   * Link: [arxiv.org/abs/2611.40710](https://arxiv.org/abs/2611.40710)
   * Venue: arXiv preprint, cs.IR (submitted 30 Nov 2026)
   * TL;DR: A training-only parameterization couples independent per-token FFNs through a shared weight center and folds back into the original serving graph, improving industrial ranking at zero extra inference cost.
   * Key techniques:
     - Shared weight center with multiplicative view-specific offsets couples per-token FFNs during training
     - Effective weights fold exactly into ordinary independent P-FFNs before deployment
     - Cross-view gradient coupling and effective-weight update derivation explains shared versus specialized learning
     - Five-day online A/B: +3.83% duration per play and +7.41% duration per user
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (no repository found in the paper or GitHub search)
     - **Novelty: 7/10** — train-time coupling with exact deploy-time folding is a genuinely useful reinterpretation of P-FFN training
     - **Fairness: 2/10** — no fairness or exposure analysis
     - **Robustness: 7/10** — three public benchmarks plus industrial music and an online A/B, but Taobao-UB regresses and results are single-run
     - **Impact: 7/10** — zero serving-cost increase and a live China Mobile / Migu Music deployment

6. **OmniPreRank: Progressive Computation Reuse for Pre-Ranking as a Step towards Unified Ranking (OmniPreRank)**
   * Affiliation: Taobao & Tmall Group of Alibaba — *(Zhi Kou, Zhangming Chan, Yichao Liu, Jingchen Gao, Chenxi Wang, Jianqi Xie, et al.)*
   * Link: [arxiv.org/abs/2611.40289](https://arxiv.org/abs/2611.40289)
   * Venue: arXiv preprint, cs.IR (submitted 30 Nov 2026)
   * TL;DR: Instead of replacing the retrieval-ranking cascade with one generative model, OmniPreRank lets the deep pre-ranking round resume the shallow round's cached states across the bidding and filtering boundary.
   * Key techniques:
     - Multitask Transformer with shallow and deep heads predicting both ranking signal and transaction value for bidding
     - GPU state caching and request routing continue retained candidates' intermediate states across requests
     - Low-latency prediction-to-GPU-bidding exchange keeps the second bidding call within budget
     - 16,000 -> 2,000 -> 400 funnel: +2.14% RPM, 91.1% of full deep-scoring gain, 36.7% fewer prediction machines
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (industrial Alibaba system with no repository)
     - **Novelty: 7/10** — progressive computation reuse is a pragmatic middle path between cascade maintenance and wholesale unified ranking
     - **Fairness: 2/10** — no advertiser or user-group fairness analysis
     - **Robustness: 9/10** — fully deployed with full-funnel metrics, fine-ranking consistency, machine-count accounting and equal-load comparison
     - **Impact: 9/10** — a deployed Alibaba advertising system with clear RPM and infrastructure savings

7. **PALATE: Pretrained Autoregressive LATent Embeddings (PALATE)**
   * Affiliation: DoorDash — *(Sizhang Zhao, Praveen Gondhi, Bin Li, Utsaw Kumar)*
   * Link: [arxiv.org/abs/2610.39090](https://arxiv.org/abs/2610.39090)
   * Venue: GRAIL @ CIKM 2026; arXiv preprint, cs.IR (submitted 29 Oct 2026)
   * TL;DR: A GPT-style generative model of consumer engagement sequences produces one frozen latent user embedding that is refreshed daily and shared across every local-commerce ads ranker.
   * Key techniques:
     - Last-token hidden state of a next-engagement generative model becomes the personalization vector
     - Exploration-weighted loss up-weights businesses new to the consumer
     - Two-stage curriculum: click pretrain for breadth, conversion fine-tune for purchase intent
     - Designed negative set mixing popular, shown-not-ordered, random and in-batch negatives; online revenue +0.79% Discovery / +0.94% Search
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (production DoorDash system, no repo in paper or GitHub)
     - **Novelty: 8/10** — using a generative next-engagement model as a shared, cacheable user feature is a strong industrial design
     - **Fairness: 2/10** — exploration weighting helps new businesses but there is no explicit provider-fairness audit
     - **Robustness: 8/10** — offline AUC ladder plus two online surfaces with revenue and conversion metrics
     - **Impact: 8/10** — CIKM 2026 GRAIL paper deployed across a large marketplace's ads surfaces

8. **DecisionRank: On-Policy Distillation for Decision-Model Rerankers (DecisionRank)**
   * Affiliation: Meta / Purdue University — *(Yanran Wu, Dian Yu, Chongyang Bai, Jieyi Zhang, Rui Liu, Tianyi Chen, et al.)*
   * Link: [arxiv.org/abs/2610.42128](https://arxiv.org/abs/2610.42128)
   * Venue: arXiv preprint, cs.CL (submitted 30 Oct 2026)
   * TL;DR: Item-space on-policy distillation turns a generative teacher's listwise preferences into direct supervision of a decision model's first-token scores, giving state-of-the-art ranking at a fraction of decoding cost.
   * Key techniques:
     - Student rollout is constructed by sorting its document scores into a ranked sequence
     - Generative teacher supplies conditional feedback on that ranked list to supervise first-token scores
     - Combined with offline ranking supervision; item-space OPD beats alternative objectives on four benchmarks
     - 1.7B student beats its 27B teacher on TREC DL19-23; 8B model runs 24.5x faster on TREC DL and 16.7x faster on BRIGHT
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; same-name GitHub repositories are unrelated applications
     - **Novelty: 8/10** — item-space OPD resolves the teacher-list-versus-student-score mismatch in a principled way
     - **Fairness: 2/10** — no bias or exposure audit
     - **Robustness: 8/10** — TREC DL, BEIR and BRIGHT including reasoning-intensive settings, with multiple model scales
     - **Impact: 8/10** — strong latency-quality tradeoff from Meta with clear implications for production reranking

9. **Embedding Subspace Partitioning for Dynamic Multi-Objective Retrieval (ESP)**
   * Affiliation: LinkedIn — *(Shaobo Zhang, Alice Leung, Yunxiang Ren, Ping Liu, Yuchin Juan, Qianqi Shen, et al.)*
   * Link: [arxiv.org/abs/2609.30601](https://arxiv.org/abs/2609.30601)
   * Venue: RecSys 2026; arXiv preprint, cs.IR (submitted 24 Sep 2026)
   * TL;DR: ESP splits a bi-encoder into task-aware embedding subspaces whose similarity weights can be retuned at serving time, tracing a Pareto frontier of relevance and business objectives without retraining.
   * Key techniques:
     - Weighted sum of per-subspace similarities replaces one static dot product
     - Native EOS token as segment delimiter, with segment-aware attention masks and position resets for isolation in one pass
     - GPU-accelerated exhaustive kNN over one concatenated index removes per-objective ANN infrastructure
     - Deployed on LinkedIn job matching with 70M+ weekly users and significant business-metric lifts
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (the benchmark is built from public MS MARCO data, but no repo is released)
     - **Novelty: 8/10** — serving-time reconfiguration of objective weights through isolated subspaces is a strong answer to multi-objective interference
     - **Fairness: 3/10** — balances heterogeneous objectives including engagement and revenue, but does not audit protected-group or provider fairness
     - **Robustness: 8/10** — open benchmark spanning many operating points plus a large deployed job-matching platform
     - **Impact: 9/10** — RecSys 2026 paper with production evidence at LinkedIn scale

10. **From Visual Similarity to Exact Match: Joint Mining of Product and User Interactions for VLM Ranking in E-commerce Multimodal Search (VLM Exact-Match Ranking)**
   * Affiliation: Taobao & Tmall Group of Alibaba — *(Qing Liu, Lianyu Du, Qiuyu Zhao, Zenghui Sun, Xu Chen, Jinsong Lan, et al.)*
   * Link: [arxiv.org/abs/2611.35508](https://arxiv.org/abs/2611.35508)
   * Venue: WSDM 2027; arXiv preprint, cs.IR (submitted 26 Nov 2026)
   * TL;DR: Behavioral search and filter signals are mined into schema-valid product attributes so a VLM can rerank image-based product search for identity-critical exact matches instead of mere visual similarity.
   * Key techniques:
     - Offline privileged-evidence teacher distills behavior-informed attributes into a content-only student
     - Catalog-validated schema keys and values provide factor-level compatibility evidence
     - Retrieval-augmented multimodal LLM predicts visually supported query attributes in the same catalog schema
     - Offline policy adapts attribute weights and hierarchical fusion to query intent; online transactions +2.16% and GMV +4.11%
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available (industrial Taobao system with no repository)
     - **Novelty: 7/10** — behavior-mined, catalog-validated attributes give VLM reranking a concrete exact-match signal
     - **Fairness: 2/10** — no seller-side exposure or demographic fairness analysis
     - **Robustness: 8/10** — human-evaluated Top-1 relevance plus online A/B on a large e-commerce platform
     - **Impact: 8/10** — WSDM 2027 acceptance and a 4.11% GMV lift in production search

---

### Papers December 5

*Saturday, December 5, 2026. The Dec 3 and Dec 4 runs did not fire, so this run covers the full backlog since the Dec 2 window: arXiv API (`cat:cs.IR`, submittedDate descending) shows the freshest cs.IR submissions at 2612.05915 (3 Dec) and nothing submitted 4 Dec yet, so the effective 24-hour-plus-backlog window spans submissions of 2-3 December 2026 (announced 3-4 December). Seven genuinely new, strictly on-topic generative / RL-based / LLM-based / industrial recommendation papers were found — above the 5-paper floor, with no `date_list` fallback needed — all verified absent from the master dedup set (README + both docs indexes + all monthly archives). WebSearch and the arXiv API corroborated the set; generic RAG, dense-retrieval, agent-memory and confidential-computing work were excluded. **2 are open-source**: CURE / 2612.04785 (8/10, NeurIPS 2026 release with full SFT→GRPO pipeline, released training data and vLLM evaluation scripts on top of Open-R1) and RESELL / 2612.03849 (7/10, six-stage WSDM 2027 pipeline scripts covering teacher reasoning, distillation, RL alignment and recommender fine-tuning, but hard-coded paths and no LICENSE), so By Opensource goes 285 -> 287; the 30-leaf mindmap adds CURE and RESELL and drops SCOPE (7/10) and Agent-R (8/10), with all three layers surviving (Decision 13 / Representation 12 / Feature 5). IntReg / 2612.03208 advertises an official repo that only says "code will be uploaded soon", so it scores 0/10; HAFAR / 2612.05834 links a repo from its arXiv comments that returns 404, also 0/10. One re-hit: the IIRG memorization paper / 2606.17276 resurfaced as a replacement submission (retitled "Memorization in LLM-Based Generative Recommendation") announced 4 Dec and got a re-hit side note on its archived entry.*

1. **CURE: Coupled User-Grouped Reinforcement Learning for Cross-Domain Recommendation with Non-Overlapping Users (CURE)**
   * Affiliation: SK Telecom / KAIST — *(Hyeongjun Yun, Taesan Kim, Dongjoon Hong, Junui Hong, Jihoon Oh, Kijung Park, MinCheol Cho, Kihyuk Song, Jaegul Choo, Chung Park)*
   * Link: [arxiv.org/abs/2612.04785](https://arxiv.org/abs/2612.04785)
   * Venue: NeurIPS 2026; arXiv preprint, cs.IR (submitted 3 Dec 2026)
   * TL;DR: When services share no overlapping users, an agentic LLM pipeline fabricates cross-domain pseudo supervision and a GRPO variant anchors its noisy rewards to reliable in-domain signals via user-level joint normalization.
   * Key techniques:
     - Agentic Synthetic data generation Pipeline (ASP): GPT-4.1 generator + Gemma-3-27B scorer + GPT-4.1-mini meta-judge builds 150K cross-domain samples at ~$0.023 each
     - Coupled User-Grouped RL: in-domain and cross-domain rewards jointly normalized within each user group, with adaptive reward calibration aligning first/second moments
     - Theory showing user-level coupling shrinks pseudo-reward noise (variance scaled by (n_cr/N)^2) and stabilizes policy updates
     - Two-stage SFT (LoRA on Gemma-3-4B-it) then CURE training; verified-groundedness and format rewards
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 8/10** — [github.com/cpark88/CURE](https://github.com/cpark88/CURE), complete SFT -> vLLM serving -> CURE training -> evaluation pipeline built on Open-R1/TRL with DeepSpeed/FSDP configs, all paper data on Google Drive and a well-structured README; no LICENSE file and the BibTeX author field is TBD
     - **Novelty: 8/10** — user-level joint normalization that couples reliable and synthetic reward streams is a genuinely new answer to the no-overlap cross-domain supervision gap
     - **Fairness: 3/10** — expands item exposure across services, but no group or provider fairness audit
     - **Robustness: 8/10** — theory plus six in-domain and six cross-domain settings over Amazon Reviews 2023 / MovieLens-32M, two LLM backbones, and a five-month online A/B
     - **Impact: 9/10** — NeurIPS 2026 acceptance with an SK Telecom deployment reporting a statistically significant 56% CTR lift over production ML baselines

2. **Improving Sequential Recommendation through Reinforced Serendipitous Guidance from LLMs (RESELL)**
   * Affiliation: Shandong University / Kuaishou Technology / University of Amsterdam — *(Hongxi Cui, Yijia Sun, Xuri Ge, Jiyuan Yang, Shiguang Wu, Zhumin Chen, Qiang Luo, Yiyu Wang, Ruiming Tang, Han Li, Xin Xin)*
   * Link: [arxiv.org/abs/2612.03849](https://arxiv.org/abs/2612.03849)
   * Venue: WSDM 2027, DOI 10.1145/3862322.3863736; arXiv preprint, cs.IR (submitted 2 Dec 2026)
   * TL;DR: Distill serendipitous-intent reasoning from a teacher LLM into a student, RL-align the intents with retrieval utility, then GRPO-fine-tune a lightweight sequential recommender — serving needs no LLM at all.
   * Key techniques:
     - Teacher LLM (Qwen3-235B-A22B) produces four-stage serendipitous intent reasoning chains on identified serendipitous interactions
     - Student LLM (Qwen3-4B-Thinking) distilled to infer intents from history alone; diverse intent selection for representation learning
     - GRPO with NDCG-based reward aligns generated intents with recommendation utility
     - Intent-guided GRPO fine-tuning of SASRec / LightSANs / TTT4Rec / Mamba4Rec with cosine-similarity serendipity reward alongside InfoNCE
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [github.com/hongxicui111-eng/RESELL](https://github.com/hongxicui111-eng/RESELL), six ordered stages from data prep through teacher reasoning, distillation, RL alignment and recommender fine-tuning with end-to-end shell scripts and pinned dependencies; hard-coded paths, Toys-only example and no LICENSE
     - **Novelty: 7/10** — serendipity-as-intent distillation with RL alignment and LLM-free serving is a fresh beyond-accuracy angle for sequential recommendation
     - **Fairness: 4/10** — directly optimizes unexpected-yet-relevant discovery rather than popularity-chasing, but no group-fairness metric
     - **Robustness: 7/10** — four datasets (ML-1M, Sports, Toys, SerenLens_Book) and four backbones; heuristic serendipity reward and no online test
     - **Impact: 8/10** — WSDM 2027 with Kuaishou co-authors; zero inference overhead makes the serendipity objective practical for production

3. **Intent-guided Semantic Regularization for LLM-enhanced Sequential Recommendation (IntReg)**
   * Affiliation: Sungkyunkwan University / Hankuk University of Foreign Studies — *(Hye-young Kim, Seongmin Park, Jongwuk Lee)*
   * [Also published on 2026-12-08] — re-hit: 1
   * Link: [arxiv.org/abs/2612.03208](https://arxiv.org/abs/2612.03208)
   * Venue: WSDM 2027 Findings, DOI 10.1145/3862322.3863886; arXiv preprint, cs.IR (submitted 2 Dec 2026)
   * TL;DR: Represent each user sequence as a context-dependent mixture of natural-language intents in frozen LLM embedding space and use it as adaptive KL regularization so collaborative training never erodes LLM semantics.
   * Key techniques:
     - 120 cross-category validated intents per dataset generated by GPT-5 form a domain-specific intent pool
     - Frozen text-embedding-3-large (also NV-Embed-v2, Qwen3-Embedding-8B) encodes a target-aware weighted history into an intent mixture and semantic item distribution
     - Adaptive regularization strength g(s) = softplus(MLP(detach(u_col))) with closed-form optimum g*(s) = lambda / L_reg(s)
     - Works behind GRU4Rec, BERT4Rec and SASRec with zero extra inference cost
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — [github.com/HyeYoung1218/IntReg](https://github.com/HyeYoung1218/IntReg) is announced as the official implementation but currently only states "the code will be uploaded soon"; no code, license or data available yet
     - **Novelty: 7/10** — sequence-level intent-mixture regularization with learned adaptive strength is a clean mechanism against LLM-embedding degradation during behavior-driven training
     - **Fairness: 5/10** — reports 22.4% H@10 gains on tail items, though tail performance is a secondary metric rather than a fairness audit
     - **Robustness: 8/10** — best in all 48 dataset-backbone-metric combinations across four datasets and three backbones with three embedding models validated
     - **Impact: 7/10** — WSDM 2027 Findings; a plug-in regularization recipe broadly applicable to LLM-enhanced sequential recommenders

4. **Beyond Late Fusion: Reciprocal Critique and Revocable Decoding for Multimodal Generative Recommendation (RECAP)**
   * Affiliation: Kuaishou Inc. / Beijing University of Posts and Telecommunications — *(Ji Dai, Zhuang Zhuang, Rongfeng Guo, Jie Chen, Quan Fang, Fei Pan)*
   * Link: [arxiv.org/abs/2612.04884](https://arxiv.org/abs/2612.04884)
   * Venue: WSDM 2027, DOI 10.1145/3862322.3863677; arXiv preprint, cs.IR (submitted 3 Dec 2026)
   * TL;DR: A 6.1M-parameter supervised plug-in critiques frozen multimodal SID decoders by querying the opposite modality, localizing the first likely divergence, and revoking/repairing the dependent suffix before rescoring into the original beam.
   * Key techniques:
     - Reciprocal evidence critique: cross-modality belief summaries expose first-divergence positions that self-critique misses
     - Abstention gate skips repairs without a credible legal alternative; repaired proposals must beat the beam floor under the backbone's own scoring
     - Locator + repair decoder post-trained on cached direct rollouts; backbone stays frozen and fusion protocol unchanged
     - Evaluated on MQL4GRec, MACRec and SynGR over three Amazon categories: +4.4-5.7% relative NDCG@10 while retaining >98.9% of native Top-10 hits
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; no repository or artifact is linked from the paper and targeted GitHub searches found no matching release
     - **Novelty: 8/10** — revocable prefix repair driven by reciprocal cross-modality evidence is a new inference-time correction layer for multimodal generative recommenders
     - **Fairness: 2/10** — no exposure, group or modality-fairness analysis
     - **Robustness: 8/10** — three frozen backbones across nine settings, measured-cost comparisons against wider beams and process-guided search, and latency accounting included in end-to-end measurement
     - **Impact: 8/10** — WSDM 2027 with Kuaishou involvement; a backbone-agnostic recipe applicable wherever fused multimodal SID beams drop valid candidates

5. **Efficient Business-Controllable Autoregressive Re-ranking for Industrial Recommendation (Shopee AR Re-ranking)**
   * Affiliation: Shopee Pte. Ltd. — *(Lele Chang, Chongwu Ruan, Kailun Zheng, Weiwei Zhang, Mingchen Cai, Jian Dong, Guanxing Zhang)*
   * [Also published on 2026-12-08] [Also published on 2026-12-09] — re-hit: 2
   * Link: [arxiv.org/abs/2612.04447](https://arxiv.org/abs/2612.04447)
   * Venue: arXiv preprint, cs.IR (submitted 2 Dec 2026)
   * TL;DR: A mask-driven discriminative autoregressive re-ranker keeps explicit candidate scores for ads/rules compatibility, fuses business controls into a static GPU serving graph, and cuts per-round cost with cross-round caching and an Off-Diagonal Transformer.
   * Key techniques:
     - Business-controllable AR scoring: ranking coefficients and online control signals fed as dense inputs; final pick is argmax(neural score + business score + feasibility mask)
     - Round-invariant first-layer caching reuses candidate Q/K/V projections across decoding rounds (O(TND^2) -> O(ND^2))
     - Off-Diagonal Transformer removes candidate-side KV projections and diagonal self-loops to fix Self-Loop Dominance in re-ranking attention
     - Dual positional encodings for context ordering and slot-specific CTR/CVR priors; single static TensorFlow serving graph
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; proprietary Shopee production system
     - **Novelty: 7/10** — preserving an explicit score interface inside an AR re-ranker with business-mask constraints is a practical advance over pure listwise generative rerankers
     - **Fairness: 2/10** — value-based business controls are intentionally non-neutral; no advertiser or user-group fairness analysis
     - **Robustness: 8/10** — 6-region online A/B at 3% traffic, public LibRerank/Avito ablations, and full deployment with sub-7.5ms p99-scale latency on L40S
     - **Impact: 9/10** — fully deployed to 100% of Shopee PDP traffic with Orders +2.58-4.66% and GMV +2.38-5.80%, extended to Daily Discover Indonesia

6. **Hierarchical Conditional Transition Memory for Generative Recommendation (HCTM)**
   * Affiliation: University of Science and Technology of China / Beijing University of Posts and Telecommunications / Shanxi University — *(Mingjia Yin, Hao Wang, Xinrui Miao, Luankang Zhang, Yawen Li, Feijiang Li, Peiwen Li, Xin Li, Enhong Chen)*
   * Link: [arxiv.org/abs/2612.03251](https://arxiv.org/abs/2612.03251)
   * Venue: arXiv preprint, cs.IR (submitted 2 Dec 2026)
   * TL;DR: Split SID-based generative recommendation into retrieval-augmented token-transition lookup plus context-dependent preference inference, fusing structural transition priors into a TIGER-style backbone via gated residual additions.
   * Key techniques:
     - Item-internal token memory: hashed bigram table retrieving intra-item adjacent SID token representations on the encoder side
     - Prefix-conditioned transition memory: last item's 2-token SID prefix retrieves top-K successor prefixes with learned mixture weights on the decoder side
     - Context-conditioned sigmoid gating blends memory signals with hidden states after first and last Transformer layers
     - Built on a 4-layer T5 encoder-decoder with 4-level SIDs under GRID-standardized splits
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code available; the paper references the GRID preprocessing repo (github.com/snap-research/GRID) but releases no HCTM implementation
     - **Novelty: 8/10** — explicitly decoupling reusable transition structure from contextual preference inference with dual memories is a new architectural direction for SID-based generation
     - **Fairness: 2/10** — no head-tail or exposure fairness analysis despite transition statistics being popularity-sensitive
     - **Robustness: 7/10** — consistent gains on Beauty/Sports/Toys (e.g., Toys NDCG@10 0.0404 vs TIGER 0.0327) and ~2.1x faster convergence, but beam-50 single-protocol evaluation only
     - **Impact: 7/10** — USTC-led preprint; transition-memory decoupling could become a standard add-on for TIGER-family models

7. **HAFAR: Hallucination-Aware Filtering and Augmentation Refinement for LLM-Augmented Recommender Systems (HAFAR)**
   * Affiliation: HSE University — *(Faisal Baber, Dmitry I. Ignatov, Majid Sohrabi — Faculty of Computer Science, HSE University, Moscow)*
   * Link: [arxiv.org/abs/2612.05834](https://arxiv.org/abs/2612.05834)
   * Venue: arXiv preprint, cs.IR with cs.LG cross-list (submitted 3 Dec 2026)
   * TL;DR: Audit every LLM-generated synthetic preference claim against the user's own interaction history before it enters the training graph, using a four-category claim taxonomy, per-user H-scores and a three-gate filter.
   * Key techniques:
     - Claim taxonomy (Supported / Contradicted / Unverifiable / Label-Unstable) built on an explicit evidence function against real interaction history
     - Per-user H-score plus three gates on user reliability, claim support and cross-seed stability
     - Shows accuracy-only evaluation selects harmful configurations: naive LLM augmentation inflates popularity (ARP +62.1 on ML-1M) while barely moving NDCG@10
     - Filter removes 91.3% of the ARP increase and restores long-tail coverage without recommender changes
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — the arXiv comments advertise a code release, but the linked [github.com/BaberFaisal/Hallucination-Aware-Filtering-for-LLM-Augmented-Recommender-Systems](https://github.com/BaberFaisal/Hallucination-Aware-Filtering-for-LLM-Augmented-Recommender-Systems) returns 404
     - **Novelty: 7/10** — treating hallucinated synthetic edges as a data-quality problem with a pre-training audit gate is a fresh angle on LLM-augmented recommenders
     - **Fairness: 8/10** — popularity bias and long-tail coverage are the paper's central metrics, quantifying how LLM augmentation quietly harms exposure diversity
     - **Robustness: 7/10** — significance testing and a three-period retraining simulation, though evaluation covers LightGCN only
     - **Impact: 6/10** — HSE University preprint without a venue yet, but the finding that accuracy-only comparisons select harmful LLM augmentation is a caution for the whole field

*Second pass, 23:20 HKT. All five `/list/<cat>/new` pages still showed Friday, 4 December 2026, already absorbed by the earlier December 5 run, so the strict 24-hour window held no new on-topic papers. The authoritative fallback chain was applied in full and is disclosed here: (1) `date_list = [2026-11-28, 2026-12-03, 2026-12-04]` — the missing dates inside the retained window, with Dec 3-4 already summarized in the first December 5 intro rather than given their own sections; (2) the second date-section title (`### Papers December 2`) through today; (3) last-3-month arXiv Atom / UI search plus curated CTR-scaling lists. Eight further genuinely new, strictly on-topic papers were found and verified absent from the 1,243-ID master dedup set (README + both docs indexes + all monthly archives). **3 are open-source**: SimTrace / 2609.38397 (9/10, 1,161-file MIT package with 452 Python sources and a five-environment synthetic trajectory dataset), H-CLARE / 2612.03416 (7/10, 31-file code-and-data release under the renamed `L2R-UET/H-CLARE` repo, no LICENSE, last pushed Dec 2025) and SAGE-PAIR / 2611.09728 (6/10, anonymous release whose README and requirements resolve while the repo root stays 401), so By Opensource goes 287 -> 290; the 30-leaf mindmap adds SimTrace, H-CLARE and SAGE-PAIR and drops RESELL (7/10), CURE (8/10) and SafeGEO (8/10), with all three layers surviving (Decision 12 / Representation 13 / Feature 4). CollabBank / 2611.40811 and MXL / 2611.39930 advertise repos that return 404, so both score 0/10. RLEF / 2612.03359 is the only RL-tagged paper and is added under `### RL / Reinforcement Learning`. No re-hits; no archive move needed because the oldest retained section is already Nov 25.*

8. **Omni-SID: Preserving Cross-Modal Retrieval Through Semantic Tokenization for Generative Recommendation (Omni-SID)**
   * Affiliation: ByteDance / Tencent / University of Chinese Academy of Sciences / Beijing University of Posts and Telecommunications — *(Junxiang Zeng, Haopeng Jin, Bingkang Shi, Tao Yu, Yifei Ma, Tianyu Zong)*
   * Link: [arxiv.org/abs/2611.40810](https://arxiv.org/abs/2611.40810)
   * Venue: arXiv preprint, cs.IR (submitted 30 Nov 2026)
   * TL;DR: A retrieval-preserving semantic tokenizer keeps near-boundary cross-modal rankings intact after quantization, then exports one catalog manifest to dense retrieval, autoregressive decoding, masked generation and slate scoring.
   * Key techniques:
     - Reconstruction commitment plus query-margin preservation over near-boundary candidate triples under a frozen omni-modal embedding provider
     - Partial-view coarse-prefix agreement gated by detached shared-evidence confidence, separating cross-view invariance from missing audio/video/image/text streams
     - Deterministic pairwise margin certificate characterizing when continuous top-K rankings survive quantization
     - Versioned catalog manifest shared by multiple downstream consumers under matched code budgets
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code for Omni-SID; the two GitHub URLs in the paper point to the MiniOneRec baseline and the Tencent WeMM-Embedding provider, not to this tokenizer
     - **Novelty: 8/10** — turning a retrieval-margin certificate into the tokenizer objective, rather than minimizing global reconstruction error, is a genuinely new generative-indexing criterion
     - **Fairness: 2/10** — missing-modality robustness is studied, but no user-group or item-exposure fairness audit
     - **Robustness: 8/10** — formal top-K preservation certificate, matched code budgets and evaluation across audio-video retrieval and multimodal recommendation benchmarks
     - **Impact: 7/10** — ByteDance / Tencent authorship and a single code assignment serving five consumers, though still an unrefereed preprint

9. **Directed Upstream Learning: Steering Auxiliary Models for Frozen Recommenders (DUL)**
   * Affiliation: University of Pennsylvania / Meta / Virginia Polytechnic Institute and State University — *(Weiqing He, Yassine Abbahaddou, Siyuan Gao, Kun Han, Jiaxiang Li, Max Fan)*
   * Link: [arxiv.org/abs/2612.04678](https://arxiv.org/abs/2612.04678)
   * Venue: WSDM 2027; arXiv preprint, cs.IR (submitted 2 Dec 2026)
   * TL;DR: Instead of retraining a serving-critical ranker, DUL adapts an upstream model along the recommendation gradient while semantic and geometric anchors stop it collapsing into a ranker-specific corrector.
   * Key techniques:
     - Frozen downstream ranker with a lightweight additive interface from an independently developed upstream model
     - Recommendation supervision used only as an adaptation direction, not as the sole objective
     - Semantic anchor preserves the upstream task; geometric anchor limits drift from pretrained representation geometry
     - Evaluation across four frozen downstream architectures and thirteen datasets spanning 2K to 2M users
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code or data release linked from the paper
     - **Novelty: 7/10** — reverse adaptation with anchored directional steering is a fresh answer to the frozen-ranker constraint
     - **Fairness: 1/10** — no bias, exposure or distributional fairness analysis
     - **Robustness: 9/10** — improves the downstream-only baseline in all 52 settings and direct fine-tuning in 45, with transfer to unseen targets and content encoders
     - **Impact: 8/10** — WSDM 2027 acceptance and a Meta-authored recipe for production systems where retraining the ranker is too risky

10. **Hypergraph Reasoning and Clustering-based Aspect Enhancement for Explainable Recommendation (H-CLARE)**
   * Affiliation: VNU University of Engineering and Technology / Delft University of Technology — *(Quang-Huy Nguyen, Duc-Hoang Pham, Huy-Son Nguyen, Cam-Van Thi Nguyen, Duc-Trong Le, Hoang-Quynh Le)*
   * Link: [arxiv.org/abs/2612.03416](https://arxiv.org/abs/2612.03416)
   * Venue: arXiv preprint, cs.IR (submitted 2 Dec 2026; initial submission prior to peer review)
   * TL;DR: A user-item-aspect hypergraph plus multi-scale clustering feeds retrieved, verifiable aspect evidence into LLM fine-tuning, cutting explanation hallucination while keeping the graph scalable.
   * Key techniques:
     - User-item-aspect hypergraph modeling triadic semantic relations with dual-stage node-hyperedge attention
     - Multi-scale clustering of users and items for efficient retrieval of aspect descriptors under sparsity
     - Retrieval-augmented LLM fine-tuning aligned to verifiable aspect signals to reduce hallucination
     - Up to +12.09% BERTScore-Precision and +20.88% BARTScore on Yelp, Amazon and Google
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 7/10** — [github.com/L2R-UET/H-CLARE](https://github.com/L2R-UET/H-CLARE), 31 files with 10 Python sources, code and datasets as promised in the paper; no LICENSE and last pushed Dec 2025, so reproducibility is partial
     - **Novelty: 7/10** — combining higher-order hypergraph reasoning with cluster-retrieved evidence for grounded recommendation explanations is a solid but incremental synthesis
     - **Fairness: 3/10** — hallucination reduction improves explanation faithfulness, but no group-fairness metric is reported
     - **Robustness: 6/10** — three datasets and explicit stability reporting, yet only an initial unrefereed submission
     - **Impact: 6/10** — a useful explainability recipe without a confirmed venue or industrial deployment

11. **RLEF: Reinforcement Learning from Ecosystem Feedback for LLM-Powered Industrial Retrieval (RLEF)**
   * Affiliation: Meta Platforms, Inc. / University of Virginia — *(Ziwei Guan, Shivani Modi, Buyun Zhang, Liang Luo, Zhengyu Zhang, Dong Liang)*
   * Link: [arxiv.org/abs/2612.03359](https://arxiv.org/abs/2612.03359)
   * Venue: WSDM 2027 Findings; arXiv preprint, cs.IR (submitted 2 Dec 2026)
   * TL;DR: Sparse attributed conversions are blended with qualified off-loop engagement into a rank-based reward, letting an LLM generator be post-trained directly against the frozen serving index.
   * Key techniques:
     - Ecosystem feedback turns attributed conversions and off-loop engagement into a rank-based reward over the serving candidate index
     - On-policy rollouts scored by the frozen production encoder and serving-time index, rewarding profiles that outrank hard negatives
     - Five independent offline runs with +10.6% recall@200 over a reward-filtered distillation baseline
     - Two-stage production rollout: semantic-profile path +2.1% topline / +1.0% CVR, then RLEF generator +2.79% / +0.8%
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — no public code, data or checkpoint; the serving index and production encoder are proprietary
     - **Novelty: 8/10** — using the deployed retrieval ecosystem itself as the reward source for generator RL is a distinct departure from language-only post-training
     - **Fairness: 2/10** — no advertiser-side or user-group fairness audit of the rank-based reward
     - **Robustness: 8/10** — five runs, reward-source ablations and transfer tests over nine dense encoders, plus two live launches
     - **Impact: 9/10** — WSDM 2027 Findings with quantified production gains in mobile app advertising at a major platform

12. **CollabBank: Compact Collaborative Memory for Accurate Federated Recommendation (CollabBank)**
   * Affiliation: Soongsil University — *(Daewon Gwak, Jaehyun Park, Hanvit Lee, Gyuwon Je, Jinhong Jung)*
   * Link: [arxiv.org/abs/2611.40811](https://arxiv.org/abs/2611.40811)
   * Venue: WSDM 2027 Findings; arXiv preprint, cs.IR (submitted 30 Nov 2026)
   * TL;DR: Federated collaboration becomes a single-round retrieval over compact server-side semantic memories, replacing repeated client-server optimization rounds.
   * Key techniques:
     - Pretrained language-model item embeddings build a small shared basis of semantic item groups
     - Collaborative evidence distilled from client groups with similar semantic patterns into separate memory-bank entries
     - Single-round client query retrieves and combines query-relevant memories to complement local recommendation
     - Explicit separation of distinct behavioral patterns avoids transferring irrelevant cross-client signals
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — the paper promises `github.com/daewongwak/CollabBank` with code, datasets and an online appendix, but the repository returns 404
     - **Novelty: 7/10** — reframing federated collaboration as retrieval over a distilled memory bank is a clear structural change from iterative federated optimization
     - **Fairness: 3/10** — raw interactions stay on clients, which protects privacy, but no group-fairness or exposure analysis is reported
     - **Robustness: 6/10** — strong accuracy against competitors on standard benchmarks, with no online test and an unavailable artifact
     - **Impact: 7/10** — WSDM 2027 Findings and a one-round design attractive for latency- and privacy-constrained serving

13. **Unified Slate and Top-k User Modeling Under the Mixed Multinomial Logit Model (MXL)**
   * Affiliation: Radboud University / University of Amsterdam — *(Thorsten Krause, Harrie Oosterhuis)*
   * Link: [arxiv.org/abs/2611.39930](https://arxiv.org/abs/2611.39930)
   * Venue: SIGIR-AP 2026; arXiv preprint, cs.IR (submitted 29 Nov 2026)
   * TL;DR: A theoretically grounded mixed logit model unifies top-k ranking and slate recommendation in one lightweight replacement for multi-embedding systems.
   * Key techniques:
     - Mixed multinomial logit captures competing items when users choose one item from a slate
     - Learns the importance of different user needs and substitutes in a generalistic framework
     - Implementation compatible with common matrix-factorization recommenders, avoiding complex slate-specific architectures
     - Matches or beats top-k baselines while producing more relevant and more diverse slates
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 0/10** — the first-page `github.com/krauthor/MXL4Slates` link returns 404 at indexing time
     - **Novelty: 6/10** — importing a classical econometric choice model to unify two recommendation tasks is elegant but not a new model family
     - **Fairness: 4/10** — explicitly targets slate diversity, though without a formal fairness criterion
     - **Robustness: 6/10** — theoretical grounding plus synthetic and real-world evaluation, limited to matrix-factorization backbones
     - **Impact: 7/10** — SIGIR-AP 2026 acceptance and a low-cost path to serving relevance and diversity from one model

14. **SAGE-PAIR: Source-Pretrained Routed Residual Adaptation for Sparse-Feedback Recommendation (SAGE-PAIR)**
   * Affiliation: Southwest Jiaotong University / Peking University / Guangzhou University — *(Weiqing Zeng, Zida Yang, Guquan You, Jiexin Zheng, Cong Wang)*
   * Link: [arxiv.org/abs/2611.09728](https://arxiv.org/abs/2611.09728)
   * Venue: arXiv preprint, cs.IR (submitted 6 Nov 2026)
   * TL;DR: When only 0.05-1.0% target labels are available, SAGE-PAIR transfers a source-pretrained residual space and calibrates it instead of relearning a target-specific recommender.
   * Key techniques:
     - Low-dimensional global residual pretrained on an adjacent source period
     - Soft router over residual experts conditioned on source user profiles
     - Target feedback calibrates the residual state, with millisecond-scale adaptation and inference costs
     - +1.77% relative NDCG@10 on locked KuaiSAR-v2, plus +0.25% from routed experts over source-pretrained PAIR
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 6/10** — anonymous `anonymous.4open.science/r/SAGE-PAIR-610E` release with a resolvable README and requirements file, but the repo root returns 401 and there is no LICENSE, dataset bundle or maintenance identity
     - **Novelty: 7/10** — identifiability of the correction space, rather than label count, is a well-argued new lens on sparse-feedback adaptation
     - **Fairness: 2/10** — no group-fairness analysis; routed personalization is not itself a fairness guarantee
     - **Robustness: 7/10** — locked test split, matched LoRA and Adapter-Tuning baselines, and a core-protocol ablation, but a single target platform
     - **Impact: 6/10** — cheap adaptation is practically relevant, yet the result is a modest gain from an unrefereed preprint

15. **SimTrace: Semantically Faithful Multimodal Clickstream Generation from Real User Trajectories (SimTrace)**
   * Affiliation: Shopify / Columbia University — *(Yunan Li, Lingyun Wang, et al.)*
   * Link: [arxiv.org/abs/2609.38397](https://arxiv.org/abs/2609.38397)
   * Venue: arXiv preprint, cs.IR (submitted 29 Sep 2026; work done at Shopify)
   * TL;DR: Real activity logs are anonymized into representative trajectories, replayed in a twin web environment by an LLM teacher agent, and turned into fine-grained multimodal clickstreams for user modeling.
   * Key techniques:
     - Representative-session selection from noisy private logs with Microsoft Clarity and PostHog integration
     - Website-agnostic twin sandbox reconstructing page observations without exposing raw proprietary data
     - Teacher computer-use agent generates timestamped action records paired with page HTML and screenshots
     - Beats competing baselines on 7 of 8 fidelity metrics; +11% next-action prediction when synthetic data augments real data
   * Scores (Opensource? / Novelty / Fairness / Robustness / Impact):
     - **Opensource?: 9/10** — [github.com/agentic-foundation-modeling-research/SimTrace](https://github.com/agentic-foundation-modeling-research/SimTrace), MIT-licensed 1,161-file package with 452 Python sources, data collection / generation / training modules, a five-environment synthetic dataset and a Nov 2026 push
     - **Novelty: 8/10** — grounding synthetic clickstreams in real trajectories through a twin environment is a substantive step beyond persona-only user simulation
     - **Fairness: 3/10** — abstracts and anonymizes private logs, but does not audit demographic or behavioral bias in the generated population
     - **Robustness: 8/10** — eight fidelity metrics, multiple downstream tasks, real-vs-synthetic and augmentation comparisons across five e-commerce environments
     - **Impact: 8/10** — a reusable open resource for privacy-constrained user modeling and recommender evaluation from Shopify / Columbia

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
| 9/10 | Latent Readouts for LLM-Based Recommendation (ReadRec) — University of Chinese Academy of Sciences, arXiv 2612.21451 — [github.com/LIZESHENG13/ReadRec](https://github.com/LIZESHENG13/ReadRec) |
| 9/10 | Familiarity-Aware Score Adjustment for Recommendation: An Empirical Study Across Five Tasks (Familiarity-Aware) — Tsinghua University, arXiv 2612.07549 — [github.com/LiangChen-SJTU/familiarity-aware-recommendation](https://github.com/LiangChen-SJTU/familiarity-aware-recommendation) |
| 9/10 | Lost in the Expansion: Anchor-Guided Tuning for Expansion-Robust LLM Reranking (AGLET) — UESTC / EdUHK / Western Sydney University / A*STAR, AAAI 2027, arXiv 2612.18476 — [github.com/BdLI-group/AGLET](https://github.com/BdLI-group/AGLET) |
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
| 8.5/10 | Factorized Latent Reasoning for LLM-based Recommendation (FLR) |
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
| 3/10 | Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach (SIRIUS) |
| 3/10 | PVTG / Personalized Video Thumbnail Generation |
| 3/10 | SAGE: Semantic Attribute Graphs for Multi-Entity Visual Retrieval (SAGE) |
| 3/10 | STORM: Stepwise Token Optimization with Reward-Guided Beam Search |
| 3/10 | Tail-Aware Adaptive-k: Query-Adaptive Context Selection for Retrieval-Augmented Generation (TAA-k) |
| 3/10 | TimeRoute: Time-Aware Modality Routing and Diffusion for Multi-Modal Recommendation (TimeRoute) |
| 2/10 | Verifiable Reasoning for LLM-based Generative Recommendation (VRec) |
| 1/10 | TSPORec: Token Selection via Preference Optimization for LLM-Based Sequential Recommendation (TSPORec) |

**Count:** 312 papers as of December 15.

---

## By Keyword

### Beam Search Decoding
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

### RL / Reinforcement Learning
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
- Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization Approach (SIRIUS)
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
See [Full keyword index](docs/by_keyword.md) for all other categories.

---

## By Affiliation

See [Papers by Affiliation](docs/by_affiliation.md).

