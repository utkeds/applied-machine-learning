# EHHS 692: Applied Machine Learning in Education, Health, and Human Sciences

**Special Topics | Spring 2027 | 3 credit hours**
University of Tennessee, Knoxville — College of Education, Health, and Human Sciences

| | |
|---|---|
| **Instructor** | Dr. Joshua Rosenberg |
| **Email** | *[instructor email]* |
| **Office** | *[building/room]* |
| **Office hours** | *[days/times, and by appointment]* |
| **Meeting time** | *[days/times]* |
| **Location** | *[building/room]* |

## Course Description

Machine learning is increasingly prevalent in education, health, and the human sciences—in research, in practice, and in everyday tools. This course introduces graduate students to supervised machine learning (SML): what distinguishes a predictive modeling approach from the explanatory modeling most students have encountered in statistics coursework, how to carry out complete SML workflows, and how to interpret and communicate results responsibly. The course then extends the supervised learning framework to newer techniques: using embeddings from local and cloud large language models (LLMs) as features, neural networks, and few- and zero-shot learning. Examples and case studies are drawn from education, health, and human sciences contexts. No prior machine learning experience is required; familiarity with introductory statistics (e.g., regression) and willingness to write code are assumed.

## Learning Objectives

By the end of the course, students will be able to:

1. Articulate how prediction differs from explanation, and judge when an SML approach is (and is not) warranted for a research question in their field.
2. Implement complete SML workflows—data splitting, feature engineering, resampling/cross-validation, model fitting, and tuning—in R with tidymodels (or Python with scikit-learn).
3. Interpret and communicate model performance using appropriate metrics (accuracy, precision, recall, PPV/NPV, F-score, AUC) given the aims and stakes of an analysis.
4. Generate text embeddings from both local and cloud LLMs and use them as features within an SML workflow.
5. Describe how neural networks relate to and extend familiar models, and evaluate when they add value over simpler alternatives.
6. Apply and critically evaluate few-shot and zero-shot approaches to classification, validating them against supervised baselines and human coding.
7. Design, carry out, and report an original SML analysis on data of their choosing.

## Materials and Tools

There is no required textbook. Readings (empirical and methodological articles, plus chapters from freely available online texts) are provided in each unit's `readings` document and the repository's `lit/` folder.

- **R** and **tidymodels** are the primary tools; Python (scikit-learn) versions of most case studies are available, and students may work in either language.
- **Quarto** is used for all assignments and the final project.
- **Posit Cloud** is available as a no-install option.
- Units 5 and 7 use a local LLM runner (e.g., Ollama) and a cloud API; free or instructor-provided credits will be arranged.
- A laptop is required; no prior setup is needed before the first class.

## Course Structure

The course is organized into seven units. Each unit follows the same arc:

1. **Readings** with guiding questions
2. **Conceptual overview** (interactive lecture)
3. **Code-along** (guided, in class)
4. **Case study** (applied analysis with real data)
5. **Badge** (a short, applied assessment you complete independently)

## Schedule

*Fifteen weeks; dates to be finalized against the Spring 2027 academic calendar. Unit 6 is designated flex time: depending on class interests and pacing, we will either complete it in full or treat it as an optional overview and use the second week for final project workshopping.*

| Week | Unit | Topic |
|---|---|---|
| 1 | — | Welcome; course overview; tooling setup (R, RStudio/Positron, Quarto, Git/GitHub) |
| 2–3 | 1 | SML foundations: prediction vs. explanation (IPEDS case study) |
| 4–5 | 2 | Workflows with training and testing data (OULAD case study) |
| 6–7 | 3 | Interpreting prediction metrics: the confusion matrix and beyond |
| 8 | — | *Spring break (placeholder)* |
| 9–10 | 4 | Making models better: feature engineering and cross-validation; boosted trees |
| 11–12 | 5 | Embeddings from local and cloud LLMs as features for SML |
| 13 | 6 | Neural networks (flex: full unit or overview + project workshop) |
| 14–15 | 7 | Few-shot and zero-shot learning; validating LLM-based classification |
| Finals | — | Final project due |

## Assessment

| Component | Weight |
|---|---|
| Unit badges (7, lowest dropped) | 40% |
| Case study write-ups (select 3 of 7) | 25% |
| Participation (code-alongs, discussion of readings) | 10% |
| Final project | 25% |

**Unit badges.** Each unit ends with a badge: a short, applied task completed independently in a Quarto document (analyze a variation of the unit's data, interpret results, connect to your own research area). Graded complete/revise/incomplete with opportunity for one revision.

**Case study write-ups.** For three units of your choosing, extend the in-class case study: a fuller written analysis including rationale for the modeling approach, the workflow, metrics appropriate to the question, and a critical reflection on limitations.

**Final project.** An original SML analysis using data of your choosing (your own research data is encouraged), reported in a Quarto document. Emphasize *why* SML (relative to regression or another approach); use feature engineering and cross-validation to refine your model; interpret your model by going beyond accuracy to the specific metrics suited to your aims. Students pursuing Units 5–7 topics (embeddings, neural networks, or few/zero-shot approaches) in their project are encouraged to compare them against a simpler supervised baseline. A one-page proposal is due week 10; a project workshop is held week 13.

**Grading scale.** A: 93–100; A−: 90–92; B+: 87–89; B: 83–86; B−: 80–82; C+: 77–79; C: 73–76; below 73: see instructor. *(Adjust to department norms.)*

## Course Policies

**Attendance and participation.** This is a hands-on course; much of the learning happens in code-alongs and discussion. Contact the instructor in advance when you must miss class.

**Late work.** Badges and write-ups are accepted up to one week late without penalty, once per student with no explanation needed; otherwise contact the instructor—life happens, and flexibility is available when communicated.

**Collaboration and AI use.** Collaboration on code-alongs and case studies is encouraged; badges and the final project must be your own work. Generative AI tools may be used as a coding assistant *provided that* you disclose the use, you can explain every line you submit, and—for Units 5 and 7, where LLMs are the object of study—you follow the unit-specific guidelines. Submitting AI-generated interpretation or reflection as your own is an academic integrity violation.

**Academic integrity.** Students are expected to abide by the University of Tennessee Honor Statement. *(Insert standard Hilltopics language.)*

**Disability accommodations.** Students who need accommodations should connect with Student Disability Services. *(Insert standard SDS language.)*

**Wellness and support.** *(Insert standard university wellness/974-HELP language.)*

## Acknowledgments

Units 1–4 and the final project design are adapted from supervised machine learning modules developed for the [LASER Institute](https://www.fi.ncsu.edu/projects/laser-institute/).

---

*This syllabus is a plan, not a contract; it may be adjusted with notice as the course unfolds.*
