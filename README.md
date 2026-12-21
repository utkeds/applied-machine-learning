# EHHS 692: Applied Machine Learning in Education, Health, and Human Sciences

**Special Topics Course — Spring 2027 — University of Tennessee, Knoxville**

Machine learning is increasingly prevalent in education, health, and the human sciences—in research, in practice, and in the tools we use every day. This course familiarizes graduate students with supervised machine learning (SML) and its applications across EHHS disciplines. By the end of the course, you will be able to carry out complete supervised machine learning workflows in R (with Python options throughout), interpret and communicate the results responsibly, and situate newer techniques—LLM embeddings, neural networks, and few- and zero-shot learning—within the supervised learning framework.

Units 1–4 are adapted from the [LASER Institute](https://www.fi.ncsu.edu/projects/laser-institute/) [supervised machine learning modules](https://github.com/laser-institute/supervised-machine-learning). Units 5–7 are new for this course and are under development; see each unit's README for its outline.

📄 **[Syllabus](syllabus.qmd)**

## Course Units

Each unit follows the same arc: **readings → conceptual overview → code-along → case study → badge** (a short applied assessment).

### Unit 1: Supervised Machine Learning Foundations (`module-1`)

How is prediction different from explanation? A gentle introduction to SML by drawing out similarities to and differences from a regression modeling approach. The case study involves modeling graduation rates across thousands of U.S. higher education institutions using data from the Integrated Postsecondary Education Data System (IPEDS).

### Unit 2: Workflows With Training and Testing Data (`module-2`)

Building on Unit 1, this unit delves deeper into SML workflows—particularly the roles of training and testing data and when to use them. We predict students' withdrawal from a course using the Open University Learning Analytics Dataset (OULAD).

### Unit 3: Interpreting Prediction Metrics (`module-3`)

How is the interpretation of SML models different from more familiar models? We work to understand the confusion matrix and the metrics used to interpret dichotomous predictions—precision, recall, PPV, NPV, F-score, and AUC—continuing with the OULAD and logistic regression.

### Unit 4: Making Models Better: Feature Engineering and Cross-Validation (`module-4`)

How can we improve our predictions? This unit introduces more sophisticated models and feature engineering, using cross-validation to refine models without biasing their predictions. We work with fine-grained OULAD interaction data and tune a boosted decision tree model.

### Unit 5: Embeddings From Local and Cloud LLMs (`module-5`) — *new, in development*

Text as data, taken further: what embeddings are, how to obtain them from a local model (e.g., via Ollama) and from a cloud API, and how to use them as features in the same SML workflows from Units 1–4. See [module-5/README.md](module-5/README.md).

### Unit 6: Neural Networks (`module-6`) — *new, in development; optional*

From logistic regression to multilayer perceptrons: what neural networks add (and when they don't help) for the tabular and text data common in EHHS research. See [module-6/README.md](module-6/README.md).

### Unit 7: Newer SML Techniques: Few-Shot and Zero-Shot Learning (`module-7`) — *new, in development*

Can we make good predictions with few—or no—labeled examples? Zero- and few-shot classification with LLMs, LLMs as annotators, and how to validate these approaches against the supervised baselines built earlier in the course. See [module-7/README.md](module-7/README.md).

## Final Project

In lieu of a final exam, you will carry out an SML analysis using data of your choosing and report the results in a Quarto document—emphasizing *why* you used SML (relative to regression or another approach), using feature engineering and cross-validation to refine your model, and interpreting your model with the metrics appropriate to your aims. This project is modeled on the LASER SML [microcredential](microcredential/sml-microcredential.qmd).

## Tools

- [R](https://www.r-project.org/) and [tidymodels](https://www.tidymodels.org/) (primary), with Python ([scikit-learn](https://scikit-learn.org/)) versions of case studies where available
- [Quarto](https://quarto.org/) for all course documents
- [Posit Cloud](https://posit.cloud/) as a no-install fallback (see [using-python.qmd](using-python.qmd) and [python_in_posit_cloud.qmd](python_in_posit_cloud.qmd) for Python setup)
- Units 5 and 7 additionally use a local LLM runner (e.g., [Ollama](https://ollama.com/)) and a cloud LLM/embeddings API

## Resources

- [R for Data Science](https://r4ds.hadley.nz/)
- [Hands-On Machine Learning with R](https://bradleyboehmke.github.io/HOML/)
- [Data Science in Education Using R](https://datascienceineducation.com/)
- [Supervised Machine Learning for Text Analysis in R](https://smltar.com/)
- [Tidy Modeling with R](https://www.tmwr.org/)

## Acknowledgments

Units 1–4, the microcredential, and the supporting literature collection were developed for the [LASER Institute](https://www.fi.ncsu.edu/projects/laser-institute/) and are adapted here with gratitude to the LASER team.

## License

Course materials in this repository are licensed under [CC BY 4.0](LICENSE) ([Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)). The articles in `lit/` are included for course use and remain under their publishers' copyright; this license does not apply to them.
