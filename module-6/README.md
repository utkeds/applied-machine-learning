# Unit 6: Neural Networks (Optional / Flex)

**Status: outline — materials in development. Designated flex unit: full treatment or overview + final-project workshop, depending on pacing and class interests.**

## Guiding Question

What do neural networks add beyond the models we already have—and when, for the tabular and text data typical of EHHS research, do they *not* help?

## Overview

Neural networks power the language models used in Units 5 and 7, yet for the modest-sized tabular datasets common in education, health, and human sciences research, they often do *not* outperform well-tuned boosted trees. This unit demystifies neural networks by building them up from logistic regression (a single neuron), introduces the key ideas—hidden layers, activation functions, loss, gradient descent, epochs, overfitting and regularization—and fits a multilayer perceptron *inside the same tidymodels workflow* used all semester, so the new model slots into familiar scaffolding. The honest headline finding students should leave with: on our data, the neural net is competitive but not magic, and knowing that is itself methodological knowledge.

## Planned Components

- **Readings** (`sml-6-readings.qmd`): an accessible conceptual introduction (e.g., HOML deep learning chapter); a tabular-data comparison paper (do neural nets beat gradient-boosted trees on tabular data?); one empirical EHHS application
- **Conceptual overview** (`sml-6-conceptual-overview.qmd`): logistic regression → single neuron → hidden layers; visual intuition for what layers learn; gradient descent at cartoon level (no calculus required); where these ideas scale up to the LLMs of Units 5 and 7
- **Code-along** (`sml-6-code-along.qmd`): fit a multilayer perceptron with `brulee` (torch backend) via `parsnip::mlp()`, inside the same workflow/recipe/tuning scaffolding as Unit 4
- **Case study** (`sml-6-case-study.qmd`): OULAD prediction task from Unit 4, three-way comparison—logistic regression vs. tuned boosted tree vs. tuned MLP—evaluated with Unit 3 metrics; discussion of compute, tuning cost, and interpretability trade-offs
- **Badge** (`sml-6-badge.qmd`): tune one MLP hyperparameter (e.g., hidden units or epochs), show its effect on validation performance, and state whether the added complexity was worth it

## Candidate Tools

- R: `brulee`/`torch` through `tidymodels` (keeps everything in one framework; no Python environment needed)
- Python option: `scikit-learn`'s `MLPClassifier` (same conceptual level, minimal setup) rather than full Keras/PyTorch

## Design Decisions To Make

- [ ] Full unit vs. overview + project workshop (decide ~week 10 based on pacing)
- [ ] `brulee` vs. `keras3` for the R track (leaning `brulee`: lighter install)
- [ ] Whether to add a brief image-data teaser to motivate where deep learning *does* dominate
