# Contributing to Propagation-Aware-LVLM-Hallucination

Thanks for helping keep this list complete, accurate, and useful! This guide explains
which kind of work belongs in which section, the exact table row format, the rules for
entries, and the pull request workflow.

- [About this list](#about-this-list)
- [Ways to contribute](#ways-to-contribute)
- [Where does my entry belong?](#where-does-my-entry-belong)
- [Required table row format](#required-table-row-format)
- [Rules for entries](#rules-for-entries)
- [Adding a benchmark](#adding-a-benchmark)
- [Adding a code repository or dataset](#adding-a-code-repository-or-dataset)
- [Workflow: fork, branch, edit, pull request](#workflow-fork-branch-edit-pull-request)
- [Pull request checklist](#pull-request-checklist)
- [Reporting problems](#reporting-problems)
- [License and citation](#license-and-citation)

## About this list

Every paper is one row of a Markdown table:

```text
| **[Title](link)** | Venue | Year | Links |
```

This list accompanies the survey [Hallucination in Large Vision-Language Models: A Propagation-Aware Survey](https://github.com/YOUR_GITHUB_USERNAME/Propagation-Aware-LVLM-Hallucination); the README is regenerated from the survey, so edits that add papers must follow the row format above.

The list follows the survey's propagation-aware taxonomy, from foundations and diagnostic
probes, through the sources of hallucination and its propagation dynamics, to benchmarks,
mitigation strategies, and open challenges. The README is curated: every entry should make
the propagation story easier to see, not just grow the bibliography.

## Ways to contribute

1. **Suggest a paper** - open an *Add a paper* issue or send a pull request that adds a row.
2. **Add or correct a benchmark** - update the paper row in 6.1-6.3 and the benchmark entry
   in the 6.5 observability index (see [Adding a benchmark](#adding-a-benchmark)).
3. **Add a toolkit, dataset, or companion list** - update the Part 9 resource tables.
4. **Fix metadata** - wrong venue, year, title, or a dead link. Small fixes are very welcome.
5. **Improve the text** - typos, broken anchors, unclear wording (keep the structure stable).

If you are unsure where an entry belongs, open an issue and describe the work first;
maintainers will point you to the right bucket.

## Where does my entry belong?

Pick exactly one primary bucket: the one that describes the work's **main contribution**,
not every section it mentions. Benchmark papers belong in Part 6, and resources belong in
Part 9 - not in the conceptual parts.

| Section | What belongs there |
| --- | --- |
| **1.1 Architectures and the Generation Pipeline** | Work that describes LVLM/VLM architectures (visual encoder, projector, LLM) or the generation pipeline in a way that matters for hallucination; architectural comparisons and ablations. |
| **1.2 What Counts as Hallucination** | Definitions, taxonomies, and conceptual work on what should count as a hallucination, including related surveys and position papers. |
| **1.3 From Static Error to Dynamic Failure** | Work that reframes hallucination as a dynamic failure that develops during generation instead of a static property of the final output; trajectory and error-accumulation analyses. |
| **1.4 Scope, Stages, and Terminology** | Terminology clarifications and scope/boundary discussions, e.g. disentangling hallucination from faithfulness, factuality, and visual neglect. |
| **2.1 Input and Token Probes** | Probes that perturb pixels, patches, or input tokens to test whether the model actually uses visual evidence; input-side ablations and visual contrastive probing. |
| **2.2 Layer Probes and the Attention Lens** | Hidden-state and layer-wise probing, attention-visualization lenses, and representation analysis inside the LVLM stack. |
| **2.3 Decoding-Step Probes and Drift Localization** | Token-by-token or step-by-step analysis of logits, entropy, and confidence during decoding; methods that localize where generation starts to drift. |
| **2.4 Behavioral and Counterfactual Probes** | Behavioral tests such as counterfactual images, question rephrasing, and causal interventions that expose hallucinations through model behavior. |
| **3.1 Language Priors and Instruction Bias** | Work tracing hallucination to language priors, prompt or instruction bias, question wording, yes-bias, and common-sense priors. |
| **3.2 Knowledge Conflicts** | Conflicts between visual evidence and parametric or contextual knowledge; knowledge-conflict analyses and benchmarks. |
| **3.3 Data Bias and Co-occurrence** | Training-data statistics: co-occurrence bias, annotation and descriptive bias, long-tail distributions, and synthetic-data effects. |
| **3.4 Beyond the Visual-Neglect Hypothesis** | Work that tests, qualifies, or rejects the visual-neglect explanation; alternative accounts such as the embedding gap or language-prior dominance. |
| **4.1 Signal Attenuation Along the Pathway** | Evidence that the visual signal weakens across layers, the projector, or long contexts; attention sinks and visual-information decay. |
| **4.2 Noise and Redundant Visual Tokens** | Redundant, noisy, or misaligned visual tokens; effects of token pruning and compression on hallucination; positional mismatch. |
| **4.3 Decoding-Time Drift and Amplification** | Error accumulation across decoding steps, exposure bias, snowballing, and uncertainty or entropy signatures at decoding time. |
| **4.4 Special Decoding Phenomena** | Unusual decoding behaviors: repetition, object looping, modality laziness, prompt-format sensitivity, and decoding-strategy effects. |
| **5.1 Visual Forgetting in Reasoning Chains** | Long chain-of-thought or multi-step reasoning where visual evidence drops out; visual-forgetting analyses. |
| **5.2 Snowballing in Multi-Turn Dialogue** | Multi-turn conversation hallucination, where errors compound across turns or contaminate the context. |
| **5.3 Temporal Hallucination in Video** | Video LVLMs: temporal inconsistency, event and frame hallucination, and degradation on long videos. |
| **5.4 Cross-Modal Conflicts** | Audio-visual or text-image conflicts, cross-modal disagreement, and failures of cross-modal fusion. |
| **6.1 Discriminative and Free-Form Endpoint Benchmarks (L1)** | Benchmark papers that score final answers, whether yes/no discriminative or free-form generation. |
| **6.2 Process-Level Evaluation (L2)** | Benchmark papers that evaluate intermediate reasoning or generation steps: chain-of-thought faithfulness, step-level scoring, process-reward approaches. |
| **6.3 Fine-Grained Localization (L3)** | Benchmark papers that localize a hallucination to a span, object, region, frame, or time boundary. |
| **6.4 Metric Reliability, Judges, and Contamination** | Studies of metric validity, judge bias, contamination, human agreement, and reproducibility of hallucination metrics. |
| **7.1 Training-Stage Interventions** | Data augmentation, preference learning/RLHF, contrastive and DPO-style training, architectural changes, and alignment during training. |
| **7.2 Inference-Time Interventions** | Decoding-time interventions: contrastive decoding, attention reweighting, token pruning, prompt engineering, self-consistency. |
| **7.3 Post-Hoc Correction** | Correction after generation: rewriting, verification, tool grounding, and external-retrieval correction. |
| **7.4 Data-Centric Interventions** | Dataset construction, annotation quality, synthetic data, de-biasing of data pipelines, and data filtering. |
| **7.5 Matching Interventions to Failure Stages** | Work that positions or compares interventions against failure stages; frameworks that map causes to fixes. |
| **7.6 Quantitative Performance and Inference Overhead** | Measurement studies of accuracy/cost trade-offs and latency or memory overhead of mitigation methods. |
| **8. Challenges and Future Directions** | Narrative section with six open research directions; there are no paper tables here. Propose a new direction in an issue, or file the underlying paper under the part it actually analyzes (1.2, 1.3, 4.x, 5.x, or 7.5). |
| **9. Resources and Ecosystem** | Datasets, benchmark suites, toolkits, and companion lists (not papers). |
| **10. Related Surveys** | Surveys with adjacent scope. The table records each survey's taxonomy and what it compares, so a new survey should add a row there rather than one of the paper tables. |

A few tables are curated by the maintainers and are **not** normal paper lists: *Start Here:
Landmark Papers* qualifies its entries with a "Why it matters" column, and the comparison
tables (2.5, 6.5, 7.7, 7.8, 10) have their own headers. Suggest changes to those through an
issue instead of a pull request.

## Required table row format

Most paper lists in `README.md` use four columns (see the note on curated tables below). The header row is:

```markdown
| **Paper** | **Venue** | **Year** | **Links** |
| :-- | :--: | :--: | :-- |
```

and the POPE entry in the README looks like this:

```markdown
| **[Evaluating Object Hallucination in Large Vision-Language Models](https://arxiv.org/abs/2305.10355)** | EMNLP | 2023 | [DOI](https://doi.org/10.18653/v1/2023.emnlp-main.20) · [Code](https://github.com/RUCAIBox/POPE) |
```

Rules for each cell:

1. **Paper** - a bold Markdown link to the paper's main landing page, the arXiv abstract page
   when one exists and otherwise the DOI or publisher page: `**[Title](https://...)**`. Use
   the exact published title in title case; do not invent, expand, or reword acronyms.
2. **Venue** - a short venue tag **without** the year: `EMNLP`, `NeurIPS`, `CVPR`, `ACL`,
   `Findings of ACL`, `TPAMI`, or `arXiv` for preprint-only work.
3. **Year** - a four-digit year.
4. **Links** - secondary links only, joined by " · " (space, middle dot, space), each
   written as `[arXiv](...)`, `[DOI](https://doi.org/...)`, `[Paper](...)`, `[Code](...)`,
   or `[Project](...)`. If there is no secondary link, write `—`.

Keep each row on a single line, do not add a trailing pipe inside a cell, and escape any
`|` that appears in a title as `\|`.

## Rules for entries

- **Relevant scope.** The work must be about hallucination in large vision-language models
  (LVLMs/VLMs): diagnosis, analysis, propagation, evaluation, or mitigation. Papers about
  text-only LLM hallucination, image-generation hallucination, or general visual recognition
  without an LVLM connection do not belong here.
- **Published or public preprint.** Peer-reviewed papers and arXiv preprints are welcome;
  unpublished drafts, blog posts, and marketing material are not. Dataset or code entries
  must be publicly accessible.
- **Working link.** Verify that the primary link resolves in a private browser window.
  Broken links are caught by the weekly link-check workflow, but please check before opening
  a PR.
- **Venue and year are mandatory.** If a paper is preprint-only, use `arXiv` as the venue.
- **No duplicates.** Search the README for the exact title and the arXiv ID before adding a
  row. A benchmark paper may already appear in the 6.1-6.3 tables even if its benchmark is
  not yet in the 6.5 index.
- **One row per work.** Do not split one paper across several sections; mention
  cross-references in the linked issue instead.
- **No reformatting.** Keep the section's existing ordering, column widths, and row style;
  do not reorder unrelated rows or rewrite entries nobody asked about.
- **Optional one-line description.** Where a table has a description cell (for example
  "Why it matters" or "What it examines"), keep it to one sentence in the style of the
  neighbouring rows.

## Adding a benchmark

A benchmark appears twice in the list:

1. **As a paper row** in 6.1 (L1, endpoint), 6.2 (L2, process), or 6.3 (L3, localization),
   using the normal four-column format.
2. **As a benchmark row** in 6.5, *Benchmark Observability Index*, which also has a
   machine-readable copy in [data/benchmarks.csv](data/benchmarks.csv).

The 6.5 table uses this layout:

```markdown
| **Benchmark** | Year | Level | Modality | What it examines | Links |
| :-- | :--: | :--: | :--: | :-- | :-- |
| **[POPE](https://doi.org/10.18653/v1/2023.emnlp-main.20)** | 2023 | L1 | Image | Object existence; random, popular, and adversarial negatives | [Code](https://github.com/shiyixu45/POPE_v2) |
```

- **Level** is `L1` (endpoint observation), `L2` (process observation), or `L3`
  (fine-grained localization).
- **Modality** is `Image`, `Video`, or `Audio-Visual`.
- **What it examines** is a short phrase naming the examination target, not a sentence.
- **Links** follows the same secondary-link rule as paper rows; benchmark repositories go
  under `[Code](...)`.

When you add a benchmark, update the 6.5 row and `data/benchmarks.csv` in the same pull
request so the README and the machine-readable table stay in sync.

## Adding a code repository or dataset

- **Toolkits and companion lists** are added to the 9.2 table, which uses its own two-column
  format (`| Resource | What it provides |`). Name the resource, link it in bold, and
  describe in one sentence what a reader gets from it.
- **Datasets and benchmark suites** that ship a public artifact are covered by the 6.5
  index, with a `[Code](...)` link; update 6.5 and `data/benchmarks.csv`.
- Add only resources that other researchers can actually use (public code, released
  datasets, evaluation suites), and mention the associated paper in the Links cell if there
  is one.

## Workflow: fork, branch, edit, pull request

1. **Fork** the repository and clone your fork:

   ```bash
   git clone https://github.com/YOUR_GITHUB_USERNAME/Propagation-Aware-LVLM-Hallucination.git
   cd Propagation-Aware-LVLM-Hallucination
   ```

2. **Create a branch** with a short, descriptive name:

   ```bash
   git checkout -b add-pope-benchmark
   ```

3. **Edit `README.md`** only: add your row to the correct subsection using the format
   above. If your entry changes a machine-readable table, update the matching CSV under
   `data/` (for benchmarks, `data/benchmarks.csv`) as well.

4. **Check your work**: the row renders as a table row, every link resolves, and no other
   file is modified by accident:

   ```bash
   git status
   git diff
   ```

5. **Commit and push**:

   ```bash
   git add README.md data/benchmarks.csv
   git commit -m "Add POPE benchmark (EMNLP 2023)"
   git push origin add-pope-benchmark
   ```

6. **Open a pull request** against `main`, fill in the pull request template, and link the
   issue it resolves. One pull request should address one topic.

Maintainers review for scope, format, and link validity, and may ask you to split a large
change into smaller ones. The weekly link-check workflow reports broken links as issues, so
link fixes are always welcome as standalone pull requests.

## Pull request checklist

- [ ] The entry is in the correct section (see the taxonomy table above).
- [ ] The row matches `| **[Title](link)** | Venue | Year | Links |` exactly.
- [ ] The exact published title is used, with no invented expansions.
- [ ] The venue is a short tag without a year, and the year is four digits.
- [ ] The primary link resolves, and secondary links are valid.
- [ ] The work is not already listed (title and arXiv ID checked).
- [ ] For benchmarks: added to 6.1-6.3 as a paper row **and** to the 6.5 index, plus
      `data/benchmarks.csv`.
- [ ] No unrelated edits, reordering, or reformatting.
- [ ] The pull request description explains the change and links related issues.

## Reporting problems

- **Wrong or dead entry?** Open a pull request with the corrected row, or an issue if you
  are not comfortable editing the table.
- **Paper we missed?** Use the *Add a paper* issue template; it asks for the title, URL,
  venue, year, suggested section, and why the work belongs.
- **Link rot?** The link-check workflow opens a `link-check` issue when links break; comment
  there or open a fix pull request.
- **Taxonomy disagreement?** Open an issue describing where you think the entry belongs and
  why; classification is a discussion, not a vote.

## License and citation

By contributing you agree that your contributions are licensed under the
[MIT License](LICENSE). If you use the list or the survey in your work, please cite the
survey using the metadata in [CITATION.cff](CITATION.cff).
