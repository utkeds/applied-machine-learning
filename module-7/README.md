# Unit 7: Newer SML Techniques — Few-Shot and Zero-Shot Learning

**Status: outline — materials in development**

## Guiding Question

Can we make trustworthy predictions with few—or zero—labeled examples, and how would we know?

## Overview

Supervised machine learning's defining cost is labeled data: someone has to code hundreds or thousands of examples. This closing unit examines a newer family of approaches that sidestep that cost: **zero-shot classification** (prompting an LLM to assign labels with no examples), **few-shot classification** (including a handful of labeled examples in the prompt), and **LLMs as annotators** (using a model to label data that then trains a conventional classifier). The unit's through-line is validation: these approaches are evaluated with exactly the machinery from Unit 3—confusion matrices, agreement with human coders, precision/recall against a held-out gold standard—and compared head-to-head with the embedding-based classifier from Unit 5. Students leave with a decision framework: given a labeling budget, a privacy context, and a reliability requirement, which approach is defensible for *their* research?

## Planned Components

- **Readings** (`sml-7-readings.qmd`): a methodological piece on LLMs as annotators/coders in social science; an empirical education or health study using zero-shot classification; a critical piece on reliability, bias, and drift in LLM-based labeling
- **Conceptual overview** (`sml-7-conceptual-overview.qmd`): the labeled-data bottleneck; zero-shot vs. few-shot vs. fine-tuning on a "how much supervision?" continuum; prompt design as researcher degrees of freedom; validity threats (prompt sensitivity, model updates, contamination) and how to report them
- **Code-along** (`sml-7-code-along.qmd`): zero-shot and few-shot classification of the Unit 5 text data via a local model (Ollama) and a cloud model, with structured outputs; computing agreement (percent, kappa) against human codes
- **Case study** (`sml-7-case-study.qmd`): the capstone comparison—one text classification task, four approaches: (1) TF-IDF + logistic regression, (2) embeddings + classifier (Unit 5), (3) zero-shot LLM, (4) few-shot LLM—evaluated on a common held-out test set with Unit 3 metrics, plus cost-per-label and reproducibility notes
- **Badge** (`sml-7-badge.qmd`): students write and justify a zero-/few-shot labeling protocol for a construct from their own research area, run it on a small sample, and report agreement with their own hand-coding

## Candidate Tools

- R: `ellmer` (structured chat/classification with local and cloud models), `tidymodels`/`yardstick` for evaluation, `irr` for agreement statistics
- Python: provider SDKs or `ollama` package; `scikit-learn` metrics
- Same local (Ollama) + cloud setup as Unit 5—no new infrastructure

## Design Decisions To Make

- [ ] Final reading list (this literature moves fast; select in late 2026)
- [ ] One shared classification task vs. letting pairs choose among 2–3 prepared tasks
- [ ] Whether to include a brief fine-tuning demo or mention it conceptually only
- [ ] How to version/pin models so student results are comparable across the class
