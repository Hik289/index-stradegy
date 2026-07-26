# Index Strategy

<p align="center">
  <a href="#license"><img src="https://img.shields.io/badge/license-pending-0E7C66.svg" alt="License"></a> <a href="#paper-or-reference"><img src="https://img.shields.io/badge/paper-reference-1F4E79.svg" alt="Paper or reference"></a> <img src="https://img.shields.io/badge/language-MATLAB-E16737.svg" alt="MATLAB">
</p>

<p align="center">
  <strong>MATLAB index-enhancement workflow with neutralization, optimization, and simulation steps.</strong>
</p>

<p align="center">
  <img src="assets/readme-figure.png" alt="Index Strategy overview" width="100%">
</p>

## Abstract

This repository is a conference-style artifact for MATLAB index-enhancement simulation under neutralization constraints. It packages the code and notes needed to inspect the central research question: How does index enhancement change after factor neutralization and tracking-error control? The emphasis is on transparent entry points, reproducible execution, and clear separation between code, local data, and generated outputs.

## Artifact at a Glance

| Item | Details |
| --- | --- |
| Research question | How does index enhancement change after factor neutralization and tracking-error control? |
| Primary artifact | Numbered MATLAB scripts and utility functions. |
| Main entry points | `step1_neutral_test.m` through `step4_simulate_batch.m` |
| Expected outputs | Neutralization checks, optimized weights, and simulation summaries. |

## Repository Structure

| Item | Details |
| --- | --- |
| `step1_neutral_test.m` | factor neutralization test. |
| `step2_enhance_demo.m`, `step2_enhance_test.m` | index-enhancement demos and tests. |
| `step3_simulate_test.m` | single simulation test. |
| `step4_simulate_batch.m` | batch simulation runner. |
| `utils/` | shared MATLAB utilities. |

## Reproducibility Protocol

1. `git clone git@github.com:Hik289/index-stradegy.git`
2. Open MATLAB and add the repository root plus `utils/` to the path.
3. Run `step1_neutral_test.m` first, then proceed through the numbered scripts.
4. Record the data window, random seed, software versions, machine type, and exact command used for any full rerun.
5. Store regenerated figures, tables, checkpoints, or reports under the existing result folders instead of overwriting raw inputs.

## Evaluation Protocol

| Step | Reviewer-facing check |
| --- | --- |
| Environment | Confirm the listed runtime or notebook environment starts without modifying tracked files. |
| Minimal run | Execute the smallest entry point before launching longer experiments. |
| Output check | Compare regenerated files with the expected figures, tables, logs, or reports named in this README. |
| Extension check | Add new runs as separate scripts, notebooks, or result folders with explicit names. |

## Expected Results

- The main scripts or notebooks should regenerate the project-specific artifacts listed in **Artifact at a Glance**.
- Outputs should be traceable to a command, parameter setting, and data window.
- Any private data path or machine-specific setting should be documented before sharing the artifact externally.

## Paper or Reference

No external paper link is currently attached to this project. For now, the code, notebooks, and notes in this repository are the primary reference artifact.

## Citation

If this repository supports a paper, cite the paper first and the artifact version second. If no paper is attached, cite the repository snapshot used in the experiment.

```bibtex
@misc{index_stradegy_artifact_2026,
  title = {{Index Strategy}},
  author = {Hik289},
  year = {2026},
  howpublished = {\url{https://github.com/Hik289/index-stradegy}},
  note = {Conference-style research artifact}
}
```

## License

No explicit license file is included yet. Add one before public reuse, redistribution, or package release.

## Reviewer Checklist

| Claim | How to inspect it |
| --- | --- |
| Code availability | Code and notebooks are present in the repository. |
| Reproducibility | The protocol above gives the expected setup and run order. |
| Result traceability | Generated outputs should live in named result, report, log, or output folders. |
| Extensibility | New experiments should preserve existing artifacts and add clearly named outputs. |
