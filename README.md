<div align="center">

# Propagation-Aware LVLM Hallucination

**From prior seeding to long-range cascading — a curated reading list of papers, probes,**
**benchmarks, and mitigation methods for hallucination in large vision-language models (LVLMs)**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Papers](https://img.shields.io/badge/159-papers%20indexed-blue)
![Benchmarks](https://img.shields.io/badge/29-benchmarks-orange)
![Methods](https://img.shields.io/badge/54-mitigation%20methods-purple)
![Surveys](https://img.shields.io/badge/15-related%20surveys-lightgrey)

Companion repository to the survey **Hallucination in Large Vision-Language Models: A Propagation-Aware Survey**  
Repository: https://github.com/lanbiolab/Propagation-Aware-LVLM-Hallucination

![Propagation-aware framework](assets/fig03-propagation-framework.png)

</div>

> **Status.** The survey is under submission at *ACM Computing Surveys*. This list tracks the references used in it and is updated as the survey evolves.

---

## News

| Date | Update |
| :-- | :-- |
| 2026-11 | Repository created: 159 papers, 29 benchmarks, 54 mitigation methods, and 15 related surveys indexed from the survey. |
| 2026-11 | Added the benchmark observability index (L1/L2/L3) and the mitigation matrix (position × mechanism × scope). |

## Why This List

Research on LVLM hallucination has expanded quickly, but the findings are scattered across failure causes, model components, and evaluation protocols. A benchmark may report a large gain from an intervention that acts at one point in the pipeline while leaving errors inherited from earlier steps untouched. Reading lists that group papers by "causes" or "methods" alone cannot make that difference visible.

The name states the survey's central claim: hallucination is not a static error to be scored at the end of generation, but a signal that propagates from prior seeding, through representation failure and decoding amplification, into long-range cascading. Most existing lists are organized by *cause* or *method*; this one is organized by *where in that pathway* a claim goes wrong — which is why an intervention can look effective on one benchmark and useless on the next.

This repository organizes the literature around a single question: **where does visual grounding break, and how does an unsupported claim travel from that point to the final response?** That framing yields a four-stage framework and two practical index dimensions: the stage at which an intervention acts, and the observability level at which a benchmark measures its effect.

![Timeline of representative studies](assets/fig02-research-timeline.png)

### The four propagation stages

| Stage | Where it acts | Typical evidence | Corresponding part |
| :-- | :-- | :-- | :-- |
| **1. Prior seeding** | Language priors, instruction bias, and data co-occurrence give an unsupported candidate an initial advantage | Inputs, prompts, training data | Part 3 |
| **2. Representation failure** | Visual evidence is compressed, misaligned, diluted, or interferes with task-relevant content in the decoder | Encoder, projector, attention | Parts 2 and 4 |
| **3. Decoding amplification** | Candidate ranking and attention drift favour an unsupported continuation even when grounded alternatives exist | Logits, attention, decoding policy | Part 4 |
| **4. Long-range cascading** | Earlier unsupported text becomes context and is reused across reasoning steps, turns, video events, and modalities | Reasoning chains, dialogue, video | Part 5 |

### The three observability levels for evaluation

| Level | What a protocol inspects | Examples | Where |
| :-- | :-- | :-- | :-- |
| **L1 — endpoint** | Completed answers or descriptions | CHAIR, POPE, AMBER, HallusionBench | Part 6.1 |
| **L2 — process** | Intermediate steps, reasoning chains, repeated generation cycles | MIRAGE, GenCeption | Part 6.2 |
| **L3 — localization** | Unsupported tokens, objects, spans, or regions | MHALO, HalLoc | Part 6.3 |

### How to use this list

- Read **[Start Here](#start-here-landmark-papers)** for the minimum set of papers behind every result in the survey.
- The four-stage framework (seeding → representation → amplification → cascading) is the organizing principle of Parts 1–8; the intervention positions in Part 7 (*seed / path / amplification / endpoint / loop*) mirror it.
- Browse **Parts 1–8** for the full index, grouped exactly as the survey is organized; each subsection ends with a table of the papers cited there.
- Use **Part 6** if you want a benchmark or dataset, and **Part 7** if you need an intervention: both contain master comparison tables in addition to the paper lists.
- Check **[10. Related Surveys](#10-related-surveys)** before claiming a gap in the literature — fifteen surveys cover adjacent scopes, and the table records what each one does not compare.

**Contents at a glance:** 159 papers and 15 related surveys indexed · 29 benchmarks · 54 mitigation methods · 4 probe families. The accompanying bibliography contains 169 references in total.

## Table of Contents

- [News](#news)
- [Why This List](#why-this-list)
- [Start Here: Landmark Papers](#start-here-landmark-papers)
- [1. Foundations](#1-foundations-how-hallucination-enters-the-pipeline)
  - [1.1 Architectures and the Generation Pipeline](#11-architectures-and-the-generation-pipeline)
  - [1.2 What Counts as Hallucination](#12-what-counts-as-hallucination)
  - [1.3 From Static Error to Dynamic Failure](#13-from-static-error-to-dynamic-failure)
  - [1.4 Scope, Stages, and Terminology](#14-scope-stages-and-terminology)
- [2. Probes](#2-diagnostic-probes-where-grounding-breaks)
  - [2.1 Input and Token Probes](#21-input-and-token-probes)
  - [2.2 Layer Probes and the Attention Lens](#22-layer-probes-and-the-attention-lens)
  - [2.3 Decoding-Step Probes and Drift Localization](#23-decoding-step-probes-and-drift-localization)
  - [2.4 Behavioral and Counterfactual Probes](#24-behavioral-and-counterfactual-probes)
- [3. Sources](#3-sources-what-seeds-an-unsupported-claim)
  - [3.1 Language Priors and Instruction Bias](#31-language-priors-and-instruction-bias)
  - [3.2 Knowledge Conflicts](#32-knowledge-conflicts)
  - [3.3 Data Bias and Co-occurrence](#33-data-bias-and-co-occurrence)
  - [3.4 Beyond the Visual-Neglect Hypothesis](#34-beyond-the-visual-neglect-hypothesis)
- [4. Propagation](#4-propagation-dynamics-how-evidence-is-lost)
  - [4.1 Signal Attenuation Along the Pathway](#41-signal-attenuation-along-the-pathway)
  - [4.2 Noise and Redundant Visual Tokens](#42-noise-and-redundant-visual-tokens)
  - [4.3 Decoding-Time Drift and Amplification](#43-decoding-time-drift-and-amplification)
  - [4.4 Special Decoding Phenomena](#44-special-decoding-phenomena)
- [5. Long-form](#5-long-form-propagation-when-errors-become-context)
  - [5.1 Visual Forgetting in Reasoning Chains](#51-visual-forgetting-in-reasoning-chains)
  - [5.2 Snowballing in Multi-Turn Dialogue](#52-snowballing-in-multi-turn-dialogue)
  - [5.3 Temporal Hallucination in Video](#53-temporal-hallucination-in-video)
  - [5.4 Cross-Modal Conflicts](#54-cross-modal-conflicts)
- [6. Benchmarks](#6-benchmarks-and-metrics-what-a-protocol-can-observe)
  - [6.1 Discriminative and Free-Form Endpoint Benchmarks (L1)](#61-discriminative-and-free-form-endpoint-benchmarks-l1)
  - [6.2 Process-Level Evaluation (L2)](#62-process-level-evaluation-l2)
  - [6.3 Fine-Grained Localization (L3)](#63-fine-grained-localization-l3)
  - [6.4 Metric Reliability, Judges, and Contamination](#64-metric-reliability-judges-and-contamination)
- [7. Mitigation](#7-mitigation-where-to-intervene)
  - [7.1 Training-Stage Interventions](#71-training-stage-interventions)
  - [7.2 Inference-Time Interventions](#72-inference-time-interventions)
  - [7.3 Post-Hoc Correction](#73-post-hoc-correction)
  - [7.4 Data-Centric Interventions](#74-data-centric-interventions)
  - [7.5 Matching Interventions to Failure Stages](#75-matching-interventions-to-failure-stages)
  - [7.6 Quantitative Performance and Inference Overhead](#76-quantitative-performance-and-inference-overhead)
- [8. Challenges and Future Directions](#8-challenges-and-future-directions)
- [9. Resources and Ecosystem](#9-resources-and-ecosystem)
- [10. Related Surveys](#10-related-surveys)
- [Contributing](#contributing)
- [Citation](#citation)
- [License](#license)

## Start Here: Landmark Papers

If you only read thirteen papers, read these: they define the metrics, the benchmarks, the mechanisms, and the interventions that most later work builds on.

| **Paper** | **Venue** | **Year** | **Why it matters** |
| :-- | :--: | :--: | :-- |
| **[Object Hallucination in Image Captioning](https://arxiv.org/abs/1809.02156)** | EMNLP | 2018 | The original object-hallucination metric for image captioning. Almost every caption-level hallucination number is still reported against it. |
| **[Evaluating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2305.10355)** | EMNLP | 2023 | Polling-based object probing with random, popular, and adversarial negatives — the de facto entry point for LVLM hallucination evaluation. |
| **[AMBER: An LLM-free Multi-dimensional Benchmark for MLLMs Hallucination Evaluation](https://arxiv.org/abs/2311.07397)** | arXiv | 2024 | LLM-free, multi-dimensional evaluation of existence, attributes, relations, and caption-level objects. |
| **[HallusionBench: An Advanced Diagnostic Suite for Entangled Language Hallucination and Visual Illusion in Large Vision-Language Models](https://arxiv.org/abs/2310.14566)** | CVPR | 2024 | Diagnostic suite that entangles language hallucination with visual illusion, separating visual dependence from parametric knowledge. |
| **[MIRAGE: Assessing Hallucination in Multimodal Reasoning Chains of MLLM](https://arxiv.org/abs/2505.24238)** | NeurIPS | 2025 | Process-level benchmark that scores intermediate reasoning steps, not only the final answer. |
| **[MHALO: Evaluating MLLMs as Fine-grained Hallucination Detectors](https://doi.org/10.18653/v1/2025.findings-acl.478)** | Findings of ACL | 2025 | Token-level hallucination detection across twelve hallucination types — a concrete L3 evaluation design. |
| **[Mitigating Visual Forgetting via Take-along Visual Conditioning for Multi-modal Long CoT Reasoning](https://arxiv.org/abs/2503.13360)** | ACL | 2025 | Evidence for visual forgetting: grounding declines across reasoning steps even when the text of the chain looks coherent. |
| **[Investigating and Mitigating the Multimodal Hallucination Snowballing in Large Vision-Language Models](https://arxiv.org/abs/2407.00569)** | ACL | 2024 | Introduces multimodal hallucination snowballing, where an early unsupported claim is reused across dialogue turns. |
| **[Mitigating Hallucination in Large Multi-Modal Models via Robust Instruction Tuning](https://arxiv.org/abs/2306.14565)** | ICLR | 2024 | Robust visual instruction tuning with positive and negative instructions — a canonical seed-level intervention. |
| **[RLHF-V: Towards Trustworthy MLLMs via Behavior Alignment from Fine-grained Correctional Human Feedback](https://arxiv.org/abs/2312.00849)** | CVPR | 2024 | Fine-grained correctional human feedback for behaviour alignment (RLHF-V), a standard preference-based baseline. |
| **[OPERA: Alleviating Hallucination in Multi-Modal Large Language Models via Over-Trust Penalty and Retrospection-Allocation](https://arxiv.org/abs/2311.17911)** | CVPR | 2024 | Over-trust penalty and retrospection allocation during decoding — a canonical amplification-level intervention. |
| **[Mitigating Object Hallucinations in Large Vision-Language Models through Visual Contrastive Decoding](https://arxiv.org/abs/2311.16922)** | CVPR | 2024 | Visual contrastive decoding that contrasts distorted and original visual inputs to suppress language-prior shortcuts. |
| **[Woodpecker: Hallucination Correction for Multimodal Large Language Models](https://arxiv.org/abs/2310.16045)** | SCIS | 2024 | Post-hoc correction pipeline (Woodpecker) that verifies and revises a generated response using external checks. |

---

## 1. Foundations: How Hallucination Enters the Pipeline

A large vision-language model (LVLM) joins three components: a visual encoder, a cross-modal interface, and an autoregressive language decoder. Hallucination research inherits this pipeline. Visual evidence enters through the encoder, is compressed and projected by the interface, and then competes with language priors at every decoding step.

This part fixes the vocabulary used throughout the list: what counts as a hallucination, why a static error taxonomy is not enough, and which four propagation stages the survey traces.

![LVLM generation pipeline](assets/fig01-lvlm-framework.png)

### 1.1 Architectures and the Generation Pipeline

The encoder–projector–decoder path and the points at which visual evidence can be diluted, misaligned, or overwritten by the language model.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[What matters when building vision-language models?](https://arxiv.org/abs/2405.02246)** | NeurIPS | 2024 | [DOI](https://doi.org/10.52202/079017-2789) |
| **[InternVL: Scaling up Vision Foundation Models and Aligning for Generic Visual-Linguistic Tasks](https://arxiv.org/abs/2312.14238)** | CVPR | 2024 | [DOI](https://doi.org/10.1007/978-3-031-94969-2_2) · [Code](https://github.com/OpenGVLab/InternVL) |
| **[Visual Instruction Tuning](https://arxiv.org/abs/2304.08485)** | NeurIPS | 2023 | [Code](https://github.com/haotian-liu/LLaVA) |
| **[BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models](https://arxiv.org/abs/2301.12597)** | ICML | 2023 | [Code](https://github.com/salesforce/LAVIS) |
| **[Flamingo: A Visual Language Model for Few-Shot Learning](https://arxiv.org/abs/2204.14198)** | NeurIPS | 2022 | — |
| **[Improved Baselines with Visual Instruction Tuning](https://arxiv.org/abs/2310.03744)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.02484) · [Code](https://github.com/haotian-liu/LLaVA) |

### 1.2 What Counts as Hallucination

Working definition: a plausible claim that the available visual and textual evidence does not support. Fluency is not evidence of grounding.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[A Survey on Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2402.00253)** | arXiv | 2024 | — |
| **[Hallucination of Multimodal Large Language Models: A Survey](https://arxiv.org/abs/2404.18930)** | arXiv | 2024 | — |
| **[A Survey of Multimodal Hallucination Evaluation and Detection](https://arxiv.org/abs/2507.19024)** | IJCV | 2026 | [DOI](https://doi.org/10.1007/s11263-026-02756-9) |

### 1.3 From Static Error to Dynamic Failure

Category-level taxonomies (objects, attributes, relations) describe what is wrong; propagation analysis asks when it appears and how it changes reliance on the image across generation steps.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Adaptive Residual-Update Steering for Low-Overhead Hallucination Mitigation in Large Vision-Language Models](https://arxiv.org/abs/2511.10292)** | ICML | 2026 | — |
| **[Curing Semantic Drift: A Dynamic Approach to Grounding Generation in Large Vision-Language Models](https://arxiv.org/abs/2506.21509)** | arXiv | 2025 | — |
| **[Investigating and Mitigating the Multimodal Hallucination Snowballing in Large Vision-Language Models](https://arxiv.org/abs/2407.00569)** | ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.acl-long.648) · [Code](https://github.com/whongzhong/MMHalSnowball) |
| **[Rethinking Visual Neglect: Steering via Context-Preference for MLLM Hallucination Mitigation](https://arxiv.org/abs/2605.27993)** | arXiv | 2026 | — |
| **[Finding the Correct Visual Evidence Without Forgetting: Mitigating Hallucination in LVLMs via Inter-Layer Visual Attention Discrepancy](https://arxiv.org/abs/2605.20965)** | ICML | 2026 | [Code](https://github.com/ytx-ML/ILVAD) |
| **[One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination](https://arxiv.org/abs/2603.10360)** | CVPR | 2026 | — |
| **[ARTS: Alleviating Hallucinations in Large Vision-Language Models via Redundancy-Aware Token Selection](https://openreview.net/forum?id=6bvAX4PPdG)** | Preprint | 2025 | — |
| **[SeeMe: Mitigating Hallucinations in Large Vision-Language Models through Effective Visual Token Engineering](https://arxiv.org/abs/2607.04163)** | arXiv | 2026 | — |
| **[ACT Now: Preempting LVLM Hallucinations via Adaptive Context Integration](https://arxiv.org/abs/2604.00983)** | arXiv | 2026 | — |
| **[Inject to Heal: Alleviating Hallucination in LVLMs via Context Embedding Injection](https://doi.org/10.18653/v1/2026.findings-acl.2048)** | Findings of ACL | 2026 | — |

### 1.4 Scope, Stages, and Terminology

Coverage of this list — image–text LVLMs as the main evidence base, with video and audio–visual extensions where they clarify long-range cascading — and the names of the four stages.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Chameleon: Mixed-Modal Early-Fusion Foundation Models](https://arxiv.org/abs/2405.09818)** | arXiv | 2024 | — |

---

## 2. Diagnostic Probes: Where Grounding Breaks

Evaluation scores final outputs and mitigation changes them. Diagnostic probes do neither: they isolate the conditions under which grounding fails, by removing visual evidence, reading decoder internals, tracking successive decisions, or running controlled counterfactuals.

Grouped by what they observe, these probes supply the empirical basis for the propagation view — visual evidence can lose influence even when grounded information is still available in the model.

![Probing overview](assets/fig04-probing.png)

### 2.1 Input and Token Probes

Remove, corrupt, or retain visual evidence and measure what changes in the response — the black-box route to asking whether the model still needs the image.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[CRoPS: A Training-Free Hallucination Mitigation Framework for Vision-Language Models](https://arxiv.org/abs/2601.00659)** | TMLR | 2026 | — |
| **[See What You Are Told: Visual Attention Sink in Large Multimodal Models](https://arxiv.org/abs/2503.03321)** | ICLR | 2025 | — |
| **[Mitigating Visual Forgetting via Take-along Visual Conditioning for Multi-modal Long CoT Reasoning](https://arxiv.org/abs/2503.13360)** | ACL | 2025 | [DOI](https://doi.org/10.18653/v1/2025.acl-long.257) · [Code](https://sun-hailong.github.io/projects/TVC) |
| **[One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination](https://arxiv.org/abs/2603.10360)** | CVPR | 2026 | — |

### 2.2 Layer Probes and the Attention Lens

Attention heads, hidden states, and projected logits across depth reveal where visual influence weakens or token preference stabilizes; readouts are correlational and need targeted perturbation to support causal claims.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[HALP: Detecting Hallucinations in Vision-Language Models without Generating a Single Token](https://arxiv.org/abs/2603.05465)** | EACL | 2026 | [DOI](https://doi.org/10.18653/v1/2026.eacl-long.287) |
| **[Towards Interpreting Visual Information Processing in Vision-Language Models](https://arxiv.org/abs/2410.07149)** | ICLR | 2025 | — |
| **[Same Attention, Different Truths: Put Logit-Lens over Visual Attention to Detect and Mitigate LVLM Object Hallucination](https://arxiv.org/abs/2608.07302)** | CVPR | 2026 | — |
| **[Devils in Middle Layers of Large Vision-Language Models: Interpreting, Detecting and Mitigating Object Hallucinations via Attention Lens](https://arxiv.org/abs/2411.16724)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.02328) |
| **[ARTS: Alleviating Hallucinations in Large Vision-Language Models via Redundancy-Aware Token Selection](https://openreview.net/forum?id=6bvAX4PPdG)** | Preprint | 2025 | — |
| **[SeeMe: Mitigating Hallucinations in Large Vision-Language Models through Effective Visual Token Engineering](https://arxiv.org/abs/2607.04163)** | arXiv | 2026 | — |
| **[ACT Now: Preempting LVLM Hallucinations via Adaptive Context Integration](https://arxiv.org/abs/2604.00983)** | arXiv | 2026 | — |
| **[REVIS: Sparse Latent Steering to Mitigate Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2602.11824)** | ICML | 2026 | — |
| **[Inject to Heal: Alleviating Hallucination in LVLMs via Context Embedding Injection](https://doi.org/10.18653/v1/2026.findings-acl.2048)** | Findings of ACL | 2026 | — |
| **[CausalLens: Sensitivity-Guided Multi-Head Causal Intervention for Hallucination Mitigation in Large Vision-Language Models](https://scholar.google.com/scholar?q=CausalLens:+Sensitivity-Guided+Multi-Head+Causal+Intervention+for+Hallucination+Mitigation+in+Large+Vision-Language+Models)** | CVPR | 2026 | [Code](https://github.com/jijy20/CausalLens) |

### 2.3 Decoding-Step Probes and Drift Localization

Track successive predictions to find the step at which grounding drifts, and whether a grounded alternative was still available at that step.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Finding the Correct Visual Evidence Without Forgetting: Mitigating Hallucination in LVLMs via Inter-Layer Visual Attention Discrepancy](https://arxiv.org/abs/2605.20965)** | ICML | 2026 | [Code](https://github.com/ytx-ML/ILVAD) |
| **[Curing Semantic Drift: A Dynamic Approach to Grounding Generation in Large Vision-Language Models](https://arxiv.org/abs/2506.21509)** | arXiv | 2025 | — |
| **[GenCeption: Evaluate Vision LLMs with Unlabeled Unimodal Data](https://arxiv.org/abs/2402.14973)** | CSL | 2025 | [DOI](https://doi.org/10.1016/j.csl.2025.101785) · [Code](https://github.com/EQTPartners/GenCeption) |

### 2.4 Behavioral and Counterfactual Probes

Matched edits of images, questions, and cues test end-to-end evidence use and error persistence when internals are unavailable.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Once Correct, Still Wrong: Counterfactual Hallucination in Multilingual Vision-Language Models](https://arxiv.org/abs/2602.05437)** | Findings of ACL | 2026 | [DOI](https://doi.org/10.18653/v1/2026.findings-acl.234) |
| **[Evaluating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2305.10355)** | EMNLP | 2023 | [DOI](https://doi.org/10.18653/v1/2023.emnlp-main.20) · [Code](https://github.com/RUCAIBox/POPE) |
| **[Evaluating and Mitigating Object Hallucination in Large Vision-Language Models: Can They Still See Removed Objects?](https://doi.org/10.18653/v1/2025.naacl-long.349)** | NAACL | 2025 | — |
| **[How Easy is It to Fool Your Multimodal LLMs? An Empirical Analysis on Deceptive Prompts](https://arxiv.org/abs/2402.13220)** | arXiv | 2024 | — |
| **[The Instinctive Bias: Spurious Images Lead to Illusion in MLLMs](https://arxiv.org/abs/2402.03757)** | EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.904) · [Code](https://github.com/MasaiahHan/CorrelationQA) |
| **[MIRAGE: Assessing Hallucination in Multimodal Reasoning Chains of MLLM](https://arxiv.org/abs/2505.24238)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-4099) · [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b238324b309da12c7446d92c14db9f7e-Abstract-Conference.html) |
| **[TruthPrInt: Mitigating Large Vision-Language Models Object Hallucination via Latent Truthful-Guided Pre-Intervention](https://arxiv.org/abs/2503.10602)** | ICCV | 2025 | [DOI](https://doi.org/10.1109/iccv51701.2025.00692) · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Duan_TruthPrInt_Mitigating_Large_Vision-Language_Models_Object_Hallucination_Via_Latent_Truthful-Guided_ICCV_2025_paper.html) |

### 2.5 Comparison of Probe Families

Probes differ in accessibility, the question they can answer, and the confounds that limit their conclusions.

| Probe family | Observes | Access required | Diagnostic question | Main limitation | Representative work |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **Token/Input** | Responses after removing or altering images or visual tokens. | Black-box for image edits. White-box for token or cache edits. | Which visual evidence matters, and when does generation still need it? | Image corruption can introduce spurious cues. A retained prefix can carry evidence or errors. | [TVC](https://arxiv.org/abs/2503.13360) · [F3](https://arxiv.org/abs/2603.10360) |
| **Layer/ Attention** | Attention heads, hidden states, and projected logits across layers. | White-box access to decoder internals. | At which layers does visual evidence lose influence or token preference stabilize? | Attention can misrepresent evidence quality. Forced decoding can limit transfer. | [Attention Lens](https://arxiv.org/abs/2411.16724) · [REVIS](https://arxiv.org/abs/2602.11824) · [CEI](https://doi.org/10.18653/v1/2026.findings-acl.2048) |
| **Decoding-Step** | Attention and candidate logits across tokens, or outputs across generation rounds. | White-box for internal traces. Black-box for round outputs. | When does grounding drift? Were grounded alternatives still available? | Alignment scores can miss fine details. Image reconstruction can confound round-level drift. | [ILVAD](https://arxiv.org/abs/2605.20965) · [DLC](https://arxiv.org/abs/2506.21509) · [GenCeption](https://arxiv.org/abs/2402.14973) |
| **Behavioral/ Counterfactual** | Responses to edited images or prompts, including perception-verified cases. | Black-box query and output access. | Does the response follow visual evidence or misleading cues? Do errors persist after verified perception? | Edit artifacts and answer bias can confound effects. Internal failure sites remain unresolved. | [POPE](https://arxiv.org/abs/2305.10355) · [ROHE](https://doi.org/10.18653/v1/2025.naacl-long.349) · [MAD-Bench](https://arxiv.org/abs/2402.13220) · [MIRAGE](https://arxiv.org/abs/2505.24238) |

---

## 3. Sources: What Seeds an Unsupported Claim

Unsupported claims rarely have a single cause. The image, the prompt, parametric memory, and the surrounding text can support incompatible answers, and the model's preference among them depends on the task, the architecture, and the training distribution.

This part groups where unsupported content is seeded: language priors and instruction bias, conflicts between knowledge sources, biases baked into caption data, and the failures that remain after the familiar visual-neglect explanation.

![Competing sources](assets/fig05-sources.png)

### 3.1 Language Priors and Instruction Bias

Fluent priors and instruction phrasing can override conflicting visual details, especially where the projector weakens visual signal.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Foundations & trends in multimodal machine learning: Principles, challenges, and open questions](https://arxiv.org/abs/2209.03430)** | ACM CSUR | 2024 | [DOI](https://doi.org/10.1145/3656580) |
| **[Investigating and Mitigating Object Hallucinations in Pretrained Vision-Language (CLIP) Models](https://arxiv.org/abs/2410.03176)** | EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.1016) |
| **[NoLan: Mitigating Object Hallucinations in Large Vision-Language Models via Dynamic Suppression of Language Priors](https://arxiv.org/abs/2602.22144)** | arXiv | 2026 | — |
| **[When Prompts Override Vision: Prompt-Induced Hallucinations in LVLMs](https://arxiv.org/abs/2604.21911)** | arXiv | 2026 | — |
| **[V-FAT: Benchmarking Visual Fidelity Against Text-bias](https://arxiv.org/abs/2601.04897)** | arXiv | 2026 | — |
| **[LanP: Rethinking the Impact of Language Priors in Large Vision-Language Models](https://arxiv.org/abs/2502.12359)** | arXiv | 2025 | — |
| **[Instruction Lens Score: Your Instruction Contributes a Powerful Object Hallucination Detector for Multimodal Large Language Models](https://arxiv.org/abs/2605.12258)** | ICML | 2026 | — |

### 3.2 Knowledge Conflicts

When the image, retrieved evidence, and parametric memory disagree, successful perception is not enough — the model must also choose the right source.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Pixels Versus Priors: Controlling Knowledge Priors in Vision-Language Models through Visual Counterfacts](https://arxiv.org/abs/2505.17127)** | EMNLP | 2025 | [DOI](https://doi.org/10.18653/v1/2025.emnlp-main.1262) |
| **[Rethinking Visual Neglect: Steering via Context-Preference for MLLM Hallucination Mitigation](https://arxiv.org/abs/2605.27993)** | arXiv | 2026 | — |
| **[Benchmarking Multimodal Knowledge Conflict for Large Multimodal Models](https://arxiv.org/abs/2505.19509)** | AAAI | 2026 | [DOI](https://doi.org/10.1609/aaai.v40i27.39385) · [Code](https://github.com/MLLMKCBENCH/MLLMKC) |
| **[Premise blindness in large vision-language models: Understanding and mitigating false-premise hallucination](https://doi.org/10.1016/j.ins.2026.124045)** | Information Sciences | 2027 | — |

### 3.3 Data Bias and Co-occurrence

Caption regularities, co-occurrence shortcuts, and uneven coverage shape both the content and the source preferences that enter competition.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Analyzing and Mitigating Object Hallucination: A Training Bias Perspective](https://arxiv.org/abs/2508.04567)** | AAAI | 2026 | [DOI](https://doi.org/10.1609/aaai.v40i8.37594) |
| **[Mitigating Object Hallucinations in Large Vision-Language Models through Visual Contrastive Decoding](https://arxiv.org/abs/2311.16922)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01316) · [Code](https://github.com/lying2020/MLLM_VCD) |
| **[HalluciDoctor: Mitigating Hallucinatory Toxicity in Visual Instruction Data](https://arxiv.org/abs/2311.13614)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01230) · [Code](https://github.com/Yuqifan1117/HalluciDoctor) |
| **[Causal-HalBench: Uncovering LVLMs Object Hallucinations Through Causal Intervention](https://arxiv.org/abs/2511.10268)** | AAAI | 2026 | [DOI](https://doi.org/10.1609/aaai.v40i40.40712) · [Code](https://github.com/zhexu-ustc/Causal-HalBench) |
| **[Multi-Object Hallucination in Vision Language Models](https://arxiv.org/abs/2407.06192)** | NeurIPS | 2024 | [DOI](https://doi.org/10.52202/079017-1409) |
| **[CIEM: Contrastive Instruction Evaluation Method for Better Instruction Tuning](https://arxiv.org/abs/2309.02301)** | arXiv | 2023 | — |
| **[Mitigating Hallucination in Large Multi-Modal Models via Robust Instruction Tuning](https://arxiv.org/abs/2306.14565)** | ICLR | 2024 | [Code](https://fuxiaoliu.github.io/LRV/) |

### 3.4 Beyond the Visual-Neglect Hypothesis

Visual neglect explains only part of the picture: stronger visual reliance can help or hurt, and some errors survive verified perception.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[ARTS: Alleviating Hallucinations in Large Vision-Language Models via Redundancy-Aware Token Selection](https://openreview.net/forum?id=6bvAX4PPdG)** | Preprint | 2025 | — |
| **[One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination](https://arxiv.org/abs/2603.10360)** | CVPR | 2026 | — |
| **[SeeMe: Mitigating Hallucinations in Large Vision-Language Models through Effective Visual Token Engineering](https://arxiv.org/abs/2607.04163)** | arXiv | 2026 | — |
| **[ACT Now: Preempting LVLM Hallucinations via Adaptive Context Integration](https://arxiv.org/abs/2604.00983)** | arXiv | 2026 | — |
| **[Treble Counterfactual VLMs: A Causal Approach to Hallucination](https://arxiv.org/abs/2503.06169)** | Findings of EMNLP | 2025 | [DOI](https://doi.org/10.18653/v1/2025.findings-emnlp.1000) |

---

## 4. Propagation Dynamics: How Evidence Is Lost

Once a preference is seeded, generation can amplify it. Visual evidence attenuates as the textual context grows, redundant or distracting tokens compete for attention, and decoding can rank an unsupported continuation above a grounded one.

This part collects mechanistic evidence on how influence declines along the pathway, and the named decoding-time phenomena that describe the resulting failure modes.

![Propagation dynamics](assets/fig06-propagation-dynamics.png)

### 4.1 Signal Attenuation Along the Pathway

Visual evidence available at input time need not retain influence later: as context grows, predictions increasingly depend on previously generated text.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[More Thought, Less Accuracy? On the Dual Nature of Reasoning in Vision-Language Models](https://arxiv.org/abs/2509.25848)** | ICLR | 2026 | — |
| **[Adaptive Residual-Update Steering for Low-Overhead Hallucination Mitigation in Large Vision-Language Models](https://arxiv.org/abs/2511.10292)** | ICML | 2026 | — |
| **[Finding the Correct Visual Evidence Without Forgetting: Mitigating Hallucination in LVLMs via Inter-Layer Visual Attention Discrepancy](https://arxiv.org/abs/2605.20965)** | ICML | 2026 | [Code](https://github.com/ytx-ML/ILVAD) |
| **[Revisit What You See: Revealing Visual Semantics in Vision Tokens to Guide LVLM Decoding](https://arxiv.org/abs/2506.09522)** | ACL | 2026 | [DOI](https://doi.org/10.18653/v1/2026.acl-long.262) |
| **[Mitigating Visual Forgetting via Take-along Visual Conditioning for Multi-modal Long CoT Reasoning](https://arxiv.org/abs/2503.13360)** | ACL | 2025 | [DOI](https://doi.org/10.18653/v1/2025.acl-long.257) · [Code](https://sun-hailong.github.io/projects/TVC) |

### 4.2 Noise and Redundant Visual Tokens

Attenuation justifies preserving useful evidence, not preserving every token: some tokens contribute little while others interfere with the requested claim.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[ARTS: Alleviating Hallucinations in Large Vision-Language Models via Redundancy-Aware Token Selection](https://openreview.net/forum?id=6bvAX4PPdG)** | Preprint | 2025 | — |
| **[One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination](https://arxiv.org/abs/2603.10360)** | CVPR | 2026 | — |
| **[SeeMe: Mitigating Hallucinations in Large Vision-Language Models through Effective Visual Token Engineering](https://arxiv.org/abs/2607.04163)** | arXiv | 2026 | — |
| **[ACT Now: Preempting LVLM Hallucinations via Adaptive Context Integration](https://arxiv.org/abs/2604.00983)** | arXiv | 2026 | — |

### 4.3 Decoding-Time Drift and Amplification

Representation quality constrains but does not determine the selected token — a competing candidate can outrank a grounded continuation the model still considers.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Curing Semantic Drift: A Dynamic Approach to Grounding Generation in Large Vision-Language Models](https://arxiv.org/abs/2506.21509)** | arXiv | 2025 | — |
| **[Inject to Heal: Alleviating Hallucination in LVLMs via Context Embedding Injection](https://doi.org/10.18653/v1/2026.findings-acl.2048)** | Findings of ACL | 2026 | — |
| **[Decoupling Contrastive Decoding: Robust Hallucination Mitigation in Multimodal Large Language Models](https://arxiv.org/abs/2504.08809)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-5559) |
| **[MaskCD: Mitigating LVLM Hallucinations by Image Head Masked Contrastive Decoding](https://arxiv.org/abs/2510.02790)** | Findings of EMNLP | 2025 | [DOI](https://doi.org/10.18653/v1/2025.findings-emnlp.1025) · [Code](https://github.com/Deng-Jingyuan/MaskCD) |

### 4.4 Special Decoding Phenomena

Named behaviours organized around attention routing, candidate ranking, knowledge use, and response position, with different degrees of mechanistic support.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[OPERA: Alleviating Hallucination in Multi-Modal Large Language Models via Over-Trust Penalty and Retrospection-Allocation](https://arxiv.org/abs/2311.17911)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01274) · [Code](https://github.com/shikiw/OPERA) |
| **[Pensieve: Retrospect-then-Compare Mitigates Visual Hallucination](https://arxiv.org/abs/2403.14401)** | arXiv | 2024 | [Code](https://github.com/DingchenYang99/Pensieve) |
| **[HallE-Control: Controlling Object Hallucination in Large Multimodal Models](https://arxiv.org/abs/2310.01779)** | arXiv | 2024 | [Code](https://github.com/bronyayang/HallE_Switch) |
| **[VIGC: Visual Instruction Generation and Correction](https://arxiv.org/abs/2308.12714)** | AAAI | 2024 | [DOI](https://doi.org/10.1609/aaai.v38i6.28338) · [Code](https://opendatalab.github.io/VIGC/) |
| **[EFUF: Efficient Fine-Grained Unlearning Framework for Mitigating Hallucinations in Multimodal Large Language Models](https://arxiv.org/abs/2402.09801)** | EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.67) |

---

## 5. Long-Form Propagation: When Errors Become Context

Single-turn benchmarks hide the most consequential failure mode: an unsupported claim can survive into later reasoning steps, dialogue turns, and video segments. Earlier outputs become the evidence that later outputs rely on.

This part reviews cascade evidence across four boundaries — reasoning chains, multi-turn dialogue, temporal video, and cross-modal conflict.

![Long-form propagation](assets/fig07-long-form.png)

### 5.1 Visual Forgetting in Reasoning Chains

A chain may preserve its textual steps while becoming less dependent on the image; the question is whether each later deduction still uses the evidence it requires.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Mitigating Visual Forgetting via Take-along Visual Conditioning for Multi-modal Long CoT Reasoning](https://arxiv.org/abs/2503.13360)** | ACL | 2025 | [DOI](https://doi.org/10.18653/v1/2025.acl-long.257) · [Code](https://sun-hailong.github.io/projects/TVC) |
| **[ACT Now: Preempting LVLM Hallucinations via Adaptive Context Integration](https://arxiv.org/abs/2604.00983)** | arXiv | 2026 | — |

### 5.2 Snowballing in Multi-Turn Dialogue

Earlier answers become context for later questions, which may themselves presuppose those answers, so an unsupported statement can persist far beyond the turn that produced it.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[MM-Snowball: Evaluating and Mitigating Hallucination Snowballing in Multimodal Multi-Turn Dialogue](https://arxiv.org/abs/2606.00622)** | ICML | 2026 | — |
| **[Investigating and Mitigating the Multimodal Hallucination Snowballing in Large Vision-Language Models](https://arxiv.org/abs/2407.00569)** | ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.acl-long.648) · [Code](https://github.com/whongzhong/MMHalSnowball) |

### 5.3 Temporal Hallucination in Video

A timeline makes evidence itself temporal: a response can invent an event, reverse real events, or misdescribe a scene transition.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[VidHal: Benchmarking Temporal Hallucinations in Vision LLMs](https://arxiv.org/abs/2411.16771)** | TMLR | 2026 | — |
| **[Mementos: A Comprehensive Benchmark for Multimodal Large Language Model Reasoning over Image Sequences](https://arxiv.org/abs/2401.10529)** | ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.acl-long.25) · [Code](https://github.com/umd-huang-lab/Mementos) |
| **[ARGUS: Hallucination and Omission Evaluation in Video-LLMs](https://arxiv.org/abs/2506.07371)** | ICCV | 2025 | [DOI](https://doi.org/10.1109/iccv51701.2025.01886) · [Code](https://github.com/JARVVVIS/argus) |
| **[VidHalluc: Evaluating Temporal Hallucinations in Multimodal Large Language Models for Video Understanding](https://arxiv.org/abs/2412.03735)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.01281) · [Code](https://people-robots.github.io/vidhalluc) |
| **[EventHallusion: Diagnosing Event Hallucinations in Video LLMs](https://arxiv.org/abs/2409.16597)** | arXiv | 2024 | — |
| **[TempCompass: Do Video LLMs Really Understand Videos?](https://arxiv.org/abs/2403.00476)** | Findings of ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.findings-acl.517) |

### 5.4 Cross-Modal Conflicts

Audio–visual generation adds source attribution: the model must distinguish what is seen from what is heard when the two disagree.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[AVCD: Mitigating Hallucinations in Audio-Visual Large Language Models through Contrastive Decoding](https://arxiv.org/abs/2505.20862)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-2121) · [Code](https://github.com/kaistmm/AVCD) |

---

## 6. Benchmarks and Metrics: What a Protocol Can Observe

Evaluation protocols differ in what they can inspect. The survey organizes benchmarks by observability: **L1** endpoint scoring of completed answers, **L2** process observation of intermediate steps or generation cycles, and **L3** fine-grained localization of unsupported spans, objects, or regions.

The levels are complementary rather than hierarchical — an L3 annotation can locate an error without exposing its cause, and an L2 trace can expose a faulty step without naming the responsible visual region. A final subsection collects work on metric reliability, judge behaviour, and contamination, which determines whether any of these measurements can be trusted.

![Benchmark designs](assets/fig08-benchmark-designs.png)

### 6.1 Discriminative and Free-Form Endpoint Benchmarks (L1)

Discriminative tasks constrain the answer (object existence, forced choice); free-form tasks let the model choose which details to mention. The formats test different decisions and should not be mixed.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Negative Object Presence Evaluation (NOPE) to Measure Object Hallucination in Vision-Language Models](https://arxiv.org/abs/2310.05338)** | ALVR | 2024 | [DOI](https://doi.org/10.18653/v1/2024.alvr-1.4) |
| **[Evaluating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2305.10355)** | EMNLP | 2023 | [DOI](https://doi.org/10.18653/v1/2023.emnlp-main.20) · [Code](https://github.com/RUCAIBox/POPE) |
| **[CIEM: Contrastive Instruction Evaluation Method for Better Instruction Tuning](https://arxiv.org/abs/2309.02301)** | arXiv | 2023 | — |
| **[Evaluation and mitigation of agnosia in multimodal large language models](https://arxiv.org/abs/2309.04041)** | arXiv | 2023 | — |
| **[Behind the Magic, MerLim: Multi-modal Evaluation Benchmark for Large Image-Language Models](https://arxiv.org/abs/2312.02219)** | CVPRW | 2025 | [DOI](https://doi.org/10.1109/cvprw67362.2025.00054) · [Code](https://github.com/ojedaf/MERLIM) |
| **[Evaluating and Mitigating Object Hallucination in Large Vision-Language Models: Can They Still See Removed Objects?](https://doi.org/10.18653/v1/2025.naacl-long.349)** | NAACL | 2025 | — |
| **[MME: A Comprehensive Evaluation Benchmark for Multimodal Large Language Models](https://arxiv.org/abs/2306.13394)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-4899) · [Code](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models/tree/Evaluation) |
| **[HallusionBench: An Advanced Diagnostic Suite for Entangled Language Hallucination and Visual Illusion in Large Vision-Language Models](https://arxiv.org/abs/2310.14566)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01363) · [Code](https://github.com/tianyi-lab/HallusionBench) |
| **[MM-SAP: A Comprehensive Benchmark for Assessing Self-Awareness of Multimodal Large Language Models in Perception](https://arxiv.org/abs/2401.07529)** | ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.acl-long.498) · [Code](https://github.com/YHWmz/MM-SAP) |
| **[Benchmarking Multimodal Knowledge Conflict for Large Multimodal Models](https://arxiv.org/abs/2505.19509)** | AAAI | 2026 | [DOI](https://doi.org/10.1609/aaai.v40i27.39385) · [Code](https://github.com/MLLMKCBENCH/MLLMKC) |
| **[Insight Over Sight: Exploring the Vision-Knowledge Conflicts in Multimodal LLMs](https://arxiv.org/abs/2410.08145)** | ACL | 2025 | [DOI](https://doi.org/10.18653/v1/2025.acl-long.872) · [Code](https://github.com/xyliu-cs/ConflictVIS) |
| **[FREAK: A Fine-grained Hallucination Evaluation Benchmark for Advanced MLLMs](https://arxiv.org/abs/2603.19765)** | ICLR | 2026 | — |
| **[Visual Hallucinations of Multi-modal Large Language Models](https://arxiv.org/abs/2402.14683)** | Findings of ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.findings-acl.573) · [Code](https://github.com/wenhuang2000/VHTest) |
| **[SHALE: A Scalable Benchmark for Fine-grained Hallucination Evaluation in LVLMs](https://arxiv.org/abs/2508.09584)** | ACM MM | 2025 | [DOI](https://doi.org/10.1145/3746027.3758308) · [Code](https://github.com/BeiiiY/SHALE) |
| **[PhD: A ChatGPT-Prompted Visual Hallucination Evaluation Dataset](https://arxiv.org/abs/2403.11116)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.01849) · [Code](https://github.com/jiazhen-code/PhD) |
| **[FIHA: Automated Fine-grained Hallucinations Evaluations in Large Vision Language Models with Davidson Scene Graphs](https://doi.org/10.18653/v1/2025.findings-acl.622)** | Findings of ACL | 2025 | [Code](https://github.com/confidentzzzs/FIHA) |
| **[How Easy is It to Fool Your Multimodal LLMs? An Empirical Analysis on Deceptive Prompts](https://arxiv.org/abs/2402.13220)** | arXiv | 2024 | — |
| **[The Instinctive Bias: Spurious Images Lead to Illusion in MLLMs](https://arxiv.org/abs/2402.03757)** | EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.904) · [Code](https://github.com/MasaiahHan/CorrelationQA) |
| **[See Both Ways: A Bidirectional Evaluation of Multimodal Language Models and Human Spontaneous Speech for Image Captioning](https://openreview.net/forum?id=PkYpQohQH9)** | Preprint | 2026 | [Paper](https://openreview.net/pdf?id=mWJ0EBxCqc) |
| **[VALOR-EVAL: Holistic Coverage and Faithfulness Evaluation of Large Vision-Language Models](https://arxiv.org/abs/2404.13874)** | Findings of ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.findings-acl.105) |
| **[Object Hallucination in Image Captioning](https://arxiv.org/abs/1809.02156)** | EMNLP | 2018 | [DOI](https://doi.org/10.18653/v1/d18-1437) · [Code](https://github.com/LisaAnne/Hallucination) |
| **[AMBER: An LLM-free Multi-dimensional Benchmark for MLLMs Hallucination Evaluation](https://arxiv.org/abs/2311.07397)** | arXiv | 2024 | [Code](https://github.com/junyangwang0410/AMBER) |
| **[THRONE: An Object-based Hallucination Benchmark for the Free-form Generations of Large Vision-Language Models](https://arxiv.org/abs/2405.05256)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.02571) |
| **[Evaluating and Analyzing Relationship Hallucinations in Large Vision-Language Models](https://arxiv.org/abs/2406.16449)** | ICML | 2024 | [DOI](https://doi.org/10.1109/tpami.2026.3656175) |

### 6.2 Process-Level Evaluation (L2)

Intermediate reasoning steps, repeated generation cycles, or multi-image descriptions are scored directly instead of only the final answer.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[VideoHallucer: Evaluating Intrinsic and Extrinsic Hallucinations in Large Video-Language Models](https://arxiv.org/abs/2406.16338)** | arXiv | 2024 | — |
| **[Mementos: A Comprehensive Benchmark for Multimodal Large Language Model Reasoning over Image Sequences](https://arxiv.org/abs/2401.10529)** | ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.acl-long.25) · [Code](https://github.com/umd-huang-lab/Mementos) |
| **[ARGUS: Hallucination and Omission Evaluation in Video-LLMs](https://arxiv.org/abs/2506.07371)** | ICCV | 2025 | [DOI](https://doi.org/10.1109/iccv51701.2025.01886) · [Code](https://github.com/JARVVVIS/argus) |
| **[VidHalluc: Evaluating Temporal Hallucinations in Multimodal Large Language Models for Video Understanding](https://arxiv.org/abs/2412.03735)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.01281) · [Code](https://people-robots.github.io/vidhalluc) |
| **[AVHBench: A Cross-Modal Hallucination Benchmark for Audio-Visual Large Language Models](https://arxiv.org/abs/2410.18325)** | ICLR | 2025 | [Code](https://github.com/kaist-ami/AVHBench) |
| **[FaithScore: Fine-grained Evaluations of Hallucinations in Large Vision-Language Models](https://arxiv.org/abs/2311.01477)** | Findings of EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.findings-emnlp.290) |
| **[Models See Hallucinations: Evaluating the Factuality in Video Captioning](https://arxiv.org/abs/2303.02961)** | EMNLP | 2023 | [DOI](https://doi.org/10.18653/v1/2023.emnlp-main.723) |
| **[Unified Hallucination Detection for Multimodal Large Language Models](https://arxiv.org/abs/2402.03190)** | ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.acl-long.178) |
| **[Visual hallucination detection in large vision-language models via evidential conflict](https://arxiv.org/abs/2506.19513)** | Int. J. Approx. Reason. | 2025 | [DOI](https://doi.org/10.1016/j.ijar.2025.109507) · [Code](https://github.com/HT86159/Evidential-Conflict) |
| **[Benchmarking Fine-Grained Error Detection in Multimodal Reasoning](https://doi.org/10.18653/v1/2026.acl-long.2068)** | ACL | 2026 | — |
| **[GenCeption: Evaluate Vision LLMs with Unlabeled Unimodal Data](https://arxiv.org/abs/2402.14973)** | CSL | 2025 | [DOI](https://doi.org/10.1016/j.csl.2025.101785) · [Code](https://github.com/EQTPartners/GenCeption) |
| **[MIRAGE: Assessing Hallucination in Multimodal Reasoning Chains of MLLM](https://arxiv.org/abs/2505.24238)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-4099) · [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b238324b309da12c7446d92c14db9f7e-Abstract-Conference.html) |

### 6.3 Fine-Grained Localization (L3)

Which part of a response lacks support, and with what confidence — important when correct and incorrect claims coexist in one answer.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[MHALO: Evaluating MLLMs as Fine-grained Hallucination Detectors](https://doi.org/10.18653/v1/2025.findings-acl.478)** | Findings of ACL | 2025 | [Paper](https://aclanthology.org/2025.findings-acl.478/) |
| **[HalLoc: Token-level Localization of Hallucinations for Vision Language Models](https://arxiv.org/abs/2506.10286)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.02782) · [Code](https://github.com/dbsltm/cvpr25_halloc) |
| **[Can Humans Dream of Electric Sheep? Human-Written Samples for Fine-Grained Vision-and-Language Hallucination Benchmarking](https://arxiv.org/abs/2608.01021)** | EMNLP | 2026 | — |

### 6.4 Metric Reliability, Judges, and Contamination

Benchmark quality, judge agreement, decoding sensitivity, label noise, and unimodal or cross-modal contamination decide whether hallucination numbers mean anything.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Evaluating the Quality of Hallucination Benchmarks for Large Vision-Language Models](https://arxiv.org/abs/2406.17115)** | arXiv | 2024 | — |
| **[RePOPE: Impact of Annotation Errors on the POPE Benchmark](https://arxiv.org/abs/2504.15707)** | arXiv | 2025 | — |
| **[MLLM-as-a-Judge: Assessing Multimodal LLM-as-a-Judge with Vision-Language Benchmark](https://arxiv.org/abs/2402.04788)** | ICML | 2024 | — |
| **[MM-JudgeBias: A Benchmark for Evaluating Compositional Biases in MLLM-as-a-Judge](https://arxiv.org/abs/2604.18164)** | ACL | 2026 | [DOI](https://doi.org/10.18653/v1/2026.acl-long.1162) |
| **[Are We on the Right Way for Evaluating Large Vision-Language Models?](https://arxiv.org/abs/2403.20330)** | NeurIPS | 2024 | [DOI](https://doi.org/10.52202/079017-0850) |
| **[Both Text and Images Leaked! A Systematic Analysis of Data Contamination in Multimodal LLM](https://arxiv.org/abs/2411.03823)** | Findings of EMNLP | 2025 | [DOI](https://doi.org/10.18653/v1/2025.findings-emnlp.556) |
| **[MLLMs-Augmented Visual-Language Representation Learning](https://arxiv.org/abs/2311.18765)** | arXiv | 2023 | [Code](https://github.com/lyq312318224/MLLMs-Augmented) |
| **[Mitigating Hallucination in Large Multi-Modal Models via Robust Instruction Tuning](https://arxiv.org/abs/2306.14565)** | ICLR | 2024 | [Code](https://fuxiaoliu.github.io/LRV/) |
| **[HalluciDoctor: Mitigating Hallucinatory Toxicity in Visual Instruction Data](https://arxiv.org/abs/2311.13614)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01230) · [Code](https://github.com/Yuqifan1117/HalluciDoctor) |
| **[Hallucination Augmented Contrastive Learning for Multimodal Large Language Model](https://arxiv.org/abs/2312.06968)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.02553) |
| **[Aligning Large Multimodal Models with Factually Augmented RLHF](https://arxiv.org/abs/2309.14525)** | Findings of ACL | 2024 | [Code](https://llava-rlhf.github.io/) |
| **[RLHF-V: Towards Trustworthy MLLMs via Behavior Alignment from Fine-grained Correctional Human Feedback](https://arxiv.org/abs/2312.00849)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01310) · [Code](https://rlhf-v.github.io/) |
| **[Beyond hallucinations: Enhancing lvlms through hallucination-aware direct preference optimization](https://arxiv.org/abs/2311.16839)** | arXiv | 2023 | — |
| **[Detecting and preventing hallucinations in large vision language models](https://arxiv.org/abs/2308.06394)** | AAAI | 2024 | [DOI](https://doi.org/10.1609/aaai.v38i16.29771) |
| **[FACT: Teaching MLLMs with Faithful, Concise and Transferable Rationales](https://arxiv.org/abs/2404.11129)** | ACM MM | 2024 | [DOI](https://doi.org/10.1145/3664647.3681552) |
| **[RLAIF-V: Open-Source AI Feedback Leads to Super GPT-4V Trustworthiness](https://arxiv.org/abs/2405.17220)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.01861) · [Code](https://github.com/RLHF-V/RLAIF-V) |
| **[V-DPO: Mitigating Hallucination in Large Vision Language Models via Vision-Guided Direct Preference Optimization](https://arxiv.org/abs/2411.02712)** | Findings of EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.findings-emnlp.775) · [Code](https://github.com/YuxiXie/V-DPO) |
| **[Antidote: A Unified Framework for Mitigating LVLM Hallucinations in Counterfactual Presupposition and Object Perception](https://arxiv.org/abs/2504.20468)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.01365) · [Code](https://github.com/Wu0409/Antidote) |
| **[Mitigating Hallucinations in Large Vision-Language Models via Entity-Centric Multimodal Preference Optimization](https://arxiv.org/abs/2506.04039)** | EMNLP | 2025 | [DOI](https://doi.org/10.18653/v1/2025.emnlp-main.982) |
| **[Mitigating object hallucinations via sentence-level early intervention](https://arxiv.org/abs/2507.12455)** | ICCV | 2025 | [DOI](https://doi.org/10.1109/ICCV51701.2025.00067) · [Code](https://github.com/pspdada/SENTINEL) |
| **[Causal-HalBench: Uncovering LVLMs Object Hallucinations Through Causal Intervention](https://arxiv.org/abs/2511.10268)** | AAAI | 2026 | [DOI](https://doi.org/10.1609/aaai.v40i40.40712) · [Code](https://github.com/zhexu-ustc/Causal-HalBench) |
| **[Rethinking Visual Neglect: Steering via Context-Preference for MLLM Hallucination Mitigation](https://arxiv.org/abs/2605.27993)** | arXiv | 2026 | — |
| **[From clip to dino: Visual encoders shout in multi-modal large language models](https://arxiv.org/abs/2310.08825)** | arXiv | 2023 | — |
| **[Eyes Wide Shut? Exploring the Visual Shortcomings of Multimodal LLMs](https://arxiv.org/abs/2401.06209)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.00914) · [Code](https://github.com/tsb0601/MMVP) |
| **[From Training-Free to Adaptive: Empirical Insights into MLLMs' Understanding of Detection Information](https://arxiv.org/abs/2401.17981)** | IJCV | 2026 | [DOI](https://doi.org/10.1007/s11263-026-02877-1) |
| **[DualFocus: Integrating Macro and Micro Perspectives in Multi-modal Large Language Models](https://arxiv.org/abs/2402.14767)** | arXiv | 2024 | [Code](https://github.com/InternLM/InternLM-XComposer/blob/main/projects/DualFocus) |
| **[Joint Visual and Text Prompting for Improved Object-Centric Perception with Multimodal Large Language Models](https://arxiv.org/abs/2404.04514)** | arXiv | 2024 | [Code](https://github.com/jiangsongtao/VTprompt) |
| **[Understanding and Mitigating Hallucination in Large Vision-Language Models via Modular Attribution and Intervention](https://openreview.net/forum?id=Bjq4W7P2Us)** | ICLR | 2025 | — |
| **[ClearSight: Visual Signal Enhancement for Object Hallucination Mitigation in Multimodal Large Language Models](https://arxiv.org/abs/2503.13107)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.01363) · [Code](https://github.com/ustc-hyin/ClearSight) |
| **[Adaptive Residual-Update Steering for Low-Overhead Hallucination Mitigation in Large Vision-Language Models](https://arxiv.org/abs/2511.10292)** | ICML | 2026 | — |
| **[V-ITI: Mitigating Hallucinations in Multimodal Large Language Models via Visual Inference-Time Intervention](https://arxiv.org/abs/2512.03542)** | arXiv | 2025 | — |
| **[REVIS: Sparse Latent Steering to Mitigate Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2602.11824)** | ICML | 2026 | — |
| **[Finding the Correct Visual Evidence Without Forgetting: Mitigating Hallucination in LVLMs via Inter-Layer Visual Attention Discrepancy](https://arxiv.org/abs/2605.20965)** | ICML | 2026 | [Code](https://github.com/ytx-ML/ILVAD) |
| **[SeeMe: Mitigating Hallucinations in Large Vision-Language Models through Effective Visual Token Engineering](https://arxiv.org/abs/2607.04163)** | arXiv | 2026 | — |
| **[CausalLens: Sensitivity-Guided Multi-Head Causal Intervention for Hallucination Mitigation in Large Vision-Language Models](https://scholar.google.com/scholar?q=CausalLens:+Sensitivity-Guided+Multi-Head+Causal+Intervention+for+Hallucination+Mitigation+in+Large+Vision-Language+Models)** | CVPR | 2026 | [Code](https://github.com/jijy20/CausalLens) |
| **[OPERA: Alleviating Hallucination in Multi-Modal Large Language Models via Over-Trust Penalty and Retrospection-Allocation](https://arxiv.org/abs/2311.17911)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01274) · [Code](https://github.com/shikiw/OPERA) |
| **[Mitigating Object Hallucinations in Large Vision-Language Models through Visual Contrastive Decoding](https://arxiv.org/abs/2311.16922)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01316) · [Code](https://github.com/lying2020/MLLM_VCD) |
| **[Pensieve: Retrospect-then-Compare Mitigates Visual Hallucination](https://arxiv.org/abs/2403.14401)** | arXiv | 2024 | [Code](https://github.com/DingchenYang99/Pensieve) |
| **[HALC: Object Hallucination Reduction via Adaptive Focal-Contrast Decoding](https://arxiv.org/abs/2403.00425)** | ICML | 2024 | [Code](https://github.com/BillChan226/HALC) |
| **[Multi-Modal Hallucination Control by Visual Information Grounding](https://arxiv.org/abs/2403.14003)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01356) · [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Favero_Multi-Modal_Hallucination_Control_by_Visual_Information_Grounding_CVPR_2024_paper.html) |
| **[Decoupling Contrastive Decoding: Robust Hallucination Mitigation in Multimodal Large Language Models](https://arxiv.org/abs/2504.08809)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-5559) |
| **[MaskCD: Mitigating LVLM Hallucinations by Image Head Masked Contrastive Decoding](https://arxiv.org/abs/2510.02790)** | Findings of EMNLP | 2025 | [DOI](https://doi.org/10.18653/v1/2025.findings-emnlp.1025) · [Code](https://github.com/Deng-Jingyuan/MaskCD) |
| **[AVCD: Mitigating Hallucinations in Audio-Visual Large Language Models through Contrastive Decoding](https://arxiv.org/abs/2505.20862)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-2121) · [Code](https://github.com/kaistmm/AVCD) |
| **[TruthPrInt: Mitigating Large Vision-Language Models Object Hallucination via Latent Truthful-Guided Pre-Intervention](https://arxiv.org/abs/2503.10602)** | ICCV | 2025 | [DOI](https://doi.org/10.1109/iccv51701.2025.00692) · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Duan_TruthPrInt_Mitigating_Large_Vision-Language_Models_Object_Hallucination_Via_Latent_Truthful-Guided_ICCV_2025_paper.html) |
| **[Curing Semantic Drift: A Dynamic Approach to Grounding Generation in Large Vision-Language Models](https://arxiv.org/abs/2506.21509)** | arXiv | 2025 | — |
| **[Activation Steering Decoding: Mitigating Hallucination in Large Vision-Language Models through Bidirectional Hidden State Intervention](https://doi.org/10.18653/v1/2025.acl-long.634)** | ACL | 2025 | [Paper](https://aclanthology.org/2025.acl-long.634/) |
| **[DiVE: Decoupling Intra-layer Visual Evidence for Mitigating Hallucinations in Large Vision-Language Models](https://doi.org/10.18653/v1/2026.acl-long.1742)** | ACL | 2026 | [Paper](https://aclanthology.org/2026.acl-long.1742/) |
| **[Correlation-Flip Visual Injection for Hallucination Mitigation in Large Vision-Language Models](https://doi.org/10.18653/v1/2026.emnlp-main.1161)** | EMNLP | 2026 | [Paper](https://aclanthology.org/2026.emnlp-main.1161/) |
| **[Woodpecker: Hallucination Correction for Multimodal Large Language Models](https://arxiv.org/abs/2310.16045)** | SCIS | 2024 | [DOI](https://doi.org/10.1007/s11432-024-4251-x) · [Code](https://github.com/BradyFU/Woodpecker) |
| **[Analyzing and Mitigating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2310.00754)** | ICLR | 2024 | [Code](https://github.com/YiyangZhou/LURE) |
| **[Volcano: Mitigating Multimodal Hallucination through Self-Feedback Guided Revision](https://arxiv.org/abs/2311.07362)** | NAACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.naacl-long.23) · [Code](https://github.com/kaistAI/Volcano) |
| **[Pelican: Correcting Hallucination in Vision-LLMs via Claim Decomposition and Program of Thought Verification](https://arxiv.org/abs/2407.02352)** | EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.470) · [Paper](https://aclanthology.org/2024.emnlp-main.470/) |
| **[HallE-Control: Controlling Object Hallucination in Large Multimodal Models](https://arxiv.org/abs/2310.01779)** | arXiv | 2024 | [Code](https://github.com/bronyayang/HallE_Switch) |
| **[VIGC: Visual Instruction Generation and Correction](https://arxiv.org/abs/2308.12714)** | AAAI | 2024 | [DOI](https://doi.org/10.1609/aaai.v38i6.28338) · [Code](https://opendatalab.github.io/VIGC/) |
| **[Cantor: Inspiring Multimodal Chain-of-Thought of MLLM](https://arxiv.org/abs/2404.16033)** | ACM MM | 2024 | [DOI](https://doi.org/10.1145/3664647.3681249) · [Code](https://ggg0919.github.io/cantor/) |
| **[EFUF: Efficient Fine-Grained Unlearning Framework for Mitigating Hallucinations in Multimodal Large Language Models](https://arxiv.org/abs/2402.09801)** | EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.67) |
| **[Investigating and Mitigating the Multimodal Hallucination Snowballing in Large Vision-Language Models](https://arxiv.org/abs/2407.00569)** | ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.acl-long.648) · [Code](https://github.com/whongzhong/MMHalSnowball) |
| **[Mitigating Visual Forgetting via Take-along Visual Conditioning for Multi-modal Long CoT Reasoning](https://arxiv.org/abs/2503.13360)** | ACL | 2025 | [DOI](https://doi.org/10.18653/v1/2025.acl-long.257) · [Code](https://sun-hailong.github.io/projects/TVC) |
| **[ACT Now: Preempting LVLM Hallucinations via Adaptive Context Integration](https://arxiv.org/abs/2604.00983)** | arXiv | 2026 | — |

### 6.5 Benchmark Observability Index

The survey's benchmark table, reproduced with links. Level **L1** = endpoint observation, **L2** = process observation, **L3** = fine-grained localization.

| **Benchmark** | Year | Level | Modality | What it examines | Links |
| :-- | :--: | :--: | :--: | :-- | :-- |
| **[POPE](https://arxiv.org/abs/2305.10355)** | 2023 | L1 | Image | Object existence; random, popular, and adversarial negatives | [DOI](https://doi.org/10.18653/v1/2023.emnlp-main.20) · [Code](https://github.com/shiyixu45/POPE_v2) |
| **[CIEM](https://arxiv.org/abs/2309.02301)** | 2023 | L1 | Image | Object existence, properties, and actions | — |
| **[EMMA](https://arxiv.org/abs/2309.04041)** | 2023 | L1 | Image | Object existence, properties, actions, and placement | — |
| **[Merlim](https://arxiv.org/abs/2312.02219)** | 2025 | L1 | Image | Recognition, relations, counting, and edited images | [DOI](https://doi.org/10.1109/cvprw67362.2025.00054) · [Code](https://github.com/ojedaf/MERLIM) |
| **[MME](https://arxiv.org/abs/2306.13394)** | 2025 | L1 | Image | Perception and cognition tasks | [DOI](https://doi.org/10.52202/085713-4899) · [Code](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models/tree/Evaluation) |
| **[HallusionBench](https://arxiv.org/abs/2310.14566)** | 2024 | L1 | Image | Visual dependence and parametric knowledge | [DOI](https://doi.org/10.1109/cvpr52733.2024.01363) · [Code](https://github.com/tianyilab/HallusionBench) |
| **[MM-SAP](https://arxiv.org/abs/2401.07529)** | 2024 | L1 | Image | Answerability and perceptual self-awareness | [DOI](https://doi.org/10.18653/v1/2024.acl-long.498) · [Code](https://github.com/YHWmz/MM-SAP) |
| **[VHTest](https://arxiv.org/abs/2402.14683)** | 2024 | L1 | Image | Synthesized visual hallucination cases | [DOI](https://doi.org/10.18653/v1/2024.findings-acl.573) · [Code](https://github.com/wenhuang2000/VHTest) |
| **[CHAIR](https://arxiv.org/abs/1809.02156)** | 2018 | L1 | Image | Unsupported objects in captions | [DOI](https://doi.org/10.18653/v1/d18-1437) · [Code](https://github.com/LisaAnne/Hallucination) |
| **[AMBER](https://arxiv.org/abs/2311.07397)** | 2024 | L1 | Image | Existence, attributes, relations, and caption objects | [Code](https://github.com/junyangwang0410/AMBER) |
| **[MAD-Bench](https://arxiv.org/abs/2402.13220)** | 2024 | L1 | Image | Responses to deceptive prompts | — |
| **[CorrelationQA](https://arxiv.org/abs/2402.03757)** | 2024 | L1 | Image | Responses to misleading visual inputs | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.904) · [Code](https://github.com/MasaiahHan/CorrelationQA) |
| **[Mementos](https://arxiv.org/abs/2401.10529)** | 2024 | L1 | Image | Objects and events across image sequences | [DOI](https://doi.org/10.18653/v1/2024.acl-long.25) · [Code](https://github.com/umd-huanglab/Mementos) |
| **[UniHD](https://arxiv.org/abs/2402.03190)** | 2024 | L1 | Image | Claim verification across image-to-text and text-to-image tasks | [DOI](https://doi.org/10.18653/v1/2024.acl-long.178) |
| **[ROHE](https://doi.org/10.18653/v1/2025.naacl-long.349)** | 2025 | L1 | Image | Recognition of digitally removed objects | — |
| **[MMKC-Bench](https://arxiv.org/abs/2505.19509)** | 2026 | L1 | Image | Multimodal knowledge conflicts | [DOI](https://doi.org/10.1609/aaai.v40i27.39385) · [Code](https://github.com/MLLMKCBENCH/MLLMKC) |
| **[ConflictVis](https://arxiv.org/abs/2410.08145)** | 2025 | L1 | Image | Commonsense-level vision--knowledge conflicts | [DOI](https://doi.org/10.18653/v1/2025.acl-long.872) · [Code](https://github.com/xyliu-cs/ConflictVIS) |
| **[PhD](https://arxiv.org/abs/2403.11116)** | 2025 | L1 | Image | Recognition tasks and adversarial questioning modes | [DOI](https://doi.org/10.1109/cvpr52734.2025.01849) · [Code](https://github.com/jiazhen-code/PhD) |
| **[FIHA](https://doi.org/10.18653/v1/2025.findings-acl.622)** | 2025 | L1 | Image | Object, attribute, and relation questions from scene graphs | [Code](https://github.com/confidentzzzs/FIHA) |
| **[Bi-Eval](https://openreview.net/forum?id=PkYpQohQH9)** | 2026 | L1 | Image | Human--model bidirectional caption comparison | [Code](https://openreview.net/pdf?id=mWJ0EBxCqc) |
| **[PRE-HAL](https://arxiv.org/abs/2506.19513)** | 2025 | L1 | Image | Perception and reasoning cases; evidential conflict | [DOI](https://doi.org/10.1016/j.ijar.2025.109507) · [Code](https://github.com/HT86159/Evidential-Conflict) |
| **[ARGUS](https://arxiv.org/abs/2506.07371)** | 2025 | L1 | Video | Hallucinations and omissions in video descriptions | [DOI](https://doi.org/10.1109/iccv51701.2025.01886) · [Code](https://github.com/JARVVVIS/argus) |
| **[VidHalluc](https://arxiv.org/abs/2412.03735)** | 2025 | L1 | Video | Action, temporal-order, and transition errors | [DOI](https://doi.org/10.1109/cvpr52734.2025.01281) · [Code](https://people-robots.github.io/vidhalluc) |
| **[SHALE](https://arxiv.org/abs/2508.09584)** | 2025 | L1 | Image | Faithfulness and factuality under fine-grained perturbations | [DOI](https://doi.org/10.1145/3746027.3758308) · [Code](https://github.com/BeiiiY/SHALE) |
| **[AVHBench](https://arxiv.org/abs/2410.18325)** | 2025 | L1 | Audio-Visual | Hallucination under joint audio--visual evidence | [Code](https://github.com/kaist-ami/AVHBench) |
| **[GenCeption](https://arxiv.org/abs/2402.14973)** | 2025 | L2 | Image | Semantic consistency across generation cycles | [DOI](https://doi.org/10.1016/j.csl.2025.101785) · [Code](https://github.com/EQTPartners/GenCeption) |
| **[MIRAGE](https://arxiv.org/abs/2505.24238)** | 2025 | L2 | Image | Final answers, intermediate steps, and reasoning chains | [DOI](https://doi.org/10.52202/085713-4099) · [Code](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b238324b309da12c7446d92c14db9f7e-Abstract-Conference.html) |
| **[MHALO](https://doi.org/10.18653/v1/2025.findings-acl.478)** | 2025 | L3 | Image | Token-level detection across twelve hallucination types | [Code](https://aclanthology.org/2025.findings-acl.478/) |
| **[HalLoc](https://arxiv.org/abs/2506.10286)** | 2025 | L3 | Image | Token-level localization with graded confidence | [DOI](https://doi.org/10.1109/cvpr52734.2025.02782) · [Code](https://github.com/dbsltm/cvpr25_halloc) |

---

## 7. Mitigation: Where to Intervene

Mitigation methods are easiest to compare when described by where they act. The survey uses three dimensions: **position** (seed, path, amplification, endpoint, loop), **mechanism** (logits, attention, residual states, visual tokens, context, preference and training data), and **scope** (local correction versus intervention across linked steps).

Methods are listed below by their primary position, followed by a master comparison table of 54 methods and a quantitative comparison of representative methods on a shared LLaVA-1.5-7B setting.

![Intervention positions](assets/fig09-mitigation-positions.png)

### 7.1 Training-Stage Interventions

Improve the evidence entering generation or change the model's preference for grounded responses — data curation, preference optimization, and visual-front-end changes.

![Visual evidence preparation and alignment](assets/fig11-modalities-gap.png)

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[V-DPO: Mitigating Hallucination in Large Vision Language Models via Vision-Guided Direct Preference Optimization](https://arxiv.org/abs/2411.02712)** | Findings of EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.findings-emnlp.775) · [Code](https://github.com/YuxiXie/V-DPO) |
| **[From clip to dino: Visual encoders shout in multi-modal large language models](https://arxiv.org/abs/2310.08825)** | arXiv | 2023 | — |
| **[Eyes Wide Shut? Exploring the Visual Shortcomings of Multimodal LLMs](https://arxiv.org/abs/2401.06209)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.00914) · [Code](https://github.com/tsb0601/MMVP) |
| **[Visual Evidence Prompting Mitigates Hallucinations in Large Vision-Language Models](https://doi.org/10.18653/v1/2025.acl-long.205)** | ACL | 2025 | — |
| **[Global Context or Local Detail? Adaptive Visual Grounding for Hallucination Mitigation](https://arxiv.org/abs/2604.24396)** | Findings of ACL | 2026 | [DOI](https://doi.org/10.18653/v1/2026.findings-acl.745) |
| **[From Training-Free to Adaptive: Empirical Insights into MLLMs' Understanding of Detection Information](https://arxiv.org/abs/2401.17981)** | IJCV | 2026 | [DOI](https://doi.org/10.1007/s11263-026-02877-1) |
| **[DualFocus: Integrating Macro and Micro Perspectives in Multi-modal Large Language Models](https://arxiv.org/abs/2402.14767)** | arXiv | 2024 | [Code](https://github.com/InternLM/InternLM-XComposer/blob/main/projects/DualFocus) |
| **[Joint Visual and Text Prompting for Improved Object-Centric Perception with Multimodal Large Language Models](https://arxiv.org/abs/2404.04514)** | arXiv | 2024 | [Code](https://github.com/jiangsongtao/VTprompt) |
| **[Hallucination Augmented Contrastive Learning for Multimodal Large Language Model](https://arxiv.org/abs/2312.06968)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.02553) |
| **[Beyond hallucinations: Enhancing lvlms through hallucination-aware direct preference optimization](https://arxiv.org/abs/2311.16839)** | arXiv | 2023 | — |
| **[Detecting and preventing hallucinations in large vision language models](https://arxiv.org/abs/2308.06394)** | AAAI | 2024 | [DOI](https://doi.org/10.1609/aaai.v38i16.29771) |
| **[RLAIF-V: Open-Source AI Feedback Leads to Super GPT-4V Trustworthiness](https://arxiv.org/abs/2405.17220)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.01861) · [Code](https://github.com/RLHF-V/RLAIF-V) |
| **[Aligning Large Multimodal Models with Factually Augmented RLHF](https://arxiv.org/abs/2309.14525)** | Findings of ACL | 2024 | [Code](https://llava-rlhf.github.io/) |
| **[RLHF-V: Towards Trustworthy MLLMs via Behavior Alignment from Fine-grained Correctional Human Feedback](https://arxiv.org/abs/2312.00849)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01310) · [Code](https://rlhf-v.github.io/) |
| **[FACT: Teaching MLLMs with Faithful, Concise and Transferable Rationales](https://arxiv.org/abs/2404.11129)** | ACM MM | 2024 | [DOI](https://doi.org/10.1145/3664647.3681552) |
| **[Cantor: Inspiring Multimodal Chain-of-Thought of MLLM](https://arxiv.org/abs/2404.16033)** | ACM MM | 2024 | [DOI](https://doi.org/10.1145/3664647.3681249) · [Code](https://ggg0919.github.io/cantor/) |
| **[Let There Be a Clock on the Beach: Reducing Object Hallucination in Image Captioning](https://arxiv.org/abs/2110.01705)** | WACV | 2022 | [DOI](https://doi.org/10.1109/wacv51458.2022.00253) |

### 7.2 Inference-Time Interventions

Act on the current image, partial response, and internal state: attention steering, contrastive decoding, token pruning, and adaptive intervention scheduling.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[HALC: Object Hallucination Reduction via Adaptive Focal-Contrast Decoding](https://arxiv.org/abs/2403.00425)** | ICML | 2024 | [Code](https://github.com/BillChan226/HALC) |
| **[Multi-Modal Hallucination Control by Visual Information Grounding](https://arxiv.org/abs/2403.14003)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01356) · [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Favero_Multi-Modal_Hallucination_Control_by_Visual_Information_Grounding_CVPR_2024_paper.html) |
| **[DiVE: Decoupling Intra-layer Visual Evidence for Mitigating Hallucinations in Large Vision-Language Models](https://doi.org/10.18653/v1/2026.acl-long.1742)** | ACL | 2026 | [Paper](https://aclanthology.org/2026.acl-long.1742/) |
| **[MaskCD: Mitigating LVLM Hallucinations by Image Head Masked Contrastive Decoding](https://arxiv.org/abs/2510.02790)** | Findings of EMNLP | 2025 | [DOI](https://doi.org/10.18653/v1/2025.findings-emnlp.1025) · [Code](https://github.com/Deng-Jingyuan/MaskCD) |
| **[Decoupling Contrastive Decoding: Robust Hallucination Mitigation in Multimodal Large Language Models](https://arxiv.org/abs/2504.08809)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-5559) |
| **[Mitigating Hallucinations in Large Vision-Language Models via Dual Contrastive Decoding](https://doi.org/10.1145/3743093.3770933)** | ACM MM | 2025 | — |
| **[AVCD: Mitigating Hallucinations in Audio-Visual Large Language Models through Contrastive Decoding](https://arxiv.org/abs/2505.20862)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-2121) · [Code](https://github.com/kaistmm/AVCD) |
| **[Activation Steering Decoding: Mitigating Hallucination in Large Vision-Language Models through Bidirectional Hidden State Intervention](https://doi.org/10.18653/v1/2025.acl-long.634)** | ACL | 2025 | [Paper](https://aclanthology.org/2025.acl-long.634/) |
| **[Correlation-Flip Visual Injection for Hallucination Mitigation in Large Vision-Language Models](https://doi.org/10.18653/v1/2026.emnlp-main.1161)** | EMNLP | 2026 | [Paper](https://aclanthology.org/2026.emnlp-main.1161/) |
| **[REVIS: Sparse Latent Steering to Mitigate Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2602.11824)** | ICML | 2026 | — |
| **[Adaptive Residual-Update Steering for Low-Overhead Hallucination Mitigation in Large Vision-Language Models](https://arxiv.org/abs/2511.10292)** | ICML | 2026 | — |
| **[Rethinking Visual Neglect: Steering via Context-Preference for MLLM Hallucination Mitigation](https://arxiv.org/abs/2605.27993)** | arXiv | 2026 | — |
| **[ClearSight: Visual Signal Enhancement for Object Hallucination Mitigation in Multimodal Large Language Models](https://arxiv.org/abs/2503.13107)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.01363) · [Code](https://github.com/ustc-hyin/ClearSight) |
| **[Revealing and Enhancing Core Visual Regions: Harnessing Internal Attention Dynamics for Hallucination Mitigation in LVLMs](https://arxiv.org/abs/2602.15556)** | Findings of ACL | 2026 | [DOI](https://doi.org/10.18653/v1/2026.findings-acl.748) |
| **[Finding the Correct Visual Evidence Without Forgetting: Mitigating Hallucination in LVLMs via Inter-Layer Visual Attention Discrepancy](https://arxiv.org/abs/2605.20965)** | ICML | 2026 | [Code](https://github.com/ytx-ML/ILVAD) |
| **[SeeMe: Mitigating Hallucinations in Large Vision-Language Models through Effective Visual Token Engineering](https://arxiv.org/abs/2607.04163)** | arXiv | 2026 | — |
| **[Understanding and Mitigating Hallucination in Large Vision-Language Models via Modular Attribution and Intervention](https://openreview.net/forum?id=Bjq4W7P2Us)** | ICLR | 2025 | — |
| **[TruthPrInt: Mitigating Large Vision-Language Models Object Hallucination via Latent Truthful-Guided Pre-Intervention](https://arxiv.org/abs/2503.10602)** | ICCV | 2025 | [DOI](https://doi.org/10.1109/iccv51701.2025.00692) · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Duan_TruthPrInt_Mitigating_Large_Vision-Language_Models_Object_Hallucination_Via_Latent_Truthful-Guided_ICCV_2025_paper.html) |
| **[V-ITI: Mitigating Hallucinations in Multimodal Large Language Models via Visual Inference-Time Intervention](https://arxiv.org/abs/2512.03542)** | arXiv | 2025 | — |
| **[Curing Semantic Drift: A Dynamic Approach to Grounding Generation in Large Vision-Language Models](https://arxiv.org/abs/2506.21509)** | arXiv | 2025 | — |
| **[ACT Now: Preempting LVLM Hallucinations via Adaptive Context Integration](https://arxiv.org/abs/2604.00983)** | arXiv | 2026 | — |
| **[Mitigating Visual Forgetting via Take-along Visual Conditioning for Multi-modal Long CoT Reasoning](https://arxiv.org/abs/2503.13360)** | ACL | 2025 | [DOI](https://doi.org/10.18653/v1/2025.acl-long.257) · [Code](https://sun-hailong.github.io/projects/TVC) |
| **[Investigating and Mitigating the Multimodal Hallucination Snowballing in Large Vision-Language Models](https://arxiv.org/abs/2407.00569)** | ACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.acl-long.648) · [Code](https://github.com/whongzhong/MMHalSnowball) |
| **[The Hidden Life of Tokens: Reducing Hallucination of Large Vision-Language Models Via Visual Information Steering](https://arxiv.org/abs/2502.03628)** | ICML | 2025 | — |
| **[Mitigating Hallucinations in Large Vision-Language Models via Causal Route Gating](https://arxiv.org/abs/2605.24024)** | ICML | 2026 | — |
| **[Mitigating Hallucinations in Vision-Language Models via Contextual Entropy Calibration](https://doi.org/10.1145/3805622.3810847)** | ICMR | 2026 | — |

### 7.3 Post-Hoc Correction

Repair an unsupported response after generation, distinguished mainly by the source of corrective evidence — verification tools, a trained critic, or model self-feedback.

![Response-oriented mitigation](assets/fig10-output-correction.png)

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Pelican: Correcting Hallucination in Vision-LLMs via Claim Decomposition and Program of Thought Verification](https://arxiv.org/abs/2407.02352)** | EMNLP | 2024 | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.470) · [Paper](https://aclanthology.org/2024.emnlp-main.470/) |
| **[Woodpecker: Hallucination Correction for Multimodal Large Language Models](https://arxiv.org/abs/2310.16045)** | SCIS | 2024 | [DOI](https://doi.org/10.1007/s11432-024-4251-x) · [Code](https://github.com/BradyFU/Woodpecker) |
| **[Analyzing and Mitigating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2310.00754)** | ICLR | 2024 | [Code](https://github.com/YiyangZhou/LURE) |
| **[Volcano: Mitigating Multimodal Hallucination through Self-Feedback Guided Revision](https://arxiv.org/abs/2311.07362)** | NAACL | 2024 | [DOI](https://doi.org/10.18653/v1/2024.naacl-long.23) · [Code](https://github.com/kaistAI/Volcano) |

### 7.4 Data-Centric Interventions

Change the supervision from which source preferences develop: text filtering, balanced instruction tuning, and disruption of spurious co-occurrence.

![Data-centric mitigation](assets/fig12-dataset-dehallucination.png)

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[MLLMs-Augmented Visual-Language Representation Learning](https://arxiv.org/abs/2311.18765)** | arXiv | 2023 | [Code](https://github.com/lyq312318224/MLLMs-Augmented) |
| **[Antidote: A Unified Framework for Mitigating LVLM Hallucinations in Counterfactual Presupposition and Object Perception](https://arxiv.org/abs/2504.20468)** | CVPR | 2025 | [DOI](https://doi.org/10.1109/cvpr52734.2025.01365) · [Code](https://github.com/Wu0409/Antidote) |
| **[Mitigating Hallucinations in Large Vision-Language Models via Entity-Centric Multimodal Preference Optimization](https://arxiv.org/abs/2506.04039)** | EMNLP | 2025 | [DOI](https://doi.org/10.18653/v1/2025.emnlp-main.982) |
| **[Mitigating object hallucinations via sentence-level early intervention](https://arxiv.org/abs/2507.12455)** | ICCV | 2025 | [DOI](https://doi.org/10.1109/ICCV51701.2025.00067) · [Code](https://github.com/pspdada/SENTINEL) |
| **[OViP: Online Vision-Language Preference Learning with Hallucination-Targeted Negatives](https://doi.org/10.18653/v1/2026.findings-emnlp.674)** | Findings of EMNLP | 2026 | — |
| **[CIEM: Contrastive Instruction Evaluation Method for Better Instruction Tuning](https://arxiv.org/abs/2309.02301)** | arXiv | 2023 | — |
| **[Mitigating Hallucination in Large Multi-Modal Models via Robust Instruction Tuning](https://arxiv.org/abs/2306.14565)** | ICLR | 2024 | [Code](https://fuxiaoliu.github.io/LRV/) |
| **[HalluciDoctor: Mitigating Hallucinatory Toxicity in Visual Instruction Data](https://arxiv.org/abs/2311.13614)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01230) · [Code](https://github.com/Yuqifan1117/HalluciDoctor) |
| **[Causal-HalBench: Uncovering LVLMs Object Hallucinations Through Causal Intervention](https://arxiv.org/abs/2511.10268)** | AAAI | 2026 | [DOI](https://doi.org/10.1609/aaai.v40i40.40712) · [Code](https://github.com/zhexu-ustc/Causal-HalBench) |
| **[AI models collapse when trained on recursively generated data](https://doi.org/10.1038/s41586-024-07566-y)** | Nature | 2024 | — |
| **[Multi-modal Synthetic Data Training and Model Collapse: Insights from VLMs and Diffusion Models](https://arxiv.org/abs/2505.08803)** | arXiv | 2025 | — |

### 7.5 Matching Interventions to Failure Stages

Why early decoding and revision methods target amplification and the endpoint while data and fusion methods address seeding, and what that implies for combining interventions.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[Mitigating Object Hallucinations in Large Vision-Language Models through Visual Contrastive Decoding](https://arxiv.org/abs/2311.16922)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01316) · [Code](https://github.com/lying2020/MLLM_VCD) |
| **[OPERA: Alleviating Hallucination in Multi-Modal Large Language Models via Over-Trust Penalty and Retrospection-Allocation](https://arxiv.org/abs/2311.17911)** | CVPR | 2024 | [DOI](https://doi.org/10.1109/cvpr52733.2024.01274) · [Code](https://github.com/shikiw/OPERA) |
| **[HallE-Control: Controlling Object Hallucination in Large Multimodal Models](https://arxiv.org/abs/2310.01779)** | arXiv | 2024 | [Code](https://github.com/bronyayang/HallE_Switch) |

### 7.6 Quantitative Performance and Inference Overhead

Reported gains are uneven across benchmarks and backbones; this subsection compares representative results and notes inference cost and risk to correct predictions.

| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
| **[MME: A Comprehensive Evaluation Benchmark for Multimodal Large Language Models](https://arxiv.org/abs/2306.13394)** | NeurIPS | 2025 | [DOI](https://doi.org/10.52202/085713-4899) · [Code](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models/tree/Evaluation) |

### 7.7 Master Comparison of Mitigation Methods

All 54 methods in the survey, described by intervention **position**, **mechanism**, and **scope**, and annotated with training requirements and external-tool use. Position follows the propagation stages: *seed → path → amplification → endpoint → loop*.

| **Method** | Year | Position | Mechanism | Scope | Training | Tools | Links |
| :-- | :--: | :--: | :-- | :--: | :--: | :--: | :-- |
| **[Text Shearing](https://arxiv.org/abs/2311.18765)** | 2024 | Seed | Data | Single | Yes | Yes | [Code](https://github.com/lyq312318224/MLLMs-Augmented) |
| **[CIT](https://arxiv.org/abs/2309.02301)** | 2023 | Seed | Data | Single | Yes | Yes | — |
| **[LRV-Instruction](https://arxiv.org/abs/2306.14565)** | 2024 | Seed | Data | Single | Yes | Yes | [Code](https://fuxiaoliu.github.io/LRV/) |
| **[HalluciDoctor](https://arxiv.org/abs/2311.13614)** | 2024 | Seed | Data | Single | Yes | Yes | [DOI](https://doi.org/10.1109/cvpr52733.2024.01230) · [Code](https://github.com/Yuqifan1117/HalluciDoctor) |
| **[HACL](https://arxiv.org/abs/2312.06968)** | 2024 | Seed | Pref./data | Single | Yes | No | [DOI](https://doi.org/10.1109/cvpr52733.2024.02553) |
| **[Fact-RLHF](https://arxiv.org/abs/2309.14525)** | 2024 | Seed | Pref./data | Single | Yes | No | [Code](https://llava-rlhf.github.io/) |
| **[RLHF-V](https://arxiv.org/abs/2312.00849)** | 2024 | Seed | Pref./data | Single | Yes | No | [DOI](https://doi.org/10.1109/cvpr52733.2024.01310) · [Code](https://rlhf-v.github.io/) |
| **[HA-DPO](https://arxiv.org/abs/2311.16839)** | 2025 | Seed | Pref./data | Single | Yes | No | — |
| **[FDPO](https://arxiv.org/abs/2308.06394)** | 2024 | Seed | Pref./data | Single | Yes | No | [DOI](https://doi.org/10.1609/aaai.v38i16.29771) |
| **[Fact](https://arxiv.org/abs/2404.11129)** | 2024 | Seed | Data | Chain | Yes | Yes | [DOI](https://doi.org/10.1145/3664647.3681552) |
| **[RLAIF-V](https://arxiv.org/abs/2405.17220)** | 2025 | Seed | Pref./data | Single | Yes | Yes | [DOI](https://doi.org/10.1109/cvpr52734.2025.01861) · [Code](https://github.com/RLHF-V/RLAIF-V) |
| **[V-DPO](https://arxiv.org/abs/2411.02712)** | 2024 | Seed | Pref./data | Single | Yes | Yes | [DOI](https://doi.org/10.18653/v1/2024.findings-emnlp.775) · [Code](https://github.com/YuxiXie/V-DPO) |
| **[Antidote](https://arxiv.org/abs/2504.20468)** | 2025 | Seed | Data | Single | Yes | Yes | [DOI](https://doi.org/10.1109/cvpr52734.2025.01365) · [Code](https://github.com/Wu0409/Antidote) |
| **[EMPO](https://arxiv.org/abs/2506.04039)** | 2025 | Seed | Pref./data | Single | Yes | Yes | [DOI](https://doi.org/10.18653/v1/2025.emnlp-main.982) |
| **[SENTINEL](https://arxiv.org/abs/2507.12455)** | 2025 | Seed | Pref./data | Chain | Yes | Yes | [DOI](https://doi.org/10.1109/ICCV51701.2025.00067) · [Code](https://github.com/pspdada/SENTINEL) |
| **[VCI, diagnostic](https://arxiv.org/abs/2511.10268)** | 2026 | Seed | Context | Probe | N/A | Yes | [DOI](https://doi.org/10.1609/aaai.v40i40.40712) · [Code](https://github.com/zhexu-ustc/Causal-HalBench) |
| **[CAS](https://arxiv.org/abs/2605.27993)** | 2026 | Seed | Residual/context | Single | No | No | — |
| **[COMM](https://arxiv.org/abs/2310.08825)** | 2024 | Path | Token | Single | Yes | No | — |
| **[MoF](https://arxiv.org/abs/2401.06209)** | 2024 | Path | Token | Single | Yes | No | [DOI](https://doi.org/10.1109/cvpr52733.2024.00914) · [Code](https://github.com/tsb0601/MMVP) |
| **[FTBI](https://arxiv.org/abs/2401.17981)** | 2026 | Path | Token/context | Single | Yes | Yes | [DOI](https://doi.org/10.1007/s11263-026-02877-1) |
| **[DualFocus](https://arxiv.org/abs/2402.14767)** | 2024 | Path | Context | Single | Yes | No | [Code](https://github.com/InternLM/InternLM-XComposer/blob/main/projects/DualFocus) |
| **[VTPrompt](https://arxiv.org/abs/2404.04514)** | 2024 | Path | Context | Single | No | Yes | [Code](https://github.com/jiangsongtao/VTprompt) |
| **[MAI](https://openreview.net/forum?id=Bjq4W7P2Us)** | 2025 | Path | Attention | Single | No | No | — |
| **[ClearSight](https://arxiv.org/abs/2503.13107)** | 2025 | Path | Attention | Single | No | No | [DOI](https://doi.org/10.1109/cvpr52734.2025.01363) · [Code](https://github.com/ustc-hyin/ClearSight) |
| **[RUDDER](https://arxiv.org/abs/2511.10292)** | 2026 | Path | Residual | Single | No | No | — |
| **[V-ITI](https://arxiv.org/abs/2512.03542)** | 2025 | Path | Residual | Single | Probe | No | — |
| **[REVIS](https://arxiv.org/abs/2602.11824)** | 2026 | Path | Residual | Single | No | No | — |
| **[ILVAD](https://arxiv.org/abs/2605.20965)** | 2026 | Path | Attention | Single | No | No | [Code](https://github.com/ytx-ML/ILVAD) |
| **[SeeMe](https://arxiv.org/abs/2607.04163)** | 2026 | Path | Token | Single | No | No | — |
| **[CausalLens](https://scholar.google.com/scholar?q=CausalLens:+Sensitivity-Guided+Multi-Head+Causal+Intervention+for+Hallucination+Mitigation+in+Large+Vision-Language+Models)** | 2026 | Path | Attention/residual | Single | No | No | [Code](https://github.com/jijy20/CausalLens) |
| **[OPERA](https://arxiv.org/abs/2311.17911)** | 2024 | Amp. | Logits/attention | Single | No | No | [DOI](https://doi.org/10.1109/cvpr52733.2024.01274) · [Code](https://github.com/shikiw/OPERA) |
| **[VCD](https://arxiv.org/abs/2311.16922)** | 2024 | Amp. | Logits | Single | No | No | [DOI](https://doi.org/10.1109/cvpr52733.2024.01316) · [Code](https://github.com/lying2020/MLLM_VCD) |
| **[Pensieve](https://arxiv.org/abs/2403.14401)** | 2024 | Amp. | Logits | Single | No | No | [Code](https://github.com/DingchenYang99/Pensieve) |
| **[HALC](https://arxiv.org/abs/2403.00425)** | 2024 | Amp. | Logits/beam search | Chain | No | Yes | [Code](https://github.com/BillChan226/HALC) |
| **[M3ID](https://arxiv.org/abs/2403.14003)** | 2024 | Amp. | Logits | Single | No | No | [DOI](https://doi.org/10.1109/cvpr52733.2024.01356) · [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Favero_Multi-Modal_Hallucination_Control_by_Visual_Information_Grounding_CVPR_2024_paper.html) |
| **[Decoupling CD (DCD)](https://arxiv.org/abs/2504.08809)** | 2025 | Amp. | Logits | Single | Yes | No | [DOI](https://doi.org/10.52202/085713-5559) |
| **[MaskCD](https://arxiv.org/abs/2510.02790)** | 2025 | Amp. | Logits/attention | Single | No | No | [DOI](https://doi.org/10.18653/v1/2025.findings-emnlp.1025) · [Code](https://github.com/Deng-Jingyuan/MaskCD) |
| **[AVCD](https://arxiv.org/abs/2505.20862)** | 2025 | Amp. | Logits | Single | No | No | [DOI](https://doi.org/10.52202/085713-2121) · [Code](https://github.com/kaistmm/AVCD) |
| **[TruthPrInt](https://arxiv.org/abs/2503.10602)** | 2025 | Amp. | Residual | Single | Probe | No | [DOI](https://doi.org/10.1109/iccv51701.2025.00692) · [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Duan_TruthPrInt_Mitigating_Large_Vision-Language_Models_Object_Hallucination_Via_Latent_Truthful-Guided_ICCV_2025_paper.html) |
| **[DLC](https://arxiv.org/abs/2506.21509)** | 2026 | Amp. | Logits | Single | No | Yes | — |
| **[ASD](https://doi.org/10.18653/v1/2025.acl-long.634)** | 2025 | Amp. | Residual/logits | Single | Probe | No | [Paper](https://aclanthology.org/2025.acl-long.634/) |
| **[DiVE](https://doi.org/10.18653/v1/2026.acl-long.1742)** | 2026 | Amp. | Logits/attention | Single | No | No | [Paper](https://aclanthology.org/2026.acl-long.1742/) |
| **[CFVI](https://doi.org/10.18653/v1/2026.emnlp-main.1161)** | 2026 | Amp. | Residual | Single | No | No | [Paper](https://aclanthology.org/2026.emnlp-main.1161/) |
| **[Woodpecker](https://arxiv.org/abs/2310.16045)** | 2024 | End. | Context | Chain | No | Yes | [DOI](https://doi.org/10.1007/s11432-024-4251-x) · [Code](https://github.com/BradyFU/Woodpecker) |
| **[LURE](https://arxiv.org/abs/2310.00754)** | 2024 | End. | Context | Chain | Yes | No | [Code](https://github.com/YiyangZhou/LURE) |
| **[Volcano](https://arxiv.org/abs/2311.07362)** | 2024 | End. | Context | Chain | Yes | No | [DOI](https://doi.org/10.18653/v1/2024.naacl-long.23) · [Code](https://github.com/kaistAI/Volcano) |
| **[Pelican](https://arxiv.org/abs/2407.02352)** | 2024 | End. | Context | Chain | No | Yes | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.470) · [Paper](https://aclanthology.org/2024.emnlp-main.470/) |
| **[HallE-Control](https://arxiv.org/abs/2310.01779)** | 2024 | Loop | Residual | Chain | Yes | No | [Code](https://github.com/bronyayang/HallE_Switch) |
| **[VIGC](https://arxiv.org/abs/2308.12714)** | 2024 | Loop | Context | Chain | Yes | No | [DOI](https://doi.org/10.1609/aaai.v38i6.28338) · [Code](https://opendatalab.github.io/VIGC/) |
| **[Cantor, cross-cutting](https://arxiv.org/abs/2404.16033)** | 2024 | Loop | Context | Chain | No | No | [DOI](https://doi.org/10.1145/3664647.3681249) · [Code](https://ggg0919.github.io/cantor/) |
| **[EFUF](https://arxiv.org/abs/2402.09801)** | 2024 | Loop | Pref./data | Chain | Yes | Yes | [DOI](https://doi.org/10.18653/v1/2024.emnlp-main.67) |
| **[RVD](https://arxiv.org/abs/2407.00569)** | 2024 | Loop | Logits/context | Chain | No | No | [DOI](https://doi.org/10.18653/v1/2024.acl-long.648) · [Code](https://github.com/whongzhong/MMHalSnowball) |
| **[TVC](https://arxiv.org/abs/2503.13360)** | 2025 | Loop | Token/context | Chain | Yes | No | [DOI](https://doi.org/10.18653/v1/2025.acl-long.257) · [Code](https://sun-hailong.github.io/projects/TVC) |
| **[ACT](https://arxiv.org/abs/2604.00983)** | 2026 | Loop | Attention/context | Chain | No | No | — |

### 7.8 Quantitative Comparison

Reported numbers on a shared LLaVA-1.5-7B setting, where *a → b* denotes the value before and after the intervention. POPE and MME are reported as higher-is-better; CHAIR and AMBER-CHAIR as lower-is-better.

| Method | Year | Backbone | POPE | CHAIR_S | CHAIR_I | AMBER CHAIR | MME |
| :-- | :--: | :-- | :--: | :--: | :--: | :--: | :-- |
| **[Vanilla](https://arxiv.org/abs/2510.02790)** | — | LLaVA-1.5-7B | 77.10 | 50.20 | 15.40 | 9.2 | 535.00 (Hallucination subset) |
| **[HA-DPO](https://arxiv.org/abs/2311.16839)** | 2025 | LLaVA-1.5-7B | 81.75→82.54 | — | — | — | 1510.74→1502.58 (Perception) |
| **[SENTINEL](https://arxiv.org/abs/2507.12455)** | 2025 | LLaVA-1.5-7B | — | — | — | 8.4→2.9 | — |
| **[CAS](https://arxiv.org/abs/2605.27993)** | 2026 | LLaVA-1.5-7B | 81.98→83.16 | 57.6→35.8 | 17.79→12.21 | 7.7→4.4 | — |
| **[RUDDER-Beta](https://arxiv.org/abs/2511.10292)** | 2026 | LLaVA-1.5-7B | 84.91→86.03 (Mean F1) | 48.6→39.5 | 13.6→10.5 | — | 1745.87→1724.17 (Full total) |
| **[REVIS](https://arxiv.org/abs/2602.11824)** | 2026 | LLaVA-1.5-7B | 82.32→83.51 | 54.00→30.00 | 15.78→14.16 | — | 1754.33→1787.27 (Full total) |
| **[SeeMe](https://arxiv.org/abs/2607.04163)** | 2026 | LLaVA-1.5-7B | 86.10→86.73 (Mean F1) | — | — | — | 1785.85→1829.49 (Full total) |
| **[VCD](https://arxiv.org/abs/2311.16922)** | 2024 | LLaVA-1.5-7B | 77.57→81.33 | — | — | — | 1279.19→1363.96 (Perception) |
| **[OPERA](https://arxiv.org/abs/2311.17911)** | 2024 | LLaVA-1.5-7B | 84.9→85.4 (Mean F1) | 48.8→44.6 | 13.9→12.8 | — | 1504.3→1515.4 (Scope unspecified) |
| **[MaskCD](https://arxiv.org/abs/2510.02790)** | 2025 | LLaVA-1.5-7B | 77.10→81.12 | 50.20→40.6 | 15.40→10.8 | 9.2→8.7 | 535.00→646.66 (Hallucination subset) |
| **[DLC](https://arxiv.org/abs/2506.21509)** | 2026 | LLaVA-1.5-7B | 77.83→79.68 | 52.3→38.4 | 16.4→10.8 | — | — |
| **[TruthPrInt](https://arxiv.org/abs/2503.10602)** | 2025 | LLaVA-1.5-7B | — | 19.60→10.33 | 6.07→3.87 | — | — |
| **[Woodpecker](https://arxiv.org/abs/2310.16045)** | 2024 | LLaVA (original) | 76.05→80.00 (Resampled adv. F1) | — | — | — | 421.67→565.00 (Hallucination subset) |
| **[LURE](https://arxiv.org/abs/2310.00754)** | 2024 | LLaVA-13B (original) | — | 54.0→27.1 | 11.3→6.4 | — | — |
| **[Volcano](https://arxiv.org/abs/2311.07362)** | 2024 | LLaVA-1.5-7B | 84.2→85.7 | — | — | — | — |
| **[HallE-Control](https://arxiv.org/abs/2310.01779)** | 2024 | LLaVA-7B (224 px) | — | 81.00→76.00 | 24.88→20.90 | — | — |
| **[ACT](https://arxiv.org/abs/2604.00983)** | 2026 | LLaVA-1.5-7B | 85.2→88.0 (Accuracy) | 51.4→33.0 | 15.2→9.3 | 7.5→5.1 | 638.3→668.3 (Hallucination subset) |

---

## 8. Challenges and Future Directions

Tracing hallucination from prior seeding to long-range cascading exposes gaps that persist across probes, interventions, and benchmarks. The survey identifies six research directions; each is summarized below with what would count as progress.

### 8.1 Formalizing propagation and amplification dynamics

Visual dilution, semantic drift, and multi-turn snowballing are documented mainly through qualitative cases or position-averaged trends. The field needs a quantitative state-transition account of how often later tokens or turns amplify, repeat, ignore, or self-correct an earlier unsupported claim, and how that interacts with calibrated uncertainty and selective abstention.

### 8.2 Probe-guided, link-aware adaptive intervention

Identical surface errors can stem from weak visual signals, distracting tokens, or miscalibrated source preferences, so static single-step interventions waste computation. Closed-loop scheduling needs lightweight online probes that report false-alarm rates, cross-task calibration, and wall-clock latency against fixed baselines.

### 8.3 Cross-architecture and omni-modal generalization

Most mechanistic probes and latent steering methods are tuned on projector-based image–text LVLMs, and their effective layers, thresholds, and steering signs transfer poorly. Dynamic resolution, early-fusion tokenizers, long-context video, and unified audio–visual streams all threaten interventions tied to fixed visual-token boundaries.

### 8.4 Governing synthetic data feedback loops

Data-centric mitigation leans on synthetic captions, detector cross-checks, and model-generated preference pairs. Subtle attribute, relation, and false-premise errors bypass automated verifiers and re-enter post-training as authoritative targets, risking homogenization and erosion on rare visual concepts.

### 8.5 Standardized process-level and contamination-resistant evaluation

Benchmarks remain skewed toward endpoint scoring, so it is hard to tell whether a method prevented an error, suppressed its expression, or simply produced shorter outputs. Decoding-policy sensitivity, label noise, compositional judge bias, and both unimodal and cross-modal contamination compound the problem.

### 8.6 Propagation-resilient deployment in agentic and high-stakes workflows

In autonomous multimodal agents, an early perceptual error can trigger a faulty tool call and form a closed failure loop that text revision cannot undo. Safe deployment needs verifiable visual checkpoints before irreversible actions, auditable provenance, and risk-calibrated refusal.

---

## 9. Resources and Ecosystem

### 9.1 Datasets and Benchmark Suites

Every benchmark in [6.5](#65-benchmark-observability-index) that ships a public artifact is listed there with a code link. The machine-readable version of that table is available in [data/benchmarks.csv](data/benchmarks.csv).

### 9.2 Toolkits and Companion Lists

| Resource | What it provides |
| :-- | :-- |
| **[Awesome-MLLM-Hallucination](https://github.com/showlab/Awesome-MLLM-Hallucination)** | ShowLab's continuously updated collection of hallucination benchmarks, papers, and resources for multimodal LLMs — a useful complement when a paper is missing here. |
| **[VLMEvalKit](https://github.com/open-compass/VLMEvalKit)** | Open-source evaluation toolkit covering most of the L1 benchmarks in Part 6 on a unified interface. |
| **[lmms-eval](https://github.com/EvolvingLMMs-Lab/lmms-eval)** | Consistent, reproducible evaluation harness for large multimodal models. |

### 9.3 Machine-Readable Data

| File | Contents |
| :-- | :-- |
| [data/papers.csv](data/papers.csv) | All 169 cited papers with venue, year, arXiv, DOI, code, and the part/subsection in which the survey cites them |
| [data/benchmarks.csv](data/benchmarks.csv) | The 29 benchmarks with observability level, modality, examination target, year, and code link |
| [data/mitigation_matrix.csv](data/mitigation_matrix.csv) | The 54 mitigation methods with position, mechanism, scope, training requirement, and external-tool use |
| [data/performance.csv](data/performance.csv) | The quantitative comparison table |
| [bib/references.bib](bib/references.bib) | The complete BibTeX bibliography of the survey |

### 9.4 Repository Layout

~~~
Propagation-Aware-LVLM-Hallucination/
├── README.md                  # this list
├── CONTRIBUTING.md            # how to add a paper
├── CITATION.cff               # machine-readable citation
├── LICENSE
├── assets/                    # figures from the survey
├── bib/references.bib         # full bibliography
├── data/                      # machine-readable tables (CSV/JSON)
│   ├── papers.csv
│   ├── benchmarks.csv
│   ├── mitigation_matrix.csv
│   ├── performance.csv
│   └── related_surveys.csv
└── .github/                   # issue/PR templates, link-check workflow
~~~

---

## 10. Related Surveys

Fifteen surveys cover adjacent scopes. The table records the taxonomy each one uses and what it compares, which is exactly the gap this survey fills: none of them traces a claim across seeding, representation failure, decoding amplification, and long-range cascading while also organizing benchmarks by observability and interventions by position.

| Type | Survey | Year | Scope and modality | Taxonomy and causes | Evaluation and detection |
| :-- | :-- | :--: | :-- | :-- | :-- |
| **Hallucination-focused surveys** | | | | | |
| General | **[Liu et al.](https://arxiv.org/abs/2402.00253)** | 2024 | Image-to-text LVLMs | Reviews object, attribute, and relation errors; traces causes to data, vision encoding, alignment, and the LLM. | Distinguishes discriminative and generative benchmarks and reviews evaluation pipelines. |
| General | **[Bai et al.](https://arxiv.org/abs/2404.18930)** | 2024 | Image-to-text LVLMs | Organizes causes and corresponding mitigations by data, model, training, and inference. | Compares metrics and benchmarks for discriminative and generative tasks. |
| General | **[Zhang et al.](https://doi.org/10.11959/j.issn.2096-0271.bdr25258)** | 2026 | Image--text LVLMs | Reviews object, attribute, and relation errors and discusses data bias, weak alignment, and unstable attention. | Reviews detection and evaluation by task and semantic error type. |
| Evaluation | **[Chen et al.](https://arxiv.org/abs/2507.19024)** | 2026 | Image-to-text and text-to-image models | Distinguishes input faithfulness from factuality and compares error granularity across generation directions. | Compares benchmark construction, metrics, and instance-level detection, including black-box and white-box methods. |
| Mechanisms | **[Ho et al.](https://arxiv.org/abs/2510.00034)** | 2026 | LLMs, LVLMs, and text-to-image models | Defines hallucination at the model, observer, world, and input levels and traces causes across the model lifecycle. | Examines how evaluation and feedback can contribute to hallucination. |
| Cross-modal | **[Sahoo et al.](https://arxiv.org/abs/2405.09589)** | 2024 | Text, image, video, and audio foundation models | Compares definitions and manifestations of hallucination across four modalities. | Reviews representative detection and evaluation methods by modality. |
| Video | **[Huang et al.](https://arxiv.org/abs/2604.12944)** | 2026 | Video LLMs and audio--visual inputs | Distinguishes dynamic distortion from content fabrication, including temporal errors and audio--visual conflict. | Groups video benchmarks and metrics by failure type. |
| Medical | **[Zhu et al.](https://doi.org/10.18653/v1/2025.findings-acl.350)** | 2025 | Medical LLMs and LVLMs | Unifies medical hallucination definitions and discusses clinical knowledge and cross-modal alignment failures. | Reviews detection, metrics, and benchmarks for medical visual question answering and imaging reports. |
| Medical | **[Peng et al.](https://doi.org/10.19734/j.issn.1001-3695.2026.05.0146)** | 2026 | Medical LVLMs | Distinguishes visual fact and cross-modal reasoning inconsistencies and traces them to encoding, alignment, and inference. | Reviews evaluation approaches for medical LVLM hallucination. |
| **Related surveys with coverage of hallucination** | | | | | |
| Alignment | **[Shu et al.](https://arxiv.org/abs/2501.01346)** | 2025 | Image--text LVLMs | Relates object hallucination to cross-modal misalignment at the data, model, and inference levels. | Compares alignment methods on benchmarks that include hallucination tests. |
| Reasoning | **[Zhou et al.](https://arxiv.org/abs/2509.25373)** | 2025 | Vision--language reasoning | Links reasoning failures to weak perception and coarse alignment and reviews visual evidence retrieval during reasoning. | Reviews reasoning benchmarks, including tests of hallucination in video understanding. |
| Benchmarks | **[Li et al.](https://arxiv.org/abs/2501.02189)** | 2025 | General vision--language models | Discusses object hallucination as a challenge for visual grounding. | Reviews hallucination measures and benchmarks such as CHAIR, POPE, HallusionBench, and AMBER. |
| Audio evaluation | **[Yang et al.](https://arxiv.org/abs/2505.15957)** | 2025 | Large audio--language models | Discusses auditory and textual hallucinations, including absent sound sources or events. | Compares discriminative and generative tests for audio object hallucination. |
| Audio reliability | **[Luo et al.](https://arxiv.org/abs/2605.20266)** | 2026 | Large audio--language models | Discusses hallucination as a failure to ground a response in acoustic evidence. | Reviews representative tests of hallucination in audio-conditioned responses. |
| Language generation | **[Ji et al.](https://arxiv.org/abs/2202.03629)** | 2023 | Text generation, including image captioning | Reviews unsupported object mentions and their causes in vision--language generation. | Reviews CHAIR and other ways to measure object hallucination in captions. |
| **Propagation-aware** | **Ours (this survey)** | 2026 | Image–text LVLMs, with video and audio–visual extensions | Traces a claim across four stages: prior seeding, representation failure, decoding amplification, and long-range cascading. | Compares benchmark observability (L1/L2/L3), classifies interventions by position, mechanism, and scope, and reports quantitative trade-offs and inference overhead. |

Ten further references in the bibliography are cited only as methodological analogies (multi-view clustering, biomedical link prediction) or related applications in the survey's positioning discussion. They fall outside the scope of this list and are retained only in [bib/references.bib](bib/references.bib).

---

## Contributing

Contributions are welcome — new papers, missing code links, corrected venues, and better descriptions of existing entries. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first; in short:

1. Open an [issue](.github/ISSUE_TEMPLATE/add-paper.yml) using the *Add a paper* template, or send a pull request that edits the relevant table.
2. Keep the row format: | **Paper** | Venue | Year | Links |, with the title linked to its arXiv abstract page when one exists.
3. Say which part and subsection the paper belongs to, and why it belongs there rather than in a neighbouring one.
4. Only add work that is peer-reviewed or a public preprint, and verify every link resolves.

The list is a curated companion to a survey rather than an exhaustive bibliography, so relevance to propagation, diagnosis, evaluation, or mitigation is required.

## Citation

If this repository or the survey is useful in your work, please cite:

~~~bibtex
@article{guo2026hallucination,
  title   = {Hallucination in Large Vision-Language Models: A Propagation-Aware Survey},
  author  = {Guo, Yinghao and Lan, Wei and Chen, Wenyi and Chen, Qingfeng and Zhang, Shichao and Pan, Shirui and Zhou, Huiyu and Pan, Yi},
  journal = {ACM Computing Surveys (under review)},
  year    = {2026},
  note    = {Companion repository: https://github.com/lanbiolab/Propagation-Aware-LVLM-Hallucination}
}
~~~

A machine-readable record is available in [CITATION.cff](CITATION.cff).

## Acknowledgements

This repository indexes work by the many authors of the cited papers. The survey was supported by the National Natural Science Foundation of China (U24A20256), the Natural Science Foundation of Guangxi (2024GXNSFFA010006), the Guangxi Bagui Youth Talent Program, the Project of Guangxi Key Laboratory of Eye Health (GXYJK-202407), and the Project of Guangxi Health Commission Eye and Related Diseases Artificial Intelligence Screen Technology Key Laboratory (GXYAI-202402).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=lanbiolab/Propagation-Aware-LVLM-Hallucination&type=Date)](https://star-history.com/#lanbiolab/Propagation-Aware-LVLM-Hallucination&Date)

## License

Released under the [MIT License](LICENSE). The papers and benchmarks listed here remain under their own licenses; the figures in [assets/](assets/) are from the survey by the authors and are covered by this repository's license.

---

<div align="center">

**If this list saves you time, please consider giving it a star — it helps other researchers find the survey.**

</div>
