# Unit 5: Embeddings From Local and Cloud LLMs

**Status: outline — materials in development**

## Guiding Question

How can we represent text as data for supervised machine learning—and what do modern LLM embeddings add over the representations we could build by hand?

## Overview

Much of the most interesting data in education, health, and human sciences is text: open-ended survey responses, discussion posts, clinical and observational notes, interview excerpts. This unit extends the SML workflows from Units 1–4 to text by introducing *embeddings*: dense numeric representations of text produced by language models. Students generate embeddings two ways—with a **local model** (via Ollama, running entirely on their own machine) and with a **cloud API**—and use them as features in the same tidymodels workflows they already know. We compare embedding-based features against simpler representations (word counts, TF-IDF) and discuss the practical trade-offs between local and cloud models: cost, privacy (critical for student and health data), reproducibility, and performance.

## Planned Components

- **Readings** (`sml-5-readings.qmd`): conceptual introduction to embeddings; SMLTAR chapter on word/document embeddings; 1–2 empirical examples of embedding-based classification in education or health research; a piece on privacy considerations when sending research data to cloud APIs
- **Conceptual overview** (`sml-5-conceptual-overview.qmd`): from bag-of-words → TF-IDF → static word embeddings → contextual embeddings; what an embedding vector is; cosine similarity; dimensionality; local vs. cloud trade-offs (cost, privacy, reproducibility, model churn)
- **Code-along** (`sml-5-code-along.qmd`): generate embeddings for a small text set with (a) a local embedding model through Ollama (e.g., `nomic-embed-text`) and (b) a cloud embeddings API; inspect and visualize them (similarity, 2-D projection)
- **Case study** (`sml-5-case-study.qmd`): classify text (candidate dataset: the NGSSchat transcript data used in earlier LASER text work, or open-ended OULAD-adjacent responses) three ways—TF-IDF features, local embeddings, cloud embeddings—feeding each into the *same* logistic regression / boosted tree workflow, and compare with the Unit 3 metrics
- **Badge** (`sml-5-badge.qmd`): students embed and classify a small text dataset relevant to their own field and justify the local-vs.-cloud choice

## Candidate Tools

- R: `ollamar` / `ellmer` for local and API access, `httr2` for direct API calls, `tidymodels` for the workflow
- Python: `sentence-transformers` (local), provider SDKs (cloud), `scikit-learn`
- Local runtime: [Ollama](https://ollama.com/) with a small embedding model that runs on student laptops
- Cloud: one embeddings API, with instructor-provided credits (provider TBD)

## Design Decisions To Make

- [ ] Which dataset for the case study (reuse LASER text data vs. a new EHHS-flavored corpus)
- [ ] Which cloud provider and how to handle keys/credits for ~15–25 students
- [ ] Whether to include a short retrieval/similarity-search detour or keep strictly to classification
- [ ] Python parity: full parallel case study or Python appendix only
