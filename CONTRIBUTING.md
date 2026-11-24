# Contributing to Propagation-Aware LVLM Hallucination

Thanks for helping keep this list accurate and useful! This guide explains where an
entry belongs, the exact table row formats, the entry rules, and the pull request flow.

Repository: <https://github.com/lanbiolab/Propagation-Aware-LVLM-Hallucination>

## Where does an entry belong?

The list follows the survey's four-stage propagation framework. Pick the part where the
work is *about*, not merely where it is mentioned.

| Part | What belongs there |
| :-- | :-- |
| **1. Foundations** | Architecture and pipeline papers, definitions of hallucination, arguments for dynamic rather than static failure analysis |
| **2. Diagnostic Probes** | Input/token probes, layer and attention-lens probes, decoding-step probes, behavioural and counterfactual probes |
| **3. Sources** | Language priors and instruction bias, knowledge conflicts, data bias and co-occurrence, evidence against the pure visual-neglect hypothesis |
| **4. Propagation Dynamics** | Signal attenuation, redundant visual tokens, decoding-time drift and amplification, named decoding phenomena |
| **5. Long-Form Propagation** | Visual forgetting in reasoning chains, snowballing in dialogue, temporal video hallucination, cross-modal conflict |
| **6. Benchmarks & Metrics** | New benchmarks go to **6.1** (with a row in the observability index), metric and judge analyses go to **6.2** |
| **7. Mitigation** | New methods go to the **master table** (7.1) with position, mechanism, and scope; analyses of intervention design go to 7.3 |
| **8. Related Surveys** | Surveys that cover hallucination or an adjacent scope |

## Table row formats

**Paper row** (Parts 1–6, and 7.3):

```
| 3.1 Language priors | **[Paper title](https://arxiv.org/abs/XXXX.XXXXX)** | EMNLP | 2024 |
```

**Benchmark row** (6.1 observability index):

```
| **[Benchmark name](https://arxiv.org/abs/XXXX.XXXXX)** | 2024 | L1 | Image | What it examines, in one phrase | [code](https://github.com/owner/repo) |
```

**Method row** (7.1 mitigation matrix):

```
| **[Method name](https://arxiv.org/abs/XXXX.XXXXX)** | 2024 | Amplification | Logits | Single | [code](https://github.com/owner/repo) |
```

- **Topic** must use the numbering already in the README (`1.1`, `3.2`, `6.4`, ...).
- **Venue** is the short tag without the year: `NeurIPS`, `CVPR`, `ACL`, `Findings of EMNLP`, `TPAMI`, or `arXiv` for preprints.
- **Year** is the publication year (for preprints, the arXiv year).
- **Links** always end up on the title; use `[code](...)` only when an official repository exists.
- **Position** is one of `Seed`, `Path`, `Amplification`, `Endpoint`, `Loop`; **scope** is `Single` or `Chain`.

## Rules for entries

1. The work must be about **hallucination or grounding failure in vision-language models** — diagnosis, analysis, propagation, evaluation, or mitigation.
2. Peer-reviewed papers and public preprints are welcome; unpublished drafts are not.
3. Every link must resolve. Prefer the arXiv abstract page; use a DOI only when no arXiv version exists.
4. One row per paper. If the work is both a method and a benchmark, add the benchmark row and link the method table entry to the same title.
5. Keep descriptions to one short phrase; this is an index, not an abstract collection.

## Workflow

1. Fork the repository and create a branch: `git checkout -b add-<short-title>`.
2. Add the row(s) in the right table and keep tables sorted by topic, then title.
3. If you add a benchmark, add it to both the 6.1 index and the 6.2 paper list.
4. Open a pull request and fill in the checklist.

**PR checklist**

- [ ] The entry follows the row format above, with a working link.
- [ ] The topic number and part match the taxonomy.
- [ ] The venue and year are correct for the cited version.
- [ ] No duplicate of an existing entry.
- [ ] `git diff` contains only the intended rows.

## License

By contributing you agree that your changes are released under the [MIT License](LICENSE).
