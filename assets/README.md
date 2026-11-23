# Figure Assets

Web-ready PNG versions of the 12 figures in *Hallucination in Large Vision-Language Models: A Propagation-Aware Survey*. They are referenced from the top-level [`README.md`](../README.md) as `assets/<file>`.

| Asset | Survey figure | What it shows |
| --- | --- | --- |
| `fig01-lvlm-framework.png` | Figure 1 | (A) An example of LVLM hallucination with unsupported content highlighted, and (B) a typical LVLM generation pipeline. |
| `fig02-research-timeline.png` | Figure 2 | A timeline of representative studies on LVLM hallucination diagnosis, evaluation, and mitigation. |
| `fig03-propagation-framework.png` | Figure 3 | Propagation of hallucination in LVLMs: prior seeding, representation failures, decoding amplification, and long-range cascading. |
| `fig04-probing.png` | Figure 4 | An overview of probing methods across inputs, decoder layers, generation steps, and behavior. |
| `fig05-sources.png` | Figure 5 | Competing information sources and training-data biases in LVLM hallucination. |
| `fig06-propagation-dynamics.png` | Figure 6 | Visual signal attenuation, representation interference, and decoding amplification. |
| `fig07-long-form.png` | Figure 7 | Hallucination across reasoning chains, dialogue turns, video events, and competing modalities. |
| `fig08-benchmark-designs.png` | Figure 8 | Representative discriminative evaluation designs covering objects, attributes, relations, knowledge dependence, and self-awareness. |
| `fig09-mitigation-positions.png` | Figure 9 | Primary intervention positions along the propagation chain: seed, path, amplification, endpoint, and loop. |
| `fig10-output-correction.png` | Figure 10 | Response-oriented mitigation through post-generation revision, preference and reasoning optimization, and phenomenon-specific handling. |
| `fig11-modalities-gap.png` | Figure 11 | Visual evidence preparation and alignment through feature fusion, perceptual reinforcement, prompting, and contrastive learning. |
| `fig12-dataset-dehallucination.png` | Figure 12 | Data-centric mitigation through text filtering, balanced visual instruction tuning, and disruption of spurious co-occurrence. |

## Rendering notes

Each PNG is page 1 of the corresponding LaTeX figure PDF, rendered at about 158 DPI (2.2× zoom), cropped to the uniform white margins with 12 px padding, and downscaled (never upscaled) to at most 1800 px wide so the largest files stay readable on the web. All files are lossless, optimized RGB PNGs; each is under 900 KB and the whole folder is under 8 MB.

<details>
<summary>Source PDFs used for export</summary>

| Asset | Source PDF |
| --- | --- |
| `fig01-lvlm-framework.png` | `LVLM-Framework.pdf` |
| `fig02-research-timeline.png` | `research-timeline.pdf` |
| `fig03-propagation-framework.png` | `propagation-framework.pdf` |
| `fig04-probing.png` | `probing-hallucination.pdf` |
| `fig05-sources.png` | `Sources-Hallucination.pdf` |
| `fig06-propagation-dynamics.png` | `propagation-dynamics.pdf` |
| `fig07-long-form.png` | `long-form-generation.pdf` |
| `fig08-benchmark-designs.png` | `Discriminative-benchmarks.pdf` |
| `fig09-mitigation-positions.png` | `mitigation-positions.pdf` |
| `fig10-output-correction.png` | `Output-Correction.pdf` |
| `fig11-modalities-gap.png` | `Modalities-Gap.pdf` |
| `fig12-dataset-dehallucination.png` | `Dataset-Dehallucination.pdf` |

</details>

## License and attribution

All figures are original artwork from the survey by the authors (Yinghao Guo, Wei Lan, Wenyi Chen, Qingfeng Chen, Shichao Zhang, Shirui Pan, Huiyu Zhou, Yi Pan) and are released under the repository's license — see [`LICENSE`](../LICENSE) (MIT). If you reuse a figure, please cite the survey.
