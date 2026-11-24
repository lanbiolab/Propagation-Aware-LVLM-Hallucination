<div align="center">

# Propagation-Aware LVLM Hallucination

**From prior seeding to long-range cascading — a reading list of papers, benchmarks, and mitigation methods**
**for hallucination in large vision-language models (LVLMs)**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Papers](https://img.shields.io/badge/159-papers-blue)
![Benchmarks](https://img.shields.io/badge/29-benchmarks-orange)
![Methods](https://img.shields.io/badge/54-mitigation%20methods-purple)

Companion to the survey **Hallucination in Large Vision-Language Models: A Propagation-Aware Survey**
[https://github.com/lanbiolab/Propagation-Aware-LVLM-Hallucination](https://github.com/lanbiolab/Propagation-Aware-LVLM-Hallucination)

![Propagation-aware framework](assets/framework.png)

</div>

> **News:** repository created (2026-11), with the benchmark observability index and the mitigation matrix. The survey is under review at *ACM Computing Surveys*.

## Overview

Hallucination research is usually organized by cause or by method. This list organizes it by **where a claim goes wrong and how it travels**: prior seeding gives an unsupported candidate an initial advantage, representation failure dilutes the visual evidence, decoding amplification selects the wrong continuation, and long-range cascading reuses it across reasoning steps, turns, and modalities.

Seven parts follow that path — foundations, probes, sources, dynamics, long-form propagation, evaluation, mitigation — and each ends with the papers the survey cites for it. Two comparison tables carry most of the detail: the **benchmark observability index** (29 benchmarks, L1–L3) and the **mitigation matrix** (54 methods by position × mechanism × scope).

| Stage | What happens | Where it is studied |
| :-- | :-- | :-- |
| **1. Prior seeding** | Priors, instruction bias, and data co-occurrence favour an unsupported candidate | Part 3 |
| **2. Representation failure** | Visual evidence is diluted, misaligned, or drowned by distractors in the decoder | Parts 2, 4 |
| **3. Decoding amplification** | Candidate ranking picks an unsupported continuation even when a grounded one exists | Part 4 |
| **4. Long-range cascading** | Unsupported text becomes context and is reused across steps, turns, and modalities | Part 5 |

![Timeline of representative studies](assets/timeline.png)

_Diagnosis, evaluation, and mitigation, in order: the research timeline behind this list._

![Intervention positions](assets/fig-interventions.svg)

_The five intervention positions used in the mitigation matrix._

## Contents

- [1. Foundations](#1-foundations)
- [2. Diagnostic Probes](#2-diagnostic-probes)
- [3. Sources](#3-sources)
- [4. Propagation Dynamics](#4-propagation-dynamics)
- [5. Long-Form Propagation](#5-long-form-propagation)
- [6. Benchmarks & Metrics](#6-benchmarks-metrics)
- [7. Mitigation](#7-mitigation)
- [8. Related Surveys](#8-related-surveys)
- [9. Open Challenges](#9-open-challenges)
- [Contributing](#contributing)
- [Citation](#citation)

## Must-Read Papers

| Paper | Venue | Year | Why it matters |
| :-- | :--: | :--: | :-- |
| **[Object Hallucination in Image Captioning](https://arxiv.org/abs/1809.02156)** | EMNLP | 2018 | The original object-hallucination metric for image captioning. |
| **[Evaluating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2305.10355)** | EMNLP | 2023 | POPE: the de facto entry point for LVLM hallucination evaluation. |
| **[AMBER: An LLM-free Multi-dimensional Benchmark for MLLMs Hallucination Evaluation](https://arxiv.org/abs/2311.07397)** | EMNLP | 2024 | LLM-free evaluation of existence, attributes, relations, and captions. |
| **[HallusionBench: An Advanced Diagnostic Suite for Entangled Language Hallucination and Visual Illusion](https://arxiv.org/abs/2310.14566)** | CVPR | 2024 | Separates visual dependence from parametric knowledge. |
| **[MIRAGE: Assessing Hallucination in Multimodal Reasoning Chains](https://arxiv.org/abs/2505.24238)** | NeurIPS | 2025 | Process-level evaluation of intermediate reasoning steps (L2). |
| **[MHALO: Evaluating MLLMs as Fine-grained Hallucination Detectors](https://doi.org/10.18653/v1/2025.findings-acl.478)** | Findings of ACL | 2025 | Token-level detection across twelve hallucination types (L3). |
| **[Investigating and Mitigating the Multimodal Hallucination Snowballing](https://arxiv.org/abs/2407.00569)** | ACL | 2024 | Defines multi-turn hallucination snowballing. |
| **[Mitigating Hallucination in Large Multi-Modal Models via Robust Instruction Tuning](https://arxiv.org/abs/2306.14565)** | ICLR | 2024 | LRV-Instruction: canonical seed-level intervention. |
| **[OPERA: Over-Trust Penalty and Retrospection-Allocation](https://arxiv.org/abs/2311.17911)** | CVPR | 2024 | Canonical amplification-level decoding intervention. |
| **[Mitigating Object Hallucinations through Visual Contrastive Decoding](https://arxiv.org/abs/2311.16922)** | CVPR | 2024 | Visual contrastive decoding that suppresses language-prior shortcuts. |

## 1. Foundations

How a visual encoder, a cross-modal interface, and an autoregressive decoder pass visual evidence into each generated token — and why a static error taxonomy is not enough.

| Topic | Paper | Venue | Year |
| :-- | :-- | :--: | :--: |
| 1.1 Architecture | **[BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models](https://arxiv.org/abs/2301.12597)** | ICML | 2023 |
| 1.1 Architecture | **[Flamingo: A Visual Language Model for Few-Shot Learning](https://arxiv.org/abs/2204.14198)** | NeurIPS | 2022 |
| 1.1 Architecture | **[Improved Baselines with Visual Instruction Tuning](https://arxiv.org/abs/2310.03744)** | CVPR | 2024 |
| 1.1 Architecture | **[Visual Instruction Tuning](https://arxiv.org/abs/2304.08485)** | NeurIPS | 2023 |
| 1.3 Static to dynamic | **[Adaptive Residual-Update Steering for Low-Overhead Hallucination Mitigation in Large Vision-Language Models](https://arxiv.org/abs/2511.10292)** | ICML | 2026 |
| 1.3 Static to dynamic | **[Curing Semantic Drift: A Dynamic Approach to Grounding Generation in Large Vision-Language Models](https://arxiv.org/abs/2506.21509)** | arXiv | 2025 |
| 1.3 Static to dynamic | **[Finding the Correct Visual Evidence Without Forgetting: Mitigating Hallucination in LVLMs via Inter-Layer Visual Attention Discrepancy](https://arxiv.org/abs/2605.20965)** | ICML | 2026 |
| 1.3 Static to dynamic | **[One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination](https://arxiv.org/abs/2603.10360)** | CVPR | 2026 |
| 1.3 Static to dynamic | **[Rethinking Visual Neglect: Steering via Context-Preference for MLLM Hallucination Mitigation](https://arxiv.org/abs/2605.27993)** | arXiv | 2026 |
| 1.4 Scope | **[Chameleon: Mixed-Modal Early-Fusion Foundation Models](https://arxiv.org/abs/2405.09818)** | arXiv | 2024 |

_12 papers cited here; the 10 most frequently discussed are shown. The complete list is in the survey._

## 2. Diagnostic Probes

Probes isolate the conditions under which grounding fails: they remove visual evidence, read decoder internals, track successive decisions, or run controlled counterfactuals.

![Diagnostic Probes figure](assets/probing.png)

_Probe families across inputs, decoder layers, generation steps, and behaviour._

| Topic | Paper | Venue | Year |
| :-- | :-- | :--: | :--: |
| 2.1 Input probes | **[CRoPS: A Training-Free Hallucination Mitigation Framework for Vision-Language Models](https://arxiv.org/abs/2601.00659)** | TMLR | 2026 |
| 2.1 Input probes | **[See What You Are Told: Visual Attention Sink in Large Multimodal Models](https://arxiv.org/abs/2503.03321)** | ICLR | 2025 |
| 2.2 Layer probes | **[CausalLens: Sensitivity-Guided Multi-Head Causal Intervention for Hallucination Mitigation in Large Vision-Language Models](https://scholar.google.com/scholar?q=CausalLens:+Sensitivity-Guided+Multi-Head+Causal+Intervention+for+Hallucination+Mitigation+in+Large+Vision-Language+Models)** | CVPR | 2026 |
| 2.2 Layer probes | **[REVIS: Sparse Latent Steering to Mitigate Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2602.11824)** | ICML | 2026 |
| 2.3 Decoding-step | **[GenCeption: Evaluate Vision LLMs with Unlabeled Unimodal Data](https://arxiv.org/abs/2402.14973)** | CSL | 2025 |
| 2.4 Behavioural | **[Evaluating and Mitigating Object Hallucination in Large Vision-Language Models: Can They Still See Removed Objects?](https://doi.org/10.18653/v1/2025.naacl-long.349)** | NAACL | 2025 |
| 2.4 Behavioural | **[Evaluating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2305.10355)** | EMNLP | 2023 |
| 2.4 Behavioural | **[How Easy is It to Fool Your Multimodal LLMs? An Empirical Analysis on Deceptive Prompts](https://arxiv.org/abs/2402.13220)** | arXiv | 2024 |
| 2.4 Behavioural | **[The Instinctive Bias: Spurious Images Lead to Illusion in MLLMs](https://arxiv.org/abs/2402.03757)** | EMNLP | 2024 |
| 2.4 Behavioural | **[TruthPrInt: Mitigating Large Vision-Language Models Object Hallucination via Latent Truthful-Guided Pre-Intervention](https://arxiv.org/abs/2503.10602)** | ICCV | 2025 |

_15 papers cited here; the 10 most frequently discussed are shown. The complete list is in the survey._

## 3. Sources

Where unsupported content is seeded: language priors and instruction bias, conflicts between knowledge sources, caption bias and co-occurrence, and failures that survive the visual-neglect explanation.

| Topic | Paper | Venue | Year |
| :-- | :-- | :--: | :--: |
| 3.1 Language priors | **[Instruction Lens Score: Your Instruction Contributes a Powerful Object Hallucination Detector for Multimodal Large Language Models](https://arxiv.org/abs/2605.12258)** | ICML | 2026 |
| 3.1 Language priors | **[NoLan: Mitigating Object Hallucinations in Large Vision-Language Models via Dynamic Suppression of Language Priors](https://arxiv.org/abs/2602.22144)** | arXiv | 2026 |
| 3.1 Language priors | **[When Prompts Override Vision: Prompt-Induced Hallucinations in LVLMs](https://arxiv.org/abs/2604.21911)** | arXiv | 2026 |
| 3.2 Knowledge conflicts | **[Benchmarking Multimodal Knowledge Conflict for Large Multimodal Models](https://arxiv.org/abs/2505.19509)** | AAAI | 2026 |
| 3.2 Knowledge conflicts | **[Pixels Versus Priors: Controlling Knowledge Priors in Vision-Language Models through Visual Counterfacts](https://arxiv.org/abs/2505.17127)** | EMNLP | 2025 |
| 3.3 Data bias | **[Causal-HalBench: Uncovering LVLMs Object Hallucinations Through Causal Intervention](https://arxiv.org/abs/2511.10268)** | AAAI | 2026 |
| 3.3 Data bias | **[CIEM: Contrastive Instruction Evaluation Method for Better Instruction Tuning](https://arxiv.org/abs/2309.02301)** | arXiv | 2023 |
| 3.3 Data bias | **[HalluciDoctor: Mitigating Hallucinatory Toxicity in Visual Instruction Data](https://arxiv.org/abs/2311.13614)** | CVPR | 2024 |
| 3.3 Data bias | **[Mitigating Hallucination in Large Multi-Modal Models via Robust Instruction Tuning](https://arxiv.org/abs/2306.14565)** | ICLR | 2024 |
| 3.4 Beyond visual neglect | **[Treble Counterfactual VLMs: A Causal Approach to Hallucination](https://arxiv.org/abs/2503.06169)** | Findings of EMNLP | 2025 |

_17 papers cited here; the 10 most frequently discussed are shown. The complete list is in the survey._

## 4. Propagation Dynamics

Once a preference is seeded, generation can amplify it: visual evidence attenuates, redundant tokens compete for attention, and decoding can rank an unsupported continuation above a grounded one.

![Propagation Dynamics figure](assets/propagation.png)

_Signal attenuation, representation interference, and decoding amplification._

| Topic | Paper | Venue | Year |
| :-- | :-- | :--: | :--: |
| 4.1 Attenuation | **[More Thought, Less Accuracy? On the Dual Nature of Reasoning in Vision-Language Models](https://arxiv.org/abs/2509.25848)** | ICLR | 2026 |
| 4.1 Attenuation | **[Revisit What You See: Revealing Visual Semantics in Vision Tokens to Guide LVLM Decoding](https://arxiv.org/abs/2506.09522)** | ACL | 2026 |
| 4.2 Token noise | **[ARTS: Alleviating Hallucinations in Large Vision-Language Models via Redundancy-Aware Token Selection](https://openreview.net/forum?id=6bvAX4PPdG)** | Preprint | 2025 |
| 4.3 Drift | **[Inject to Heal: Alleviating Hallucination in LVLMs via Context Embedding Injection](https://doi.org/10.18653/v1/2026.findings-acl.2048)** | Findings of ACL | 2026 |
| 4.4 Phenomena | **[EFUF: Efficient Fine-Grained Unlearning Framework for Mitigating Hallucinations in Multimodal Large Language Models](https://arxiv.org/abs/2402.09801)** | EMNLP | 2024 |
| 4.4 Phenomena | **[HallE-Control: Controlling Object Hallucination in Large Multimodal Models](https://arxiv.org/abs/2310.01779)** | arXiv | 2024 |
| 4.4 Phenomena | **[OPERA: Alleviating Hallucination in Multi-Modal Large Language Models via Over-Trust Penalty and Retrospection-Allocation](https://arxiv.org/abs/2311.17911)** | CVPR | 2024 |
| 4.4 Phenomena | **[Pensieve: Retrospect-then-Compare Mitigates Visual Hallucination](https://arxiv.org/abs/2403.14401)** | arXiv | 2024 |
| 4.4 Phenomena | **[VIGC: Visual Instruction Generation and Correction](https://arxiv.org/abs/2308.12714)** | AAAI | 2024 |

## 5. Long-Form Propagation

Earlier outputs become the evidence later outputs rely on — across reasoning chains, dialogue turns, video timelines, and competing modalities.

| Topic | Paper | Venue | Year |
| :-- | :-- | :--: | :--: |
| 5.1 Visual forgetting | **[ACT Now: Preempting LVLM Hallucinations via Adaptive Context Integration](https://arxiv.org/abs/2604.00983)** | arXiv | 2026 |
| 5.1 Visual forgetting | **[Mitigating Visual Forgetting via Take-along Visual Conditioning for Multi-modal Long CoT Reasoning](https://arxiv.org/abs/2503.13360)** | ACL | 2025 |
| 5.2 Snowballing | **[Investigating and Mitigating the Multimodal Hallucination Snowballing in Large Vision-Language Models](https://arxiv.org/abs/2407.00569)** | ACL | 2024 |
| 5.2 Snowballing | **[MM-Snowball: Evaluating and Mitigating Hallucination Snowballing in Multimodal Multi-Turn Dialogue](https://arxiv.org/abs/2606.00622)** | ICML | 2026 |
| 5.3 Video | **[ARGUS: Hallucination and Omission Evaluation in Video-LLMs](https://arxiv.org/abs/2506.07371)** | ICCV | 2025 |
| 5.3 Video | **[EventHallusion: Diagnosing Event Hallucinations in Video LLMs](https://arxiv.org/abs/2409.16597)** | arXiv | 2024 |
| 5.3 Video | **[Mementos: A Comprehensive Benchmark for Multimodal Large Language Model Reasoning over Image Sequences](https://arxiv.org/abs/2401.10529)** | ACL | 2024 |
| 5.3 Video | **[TempCompass: Do Video LLMs Really Understand Videos?](https://arxiv.org/abs/2403.00476)** | Findings of ACL | 2024 |
| 5.3 Video | **[VidHalluc: Evaluating Temporal Hallucinations in Multimodal Large Language Models for Video Understanding](https://arxiv.org/abs/2412.03735)** | CVPR | 2025 |
| 5.4 Cross-modal | **[AVCD: Mitigating Hallucinations in Audio-Visual Large Language Models through Contrastive Decoding](https://arxiv.org/abs/2505.20862)** | NeurIPS | 2025 |

_11 papers cited here; the 10 most frequently discussed are shown. The complete list is in the survey._

## 6. Benchmarks & Metrics

Evaluation organized by observability: **L1** endpoint scoring, **L2** process observation, and **L3** fine-grained localization, complemented by work on metric reliability, judges, and contamination.

![Benchmarks & Metrics figure](assets/fig-observability.svg)

_Evaluation by observability: L1 endpoint, L2 process, L3 localization._

### 6.1 Benchmark Observability Index

29 benchmarks grouped by what a protocol can inspect.

| Benchmark | Year | Level | Modality | What it examines | Code |
| :-- | :--: | :--: | :--: | :-- | :--: |
| **[POPE](https://arxiv.org/abs/2305.10355)** | 2023 | L1 | Image | Object existence; random, popular, and adversarial negatives | [code](https://github.com/shiyixu45/POPE_v2) |
| **[CIEM](https://arxiv.org/abs/2309.02301)** | 2023 | L1 | Image | Object existence, properties, and actions | — |
| **[EMMA](https://arxiv.org/abs/2309.04041)** | 2023 | L1 | Image | Object existence, properties, actions, and placement | — |
| **[Merlim](https://arxiv.org/abs/2312.02219)** | 2025 | L1 | Image | Recognition, relations, counting, and edited images | [code](https://github.com/ojedaf/MERLIM) |
| **[MME](https://arxiv.org/abs/2306.13394)** | 2025 | L1 | Image | Perception and cognition tasks | [code](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models/tree/Evaluation) |
| **[HallusionBench](https://arxiv.org/abs/2310.14566)** | 2024 | L1 | Image | Visual dependence and parametric knowledge | [code](https://github.com/tianyilab/HallusionBench) |
| **[MM-SAP](https://arxiv.org/abs/2401.07529)** | 2024 | L1 | Image | Answerability and perceptual self-awareness | [code](https://github.com/YHWmz/MM-SAP) |
| **[VHTest](https://arxiv.org/abs/2402.14683)** | 2024 | L1 | Image | Synthesized visual hallucination cases | [code](https://github.com/wenhuang2000/VHTest) |
| **[CHAIR](https://arxiv.org/abs/1809.02156)** | 2018 | L1 | Image | Unsupported objects in captions | [code](https://github.com/LisaAnne/Hallucination) |
| **[AMBER](https://arxiv.org/abs/2311.07397)** | 2024 | L1 | Image | Existence, attributes, relations, and caption objects | [code](https://github.com/junyangwang0410/AMBER) |
| **[MAD-Bench](https://arxiv.org/abs/2402.13220)** | 2024 | L1 | Image | Responses to deceptive prompts | — |
| **[CorrelationQA](https://arxiv.org/abs/2402.03757)** | 2024 | L1 | Image | Responses to misleading visual inputs | [code](https://github.com/MasaiahHan/CorrelationQA) |
| **[Mementos](https://arxiv.org/abs/2401.10529)** | 2024 | L1 | Image | Objects and events across image sequences | [code](https://github.com/umd-huanglab/Mementos) |
| **[UniHD](https://arxiv.org/abs/2402.03190)** | 2024 | L1 | Image | Claim verification across image-to-text and text-to-image tasks | — |
| **[ROHE](https://doi.org/10.18653/v1/2025.naacl-long.349)** | 2025 | L1 | Image | Recognition of digitally removed objects | — |
| **[MMKC-Bench](https://arxiv.org/abs/2505.19509)** | 2026 | L1 | Image | Multimodal knowledge conflicts | [code](https://github.com/MLLMKCBENCH/MLLMKC) |
| **[ConflictVis](https://arxiv.org/abs/2410.08145)** | 2025 | L1 | Image | Commonsense-level vision--knowledge conflicts | [code](https://github.com/xyliu-cs/ConflictVIS) |
| **[PhD](https://arxiv.org/abs/2403.11116)** | 2025 | L1 | Image | Recognition tasks and adversarial questioning modes | [code](https://github.com/jiazhen-code/PhD) |
| **[FIHA](https://doi.org/10.18653/v1/2025.findings-acl.622)** | 2025 | L1 | Image | Object, attribute, and relation questions from scene graphs | [code](https://github.com/confidentzzzs/FIHA) |
| **[Bi-Eval](https://openreview.net/forum?id=PkYpQohQH9)** | 2026 | L1 | Image | Human--model bidirectional caption comparison | [code](https://openreview.net/pdf?id=mWJ0EBxCqc) |
| **[PRE-HAL](https://arxiv.org/abs/2506.19513)** | 2025 | L1 | Image | Perception and reasoning cases; evidential conflict | [code](https://github.com/HT86159/Evidential-Conflict) |
| **[ARGUS](https://arxiv.org/abs/2506.07371)** | 2025 | L1 | Video | Hallucinations and omissions in video descriptions | [code](https://github.com/JARVVVIS/argus) |
| **[VidHalluc](https://arxiv.org/abs/2412.03735)** | 2025 | L1 | Video | Action, temporal-order, and transition errors | [code](https://people-robots.github.io/vidhalluc) |
| **[SHALE](https://arxiv.org/abs/2508.09584)** | 2025 | L1 | Image | Faithfulness and factuality under fine-grained perturbations | [code](https://github.com/BeiiiY/SHALE) |
| **[AVHBench](https://arxiv.org/abs/2410.18325)** | 2025 | L1 | Audio-Visual | Hallucination under joint audio--visual evidence | [code](https://github.com/kaist-ami/AVHBench) |
| **[GenCeption](https://arxiv.org/abs/2402.14973)** | 2025 | L2 | Image | Semantic consistency across generation cycles | [code](https://github.com/EQTPartners/GenCeption) |
| **[MIRAGE](https://arxiv.org/abs/2505.24238)** | 2025 | L2 | Image | Final answers, intermediate steps, and reasoning chains | [code](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b238324b309da12c7446d92c14db9f7e-Abstract-Conference.html) |
| **[MHALO](https://doi.org/10.18653/v1/2025.findings-acl.478)** | 2025 | L3 | Image | Token-level detection across twelve hallucination types | [code](https://aclanthology.org/2025.findings-acl.478/) |
| **[HalLoc](https://arxiv.org/abs/2506.10286)** | 2025 | L3 | Image | Token-level localization with graded confidence | [code](https://github.com/dbsltm/cvpr25_halloc) |

### 6.2 Metrics, Judges, and Reliability

| Topic | Paper | Venue | Year |
| :-- | :-- | :--: | :--: |
| 6.1 Endpoint (L1) | **[FREAK: A Fine-grained Hallucination Evaluation Benchmark for Advanced MLLMs](https://arxiv.org/abs/2603.19765)** | ICLR | 2026 |
| 6.1 Endpoint (L1) | **[Negative Object Presence Evaluation (NOPE) to Measure Object Hallucination in Vision-Language Models](https://arxiv.org/abs/2310.05338)** | ALVR | 2024 |
| 6.2 Process (L2) | **[Benchmarking Fine-Grained Error Detection in Multimodal Reasoning](https://doi.org/10.18653/v1/2026.acl-long.2068)** | ACL | 2026 |
| 6.2 Process (L2) | **[FaithScore: Fine-grained Evaluations of Hallucinations in Large Vision-Language Models](https://arxiv.org/abs/2311.01477)** | Findings of EMNLP | 2024 |
| 6.3 Localization (L3) | **[Can Humans Dream of Electric Sheep? Human-Written Samples for Fine-Grained Vision-and-Language Hallucination Benchmarking](https://arxiv.org/abs/2608.01021)** | EMNLP | 2026 |
| 6.4 Metrics & reliability | **[Analyzing and Mitigating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2310.00754)** | ICLR | 2024 |
| 6.4 Metrics & reliability | **[Beyond hallucinations: Enhancing lvlms through hallucination-aware direct preference optimization](https://arxiv.org/abs/2311.16839)** | arXiv | 2023 |
| 6.4 Metrics & reliability | **[Volcano: Mitigating Multimodal Hallucination through Self-Feedback Guided Revision](https://arxiv.org/abs/2311.07362)** | NAACL | 2024 |

_45 papers cited here; the 8 most frequently discussed are shown. The complete list is in the survey._

## 7. Mitigation

Every method is described by where it acts (**position**), what it changes (**mechanism**), and whether it covers linked steps (**scope**). Methods appear in the master table; analyses of intervention design are listed below it.

![Mitigation figure](assets/mitigation.png)

_Intervention positions along the propagation chain._

### 7.1 Master Table: Methods by Position

All 54 methods, described by intervention position, mechanism, and scope.

| Method | Year | Position | Mechanism | Scope | Code |
| :-- | :--: | :--: | :-- | :--: | :--: |
| **[Text Shearing](https://arxiv.org/abs/2311.18765)** | 2024 | Seed | Data | Single | [code](https://github.com/lyq312318224/MLLMs-Augmented) |
| **[CIT](https://arxiv.org/abs/2309.02301)** | 2023 | Seed | Data | Single | — |
| **[LRV-Instruction](https://arxiv.org/abs/2306.14565)** | 2024 | Seed | Data | Single | [code](https://fuxiaoliu.github.io/LRV/) |
| **[HalluciDoctor](https://arxiv.org/abs/2311.13614)** | 2024 | Seed | Data | Single | [code](https://github.com/Yuqifan1117/HalluciDoctor) |
| **[HACL](https://arxiv.org/abs/2312.06968)** | 2024 | Seed | Pref./data | Single | — |
| **[Fact-RLHF](https://arxiv.org/abs/2309.14525)** | 2024 | Seed | Pref./data | Single | [code](https://llava-rlhf.github.io/) |
| **[RLHF-V](https://arxiv.org/abs/2312.00849)** | 2024 | Seed | Pref./data | Single | [code](https://rlhf-v.github.io/) |
| **[HA-DPO](https://arxiv.org/abs/2311.16839)** | 2025 | Seed | Pref./data | Single | — |
| **[FDPO](https://arxiv.org/abs/2308.06394)** | 2024 | Seed | Pref./data | Single | — |
| **[Fact](https://arxiv.org/abs/2404.11129)** | 2024 | Seed | Data | Chain | — |
| **[RLAIF-V](https://arxiv.org/abs/2405.17220)** | 2025 | Seed | Pref./data | Single | [code](https://github.com/RLHF-V/RLAIF-V) |
| **[V-DPO](https://arxiv.org/abs/2411.02712)** | 2024 | Seed | Pref./data | Single | [code](https://github.com/YuxiXie/V-DPO) |
| **[Antidote](https://arxiv.org/abs/2504.20468)** | 2025 | Seed | Data | Single | [code](https://github.com/Wu0409/Antidote) |
| **[EMPO](https://arxiv.org/abs/2506.04039)** | 2025 | Seed | Pref./data | Single | — |
| **[SENTINEL](https://arxiv.org/abs/2507.12455)** | 2025 | Seed | Pref./data | Chain | [code](https://github.com/pspdada/SENTINEL) |
| **[VCI, diagnostic](https://arxiv.org/abs/2511.10268)** | 2026 | Seed | Context | Probe | [code](https://github.com/zhexu-ustc/Causal-HalBench) |
| **[CAS](https://arxiv.org/abs/2605.27993)** | 2026 | Seed | Residual/context | Single | [code](https://arxiv.org/abs/2605.27993) |
| **[COMM](https://arxiv.org/abs/2310.08825)** | 2024 | Path | Token | Single | — |
| **[MoF](https://arxiv.org/abs/2401.06209)** | 2024 | Path | Token | Single | — |
| **[FTBI](https://arxiv.org/abs/2401.17981)** | 2026 | Path | Token/context | Single | — |
| **[DualFocus](https://arxiv.org/abs/2402.14767)** | 2024 | Path | Context | Single | [code](https://github.com/InternLM/InternLM-XComposer/blob/main/projects/DualFocus) |
| **[VTPrompt](https://arxiv.org/abs/2404.04514)** | 2024 | Path | Context | Single | [code](https://github.com/jiangsongtao/VTprompt) |
| **[MAI](https://openreview.net/forum?id=Bjq4W7P2Us)** | 2025 | Path | Attention | Single | — |
| **[ClearSight](https://arxiv.org/abs/2503.13107)** | 2025 | Path | Attention | Single | [code](https://github.com/ustc-hyin/ClearSight) |
| **[RUDDER](https://arxiv.org/abs/2511.10292)** | 2026 | Path | Residual | Single | [code](https://arxiv.org/abs/2511.10292) |
| **[V-ITI](https://arxiv.org/abs/2512.03542)** | 2025 | Path | Residual | Single | [code](https://arxiv.org/abs/2512.03542) |
| **[REVIS](https://arxiv.org/abs/2602.11824)** | 2026 | Path | Residual | Single | [code](https://arxiv.org/abs/2602.11824) |
| **[ILVAD](https://arxiv.org/abs/2605.20965)** | 2026 | Path | Attention | Single | [code](https://github.com/ytx-ML/ILVAD) |
| **[SeeMe](https://arxiv.org/abs/2607.04163)** | 2026 | Path | Token | Single | [code](https://arxiv.org/abs/2607.04163) |
| **[CausalLens](https://scholar.google.com/scholar?q=CausalLens:+Sensitivity-Guided+Multi-Head+Causal+Intervention+for+Hallucination+Mitigation+in+Large+Vision-Language+Models)** | 2026 | Path | Attention/residual | Single | [code](https://github.com/jijy20/CausalLens) |
| **[OPERA](https://arxiv.org/abs/2311.17911)** | 2024 | Amp. | Logits/attention | Single | [code](https://github.com/shikiw/OPERA) |
| **[VCD](https://arxiv.org/abs/2311.16922)** | 2024 | Amp. | Logits | Single | [code](https://github.com/lying2020/MLLM_VCD) |
| **[Pensieve](https://arxiv.org/abs/2403.14401)** | 2024 | Amp. | Logits | Single | [code](https://github.com/DingchenYang99/Pensieve) |
| **[HALC](https://arxiv.org/abs/2403.00425)** | 2024 | Amp. | Logits/beam search | Chain | [code](https://github.com/BillChan226/HALC) |
| **[M3ID](https://arxiv.org/abs/2403.14003)** | 2024 | Amp. | Logits | Single | [code](https://openaccess.thecvf.com/content/CVPR2024/html/Favero_Multi-Modal_Hallucination_Control_by_Visual_Information_Grounding_CVPR_2024_paper.html) |
| **[Decoupling CD (DCD)](https://arxiv.org/abs/2504.08809)** | 2025 | Amp. | Logits | Single | [code](https://arxiv.org/abs/2504.08809) |
| **[MaskCD](https://arxiv.org/abs/2510.02790)** | 2025 | Amp. | Logits/attention | Single | [code](https://github.com/Deng-Jingyuan/MaskCD) |
| **[AVCD](https://arxiv.org/abs/2505.20862)** | 2025 | Amp. | Logits | Single | [code](https://github.com/kaistmm/AVCD) |
| **[TruthPrInt](https://arxiv.org/abs/2503.10602)** | 2025 | Amp. | Residual | Single | [code](https://openaccess.thecvf.com/content/ICCV2025/html/Duan_TruthPrInt_Mitigating_Large_Vision-Language_Models_Object_Hallucination_Via_Latent_Truthful-Guided_ICCV_2025_paper.html) |
| **[DLC](https://arxiv.org/abs/2506.21509)** | 2026 | Amp. | Logits | Single | [code](https://arxiv.org/abs/2506.21509) |
| **[ASD](https://doi.org/10.18653/v1/2025.acl-long.634)** | 2025 | Amp. | Residual/logits | Single | [code](https://aclanthology.org/2025.acl-long.634/) |
| **[DiVE](https://doi.org/10.18653/v1/2026.acl-long.1742)** | 2026 | Amp. | Logits/attention | Single | [code](https://aclanthology.org/2026.acl-long.1742/) |
| **[CFVI](https://doi.org/10.18653/v1/2026.emnlp-main.1161)** | 2026 | Amp. | Residual | Single | [code](https://aclanthology.org/2026.emnlp-main.1161/) |
| **[Woodpecker](https://arxiv.org/abs/2310.16045)** | 2024 | End. | Context | Chain | [code](https://github.com/BradyFU/Woodpecker) |
| **[LURE](https://arxiv.org/abs/2310.00754)** | 2024 | End. | Context | Chain | [code](https://github.com/YiyangZhou/LURE) |
| **[Volcano](https://arxiv.org/abs/2311.07362)** | 2024 | End. | Context | Chain | [code](https://github.com/kaistAI/Volcano) |
| **[Pelican](https://arxiv.org/abs/2407.02352)** | 2024 | End. | Context | Chain | [code](https://aclanthology.org/2024.emnlp-main.470/) |
| **[HallE-Control](https://arxiv.org/abs/2310.01779)** | 2024 | Loop | Residual | Chain | [code](https://github.com/bronyayang/HallE_Switch) |
| **[VIGC](https://arxiv.org/abs/2308.12714)** | 2024 | Loop | Context | Chain | [code](https://opendatalab.github.io/VIGC/) |
| **[Cantor, cross-cutting](https://arxiv.org/abs/2404.16033)** | 2024 | Loop | Context | Chain | [code](https://ggg0919.github.io/cantor/) |
| **[EFUF](https://arxiv.org/abs/2402.09801)** | 2024 | Loop | Pref./data | Chain | — |
| **[RVD](https://arxiv.org/abs/2407.00569)** | 2024 | Loop | Logits/context | Chain | [code](https://github.com/whongzhong/MMHalSnowball) |
| **[TVC](https://arxiv.org/abs/2503.13360)** | 2025 | Loop | Token/context | Chain | [code](https://sun-hailong.github.io/projects/TVC) |
| **[ACT](https://arxiv.org/abs/2604.00983)** | 2026 | Loop | Attention/context | Chain | [code](https://arxiv.org/abs/2604.00983) |

### 7.2 Quantitative Comparison

Reported on LLaVA-1.5-7B; *a → b* denotes before and after the intervention. POPE and MME are higher-is-better; CHAIR and AMBER-CHAIR lower-is-better.

| Method | Year | POPE | CHAIR_S | CHAIR_I | AMBER CHAIR | MME |
| :-- | :--: | :--: | :--: | :--: | :--: | :-- |
| **[Vanilla](https://arxiv.org/abs/2510.02790)** | — | 77.10 | 50.20 | 15.40 | 9.2 | 535.00 (Hallucination subset) |
| **[HA-DPO](https://arxiv.org/abs/2311.16839)** | 2025 | 81.75→82.54 | — | — | — | 1510.74→1502.58 (Perception) |
| **[SENTINEL](https://arxiv.org/abs/2507.12455)** | 2025 | — | — | — | 8.4→2.9 | — |
| **[CAS](https://arxiv.org/abs/2605.27993)** | 2026 | 81.98→83.16 | 57.6→35.8 | 17.79→12.21 | 7.7→4.4 | — |
| **[RUDDER-Beta](https://arxiv.org/abs/2511.10292)** | 2026 | 84.91→86.03 (Mean F1) | 48.6→39.5 | 13.6→10.5 | — | 1745.87→1724.17 (Full total) |
| **[REVIS](https://arxiv.org/abs/2602.11824)** | 2026 | 82.32→83.51 | 54.00→30.00 | 15.78→14.16 | — | 1754.33→1787.27 (Full total) |
| **[SeeMe](https://arxiv.org/abs/2607.04163)** | 2026 | 86.10→86.73 (Mean F1) | — | — | — | 1785.85→1829.49 (Full total) |
| **[VCD](https://arxiv.org/abs/2311.16922)** | 2024 | 77.57→81.33 | — | — | — | 1279.19→1363.96 (Perception) |
| **[OPERA](https://arxiv.org/abs/2311.17911)** | 2024 | 84.9→85.4 (Mean F1) | 48.8→44.6 | 13.9→12.8 | — | 1504.3→1515.4 (Scope unspecified) |
| **[MaskCD](https://arxiv.org/abs/2510.02790)** | 2025 | 77.10→81.12 | 50.20→40.6 | 15.40→10.8 | 9.2→8.7 | 535.00→646.66 (Hallucination subset) |
| **[DLC](https://arxiv.org/abs/2506.21509)** | 2026 | 77.83→79.68 | 52.3→38.4 | 16.4→10.8 | — | — |
| **[TruthPrInt](https://arxiv.org/abs/2503.10602)** | 2025 | — | 19.60→10.33 | 6.07→3.87 | — | — |
| **[Woodpecker](https://arxiv.org/abs/2310.16045)** | 2024 | 76.05→80.00 (Resampled adv. F1) | — | — | — | 421.67→565.00 (Hallucination subset) |
| **[LURE](https://arxiv.org/abs/2310.00754)** | 2024 | — | 54.0→27.1 | 11.3→6.4 | — | — |
| **[Volcano](https://arxiv.org/abs/2311.07362)** | 2024 | 84.2→85.7 | — | — | — | — |
| **[HallE-Control](https://arxiv.org/abs/2310.01779)** | 2024 | — | 81.00→76.00 | 24.88→20.90 | — | — |
| **[ACT](https://arxiv.org/abs/2604.00983)** | 2026 | 85.2→88.0 (Accuracy) | 51.4→33.0 | 15.2→9.3 | 7.5→5.1 | 638.3→668.3 (Hallucination subset) |

### 7.3 Intervention Design and Analyses

| Topic | Paper | Venue | Year |
| :-- | :-- | :--: | :--: |
| 7.1 Training-stage | **[Global Context or Local Detail? Adaptive Visual Grounding for Hallucination Mitigation](https://arxiv.org/abs/2604.24396)** | Findings of ACL | 2026 |
| 7.1 Training-stage | **[Visual Evidence Prompting Mitigates Hallucinations in Large Vision-Language Models](https://doi.org/10.18653/v1/2025.acl-long.205)** | ACL | 2025 |
| 7.2 Inference-time | **[Mitigating Hallucinations in Large Vision-Language Models via Dual Contrastive Decoding](https://doi.org/10.1145/3743093.3770933)** | ACM MM | 2025 |
| 7.2 Inference-time | **[Revealing and Enhancing Core Visual Regions: Harnessing Internal Attention Dynamics for Hallucination Mitigation in LVLMs](https://arxiv.org/abs/2602.15556)** | Findings of ACL | 2026 |
| 7.4 Data-centric | **[AI models collapse when trained on recursively generated data](https://doi.org/10.1038/s41586-024-07566-y)** | Nature | 2024 |
| 7.4 Data-centric | **[Multi-modal Synthetic Data Training and Model Collapse: Insights from VLMs and Diffusion Models](https://arxiv.org/abs/2505.08803)** | arXiv | 2025 |

_11 papers cited here; the 6 most frequently discussed are shown. The complete list is in the survey._

## 8. Related Surveys

Fifteen surveys cover adjacent scopes; none traces a claim across seeding, representation failure, decoding amplification, and long-range cascading while also organizing benchmarks by observability and interventions by position.

| Survey | Year | Scope | Focus |
| :-- | :--: | :-- | :-- |
| **[Liu et al.](https://arxiv.org/abs/2402.00253)** | 2024 | Image-to-text LVLMs | Reviews object, attribute, and relation errors; traces causes to data, vision encoding, alignment, and the LLM. |
| **[Bai et al.](https://arxiv.org/abs/2404.18930)** | 2024 | Image-to-text LVLMs | Organizes causes and corresponding mitigations by data, model, training, and inference. |
| **[Zhang et al.](https://doi.org/10.11959/j.issn.2096-0271.bdr25258)** | 2026 | Image--text LVLMs | Reviews object, attribute, and relation errors and discusses data bias, weak alignment, and unstable attention. |
| **[Chen et al.](https://arxiv.org/abs/2507.19024)** | 2026 | Image-to-text and text-to-image models | Distinguishes input faithfulness from factuality and compares error granularity across generation directions. |
| **[Ho et al.](https://arxiv.org/abs/2510.00034)** | 2026 | LLMs, LVLMs, and text-to-image models | Defines hallucination at the model, observer, world, and input levels and traces causes across the model lifecycle. |
| **[Sahoo et al.](https://arxiv.org/abs/2405.09589)** | 2024 | Text, image, video, and audio foundation models | Compares definitions and manifestations of hallucination across four modalities. |
| **[Huang et al.](https://arxiv.org/abs/2604.12944)** | 2026 | Video LLMs and audio--visual inputs | Distinguishes dynamic distortion from content fabrication, including temporal errors and audio--visual conflict. |
| **[Zhu et al.](https://doi.org/10.18653/v1/2025.findings-acl.350)** | 2025 | Medical LLMs and LVLMs | Unifies medical hallucination definitions and discusses clinical knowledge and cross-modal alignment failures. |
| **[Peng et al.](https://doi.org/10.19734/j.issn.1001-3695.2026.05.0146)** | 2026 | Medical LVLMs | Distinguishes visual fact and cross-modal reasoning inconsistencies and traces them to encoding, alignment, and inference. |
| **[Shu et al.](https://arxiv.org/abs/2501.01346)** | 2025 | Image--text LVLMs | Relates object hallucination to cross-modal misalignment at the data, model, and inference levels. |
| **[Zhou et al.](https://arxiv.org/abs/2509.25373)** | 2025 | Vision--language reasoning | Links reasoning failures to weak perception and coarse alignment and reviews visual evidence retrieval during reasoning. |
| **[Li et al.](https://arxiv.org/abs/2501.02189)** | 2025 | General vision--language models | Discusses object hallucination as a challenge for visual grounding. |
| **[Yang et al.](https://arxiv.org/abs/2505.15957)** | 2025 | Large audio--language models | Discusses auditory and textual hallucinations, including absent sound sources or events. |
| **[Luo et al.](https://arxiv.org/abs/2605.20266)** | 2026 | Large audio--language models | Discusses hallucination as a failure to ground a response in acoustic evidence. |
| **[Ji et al.](https://arxiv.org/abs/2202.03629)** | 2023 | Text generation, including image captioning | Reviews unsupported object mentions and their causes in vision--language generation. |

| **Ours (this survey)** | 2026 | Image–text LVLMs, with video and audio–visual extensions | Traces four propagation stages, compares benchmark observability (L1–L3), and classifies interventions by position, mechanism, and scope. |

## 9. Open Challenges

- **Formalizing propagation dynamics.** Replace qualitative case studies with state-transition models of how often later tokens or turns amplify, repeat, ignore, or self-correct an earlier unsupported claim.
- **Probe-guided adaptive intervention.** Use lightweight online probes to route each failure to the right position, mechanism, and scope instead of applying one static intervention everywhere.
- **Cross-architecture and omni-modal generalization.** Make probes and steering robust to dynamic resolution, early-fusion tokenizers, long-context video, and unified audio–visual streams.
- **Governing synthetic data loops.** Track provenance of synthetic captions, detectors, and preference pairs so verifier errors do not re-enter post-training as authoritative targets.
- **Standardized process-level evaluation.** Connect L1, L2, and L3 on matched instances, with joint hallucination–coverage reporting, fixed decoding settings, human-audited judges, and refreshed splits.
- **Propagation-resilient deployment.** Add verifiable visual checkpoints before irreversible agent actions, and audit provenance separating observed facts from parametric inference.

## Contributing

Pull requests are welcome: add a paper, fix a link, correct a venue. Read [CONTRIBUTING.md](CONTRIBUTING.md) first; in short, keep the row format

~~~
| Topic | **Paper title** | Venue | Year |
~~~

place the entry in the part and topic where the survey discusses it, and verify that every link resolves.

## Citation

If you use this list or the survey, please cite:

~~~bibtex
@article{guo2026hallucination,
  title   = {Hallucination in Large Vision-Language Models: A Propagation-Aware Survey},
  author  = {Guo, Yinghao and Lan, Wei and Chen, Wenyi and Chen, Qingfeng and Zhang, Shichao and Pan, Shirui and Zhou, Huiyu and Pan, Yi},
  year    = {2026},
  journal = {ACM Computing Surveys (under review)}
}
~~~

## License

Released under the [MIT License](LICENSE). Figures are from the survey by the authors; cited papers and benchmarks remain under their own licenses.

<div align="center">

**If this list is useful, please consider giving it a star — it helps others find the survey.**

</div>
