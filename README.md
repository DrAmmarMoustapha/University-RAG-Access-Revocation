# Dependence-Aware Evidence Selection under Correlated Access Revocation for RAG Assistants in Fifth-Generation Universities

**Reproducibility package — v1.0.0**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25615723.svg)](https://doi.org/10.5281/zenodo.25615723)

**Author:** Ammar Chahid Moustapha · [ORCID](https://orcid.org/0009-0006-7361-3272)

Supporting experimental material for the study *Dependence-Aware Evidence Selection under Correlated Access Revocation for RAG Assistants in Fifth-Generation Universities* The study compares joint, independent-product and count-matched access-loss forecasts for budget-constrained evidence selection subject to authorization at reuse.

The package preserves the executed V5 experiments and aligns the reporting figure with the revised manuscript. It is not a live university security system or a field study. The manuscript itself is not distributed in this repository.

## Included material

| File | Contents |
|---|---|
| [research_code.zip](research_code.zip) | All experimental source, scripts, configurations, dependencies, and verification programs |
| [research_inputs.zip](research_inputs.zip) | 60,000 synthetic cases, historical simulation inputs, manifest, catalogue, and attributed anonymized enterprise history |
| [research_results.zip](research_results.zip) | Numerical tables, per-case traces, logs, validation outputs, and figures |
| [USAGE_AR.md](USAGE_AR.md) | Arabic step-by-step usage guide |
| [verification_release.txt](verification_release.txt) | Offline validation of archived outcomes |
| [paired_results.csv](paired_results.csv) | Paired contrasts and cluster intervals for the revised report |
| [THIRD_PARTY.md](THIRD_PARTY.md) | Data provenance, source rights and attribution |
| [CITATION.cff](CITATION.cff) | Citation metadata |

The three archives are complementary: extract **all three into the same directory**. No separate model weights or original syllabus texts are redistributed. The complete English README is inside research_code.zip.

## Quick start

Download the repository ZIP or clone the repository. In the repository directory, with Python 3.12:

```sh
python -m zipfile -e research_code.zip research
python -m zipfile -e research_inputs.zip research
python -m zipfile -e research_results.zip research
cd research
python verify_integrity.py
python -m venv .venv
```

Windows (PowerShell):

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe run_all.py
```

Linux or macOS:

```sh
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python run_all.py
```

The offline mode verifies the retained experimental outputs. Use a separate working copy because validation writes local audit reports. To rerun all experiments after installing dependencies, invoke the environment's Python with `run_all.py --rebuild`. The first full rebuild requires downloading pinned SyllabusQA and model materials, and may take substantial time. The package check does not imply that a full rebuild was performed on the publication environment. See the extracted README for experiment-level commands and table-to-file traceability.

## Selected numerical results

| Comparison | Net gain | Difference (percentage points) |
|---|---:|---:|
| Original enriched catalogue, joint vs product | 94 / 8,773 | +1.0715 |
| Fixed enriched layout, joint vs product | 31 / 8,773 | +0.3534 |
| Varied enriched layout, joint vs product | 142 / 8,773 | +1.6186 |
| Academic linkage, joint vs product at k=4 | 1 / 424 | +0.2358 |
| Academic linkage, joint k=5 vs k=4 | 16 / 424 | +3.7736 |

These are paired net gains on the corresponding evaluated subsets, not universal improvements. See `paired_results.csv` for negative results and intervals. The enterprise history is anonymized; the academic linkage is experimental.

![Corrected Figure 1: paired coverage differences](Figure_1_revised.png)

## Citation and license

See [CITATION.cff](CITATION.cff). The author-owned software is MIT-licensed, and author-owned synthetic data and numerical results are CC BY 4.0. Third-party rights are preserved as documented in [THIRD_PARTY.md](THIRD_PARTY.md). Use the version-specific archival identifier when citing: https://doi.org/10.5281/zenodo.25615723.

Moustapha, A. C. (2026). *Dependence-Aware Evidence Selection under Correlated Access Revocation for RAG Assistants in Fifth-Generation Universities* (Version 1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25615723
