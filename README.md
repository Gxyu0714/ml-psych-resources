# Getting Started with Machine Learning in Psychology

Learning list for the talk *Getting Started with Machine Learning in Psychology*  
Xinyu Guo · QUEENS Lab, UC Riverside · 12/01/2026 · xguo096@ucr.edu

I am a graduate student, not a machine learning expert. These are the resources that helped me most, roughly in the order I would read them.

## 1. Tutorials for psychologists, with code

| Resource | What it covers | Code |
| --- | --- | --- |
| Pargent, Schoedel & Stachl (2023). Best practices in supervised machine learning: A tutorial for psychologists. *AMPPS, 6*(3). [Paper (open access)](https://doi.org/10.1177/25152459231162559) | Cross-validation, random forests, benchmarking models, interpretation. Includes a reporting checklist. | R. [OSF materials](https://osf.io/9273g/) · [Run online on Code Ocean](https://doi.org/10.24433/CO.5687964.v1) |
| Lucasius et al. (2025). A procedural overview of why, when and how to use machine learning for psychiatry. *Nature Mental Health, 3*, 8–18. [Paper](https://doi.org/10.1038/s44220-024-00367-2) | A full ML pipeline for mental health data, step by step. | Python. Interactive Jupyter notebook linked in the paper's Supplementary Note |
| Henninger, Debelak, Rothacher & Strobl (2025). Interpretable machine learning for psychological research: Opportunities and pitfalls. *Psychological Methods, 30*(2), 271–305. [Paper](https://doi.org/10.1037/met0000560) | How to interpret random forests and neural networks, and common ways to misread them. | See the paper |

## 2. Free textbook and course

- **An Introduction to Statistical Learning** (James, Witten, Hastie, Tibshirani). Free PDF, with labs in R and Python. [statlearning.com](https://www.statlearning.com/)
- **Neuromatch Academy**, Computational Neuroscience course. Free videos and Python notebooks. [compneuro.neuromatch.io](https://compneuro.neuromatch.io/)

## 3. Tools mentioned in the talk

- **scikit-learn** (Python machine learning): [scikit-learn.org](https://scikit-learn.org/)
- **DeepLabCut** (track body parts in video): [github.com/DeepLabCut/DeepLabCut](https://github.com/DeepLabCut/DeepLabCut)
- **Keypoint-MoSeq** (find behavioral "syllables"): [keypoint-moseq.readthedocs.io](https://keypoint-moseq.readthedocs.io/)

## 4. Studies used as examples

1. Predict: Jirsaraie et al. (2025). Mapping multimodal risk factors to mental health outcomes. *Nature Mental Health, 3*(10), 1230–1240.
2. Measure text: Rathje et al. (2024). GPT is an effective tool for multilingual psychological text analysis. *PNAS, 121*(34), e2308950121. [Paper](https://doi.org/10.1073/pnas.2308950121)
3. Measure behavior: Weinreb et al. (2024). Keypoint-MoSeq. *Nature Methods, 21*, 1329–1339.
4. Discover subgroups: Drysdale et al. (2017). *Nature Medicine, 23*(1), 28–38, and the replication by Dinga et al. (2019). *NeuroImage: Clinical, 22*, 101796.
5. Model choices: Binz et al. (2025). A foundation model to predict and capture human cognition. *Nature, 644*, 1002–1009.

## 5. Pitfalls worth reading about

- Kapoor & Narayanan (2023). Leakage and the reproducibility crisis in machine-learning-based science. *Patterns, 4*, 100804.
- Varoquaux (2018). Cross-validation failure: Small sample sizes lead to large error bars. *NeuroImage, 180*, 68–77.
- Yarkoni & Westfall (2017). Choosing prediction over explanation in psychology. *Perspectives on Psychological Science, 12*(6), 1100–1122.

## 6. A step-by-step guide to the workflow

This section is a companion to the seven steps in the talk. For each step it explains what the key terms mean, how the numbers are computed, how to read them, and the mistakes to watch for. Sources are listed at the end of the section.

### Step 1 · Define the question

- **Outcome** (also *target*, *label*, or *y*): the variable you want to predict, such as a depression score or whether a student reports self-injury.
- **Classification vs. regression**: if the outcome is a category (yes/no, diagnosis), the task is *classification*. If it is a number (a symptom score), the task is *regression*. In machine learning, "regression" names the type of outcome, not a specific model.
- **Features** (also *predictors*, *inputs*, or *X*): the variables used to predict the outcome. They play the role of independent variables.
- **Prediction vs. explanation**: explanation asks whether and how strongly variables are related (coefficients, p-values, all fitted on the whole sample). Prediction asks how accurately a model's outputs match the outcome for *new* people. One study can do both, but the evidence needed for each is different (Yarkoni & Westfall, 2017).
- **Watch out**: features may only use information that would really be available at the moment of prediction. A feature measured after the outcome, or one that is a proxy for the outcome, makes the model look better than it can ever be in practice. Kapoor & Narayanan (2023) list this as a type of leakage ("illegitimate features").

### Step 2 · Explore and prepare the data

- **Reliability of the outcome**: measurement error in the outcome caps how well any model can predict it. In classical test theory, the correlation between predictions and an observed outcome cannot exceed the square root of the outcome's reliability.
- **Class imbalance**: when one group is much smaller (for example, 10% cases and 90% non-cases), a model can reach high accuracy by always predicting the larger group. Note the base rate now; Step 6 shows how to score fairly.
- **Missing data**: check how much is missing and whether it is missing at random. How you fill it in is decided in Step 4.
- **Sample size**: small samples give unstable estimates of performance. With about 100 participants, a cross-validated accuracy can easily be off by around ±10 percentage points (Varoquaux, 2018).
- **Watch out**: decisions made after looking at the whole dataset (including the future test set), such as dropping "outliers" based on the outcome, can leak information.

### Step 3 · Split the data

- **Training set**: the data the model learns from.
- **Test set** (also *held-out set*): data set aside at the start and used once, at the very end, to estimate how the model performs on new people. A common split is 70–80% training and 20–30% test.
- **Overfitting**: the model learns noise specific to the training data. Training performance keeps improving while performance on new data gets worse. **Underfitting** is the opposite: the model is too simple to capture the real pattern.
- **Generalization**: how well a model performs on data it has never seen. This is what a prediction study is trying to estimate.
- **How to split**:
  - **Grouped split** (e.g., scikit-learn `GroupKFold`): all data from one participant (or one site, or one family) stay on the same side. Use it whenever a person contributes many trials, sessions or time points.
  - **Stratified split** (`StratifiedKFold`): keeps the same proportion of each class on both sides. Use it when classes are imbalanced.
  - **Split by time** (`TimeSeriesSplit`): train on earlier observations and test on later ones. Use it for longitudinal or EMA data when the goal is forecasting.
- **External validation**: testing on a completely independent dataset (another site, cohort or year). This is the strongest evidence that a model generalizes.

### Step 4 · Preprocess

- **Preprocessing**: anything that changes the data before modeling, such as standardizing (z-scoring) variables, filling in missing values (**imputation**), selecting features, or removing confounds such as age or site.
- **"Fit" vs. "apply"**: every preprocessing step *learns* something from data. Standardizing learns a mean and SD; mean imputation learns a mean; feature selection learns which features look useful. These must be learned (**fit**) on the training data only, then **applied** unchanged to the test data.
- **Data leakage**: information that would not be available at prediction time is used when building the model (scikit-learn, *Common pitfalls*). The result is an overly optimistic score. Kapoor & Narayanan (2023) found leakage in at least 294 papers across 17 fields, and described eight types.
- **Pipeline**: a tool that chains preprocessing and the model so that, inside every training fold, all steps are refit on that fold's training data only. Examples: `Pipeline` in scikit-learn (Python) and `tidymodels` or `mlr3` in R.
- **Confound removal**: regressing a confound out of the features should also be done inside each fold. Regressing it out of the whole dataset first can bias results (Snoek et al., 2019).

### Step 5 · Train and tune

- **Parameters**: values the model learns from the data, such as regression weights.
- **Hyperparameters**: settings chosen *before* training that control how the model learns. Examples: the penalty strength in ridge or lasso regression; the number of trees and maximum tree depth in a random forest; the learning rate in XGBoost.
- **Validation set**: data used to choose hyperparameters or compare models. It is *not* the test set.
- **k-fold cross-validation (CV)**: the training data are divided into k equal parts (*folds*, usually k = 5 or 10). Each fold takes one turn as validation data while the other k − 1 folds train the model. The k scores are averaged. Every person is used for validation exactly once.
- **Tuning**: trying many hyperparameter values (grid search or random search) and keeping the one with the best average CV score.
- **Nested cross-validation**: if there is no separate test set, the score from the tuning loop is optimistic, because it was used to pick the winner (Cawley & Talbot, 2010). Nested CV adds an outer loop: the inner loop tunes, and the outer loop estimates performance on folds that tuning never saw.
- **Comparing models (benchmarking)**: train several models on the *same* folds. Always include:
  - a **chance baseline**, a model that ignores the features (it predicts the training mean for regression, or the most common class for classification);
  - a **simple model**, such as linear or logistic regression.
  
  A complex model is worth it only if it clearly beats the simple one. In Kapoor & Narayanan's (2023) case study of civil-war prediction, once leakage was corrected, complex models no longer did substantively better than logistic regression.
- **Watch out**: the variation of scores across folds underestimates the real uncertainty (Varoquaux, 2018). Small differences between models are often noise.

### Step 6 · Evaluate

Use the test set once, with the final model. Then report:

- **Confusion matrix** (for classification): a 2 × 2 table of true positives (TP), false positives (FP), true negatives (TN) and false negatives (FN).
  - **Sensitivity** (recall) = TP / (TP + FN): the share of real cases the model finds.
  - **Specificity** = TN / (TN + FP): the share of non-cases the model correctly rules out.
  - **Precision** (positive predictive value) = TP / (TP + FP): among people flagged, the share who really are cases. It depends strongly on the base rate.
- **Accuracy** = (TP + TN) / all. It is misleading with imbalanced classes: with 90 healthy people and 10 patients, always predicting "healthy" gives 90% accuracy.
- **Balanced accuracy** = (sensitivity + specificity) / 2, the average of the accuracy within each class. In the example above it is 50%, the same as chance.
- **AUC** (area under the ROC curve): the ROC curve plots sensitivity against 1 − specificity across all decision thresholds. The AUC equals the probability that a randomly chosen case gets a higher predicted score than a randomly chosen non-case. 0.5 = chance, 1 = perfect ranking. AUC does not depend on a single threshold.
- **Out-of-sample R²** (for continuous outcomes) = 1 − (sum of squared prediction errors) / (sum of squared deviations from the mean). It is the share of variance explained in new data. 1 is perfect, and 0 means no better than predicting the mean. Unlike in-sample R², it **can be negative**, which means worse than predicting the mean. Compute it with this sums-of-squares formula, not by squaring a correlation (Poldrack et al., 2020).
- **MAE** (mean absolute error): the average size of the errors, in the outcome's own units (for example, "off by 3.2 points on the BDI on average"). **RMSE** is similar but punishes large errors more.
- **Compare with a baseline**: is the score better than chance? A **permutation test** answers this: shuffle the outcome many times, rerun the whole pipeline, and see how often a shuffled score beats the real one (scikit-learn `permutation_test_score`).
- **Report uncertainty**: give a confidence interval, not just a point estimate. For example, 35 correct out of 50 (70%) has a 95% CI of about 57–83% (normal approximation; the Wilson interval gives about 56–81%). For AUC or R², bootstrapping the test set is a common choice.
- **Watch out**: in-sample fit (R² or accuracy on the data used to fit the model) is not evidence for prediction (Poldrack et al., 2020). For reporting, the TRIPOD+AI checklist (Collins et al., 2024) is a good guide.

### Step 7 · Interpret

- **Permutation importance**: shuffle one feature in the test (or validation) data and measure how much the score drops. A large drop means the model relies on that feature. It works for any model, and it depends on which score you use.
- **SHAP** (SHapley Additive exPlanations; Lundberg & Lee, 2017): based on Shapley values from cooperative game theory. For each person, the prediction is split into a starting value (the average prediction) plus a contribution from each feature, which can push the prediction up or down. Averaging the absolute SHAP values over people gives a global ranking of features.
- **Watch out**:
  - These tools describe **the model**, not causes in the world. A top feature is a useful warning sign, not proof of a cause.
  - **Correlated features** can share or swap credit. If two features carry the same information, shuffling one may barely hurt the model, so both can look unimportant (scikit-learn docs; Henninger et al., 2025).
  - Importance from a model that predicts poorly is not meaningful. Check performance first, then interpret.

### Sources for this section

- scikit-learn User Guide: [Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html), [Common pitfalls (data leakage)](https://scikit-learn.org/stable/common_pitfalls.html), [Permutation feature importance](https://scikit-learn.org/stable/modules/permutation_importance.html), [`r2_score`](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html).
- Cawley, G. C., & Talbot, N. L. C. (2010). On over-fitting in model selection and subsequent selection bias in performance evaluation. *Journal of Machine Learning Research, 11*, 2079–2107.
- Collins, G. S., et al. (2024). TRIPOD+AI statement: Updated guidance for reporting clinical prediction models that use regression or machine learning methods. *BMJ, 385*, e078378.
- Henninger, M., Debelak, R., Rothacher, Y., & Strobl, C. (2025). Interpretable machine learning for psychological research: Opportunities and pitfalls. *Psychological Methods, 30*(2), 271–305.
- Kapoor, S., & Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science. *Patterns, 4*(9), 100804.
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *Advances in Neural Information Processing Systems 30*.
- Pargent, F., Schoedel, R., & Stachl, C. (2023). Best practices in supervised machine learning: A tutorial for psychologists. *AMPPS, 6*(3).
- Poldrack, R. A., Huckins, G., & Varoquaux, G. (2020). Establishment of best practices for evidence for prediction: A review. *JAMA Psychiatry, 77*(5), 534–540.
- Snoek, L., Miletić, S., & Scholte, H. S. (2019). How to control for confounds in decoding analyses of neuroimaging data. *NeuroImage, 184*, 741–760.
- Varoquaux, G. (2018). Cross-validation failure: Small sample sizes lead to large error bars. *NeuroImage, 180*, 68–77.
- Yarkoni, T., & Westfall, J. (2017). Choosing prediction over explanation in psychology. *Perspectives on Psychological Science, 12*(6), 1100–1122.

## 7. More courses and tutorials on GitHub

Free course materials from leading universities and researchers, all with code on GitHub. If you are new to this, a good order is: the Inria scikit-learn MOOC (classic machine learning), then MIT 6.S191 (a short introduction to deep learning), then one of the deep learning books.

**Machine learning foundations**

| Resource | Who | What it covers | Code |
| --- | --- | --- | --- |
| Machine learning in Python with scikit-learn (MOOC) | Inria; taught by scikit-learn core developers, including Gaël Varoquaux | Written for beginners without a strong technical background. The predictive modeling pipeline, model selection, hyperparameter tuning, and evaluation. | [GitHub](https://github.com/INRIA/scikit-learn-mooc) · [Course site](https://inria.github.io/scikit-learn-mooc/) |
| *Machine Learning with PyTorch and Scikit-Learn* (book) | Sebastian Raschka and colleagues | From classic models in scikit-learn to neural networks in PyTorch, with code for every chapter. | [GitHub](https://github.com/rasbt/machine-learning-book) |
| *Probabilistic Machine Learning* (two books) | Kevin P. Murphy | A thorough, more mathematical treatment of machine learning from a probabilistic point of view, with free drafts and code. Best as a reference. | [GitHub](https://github.com/probml/pml-book) |

**Deep learning**

| Resource | Who | What it covers | Code |
| --- | --- | --- | --- |
| MIT 6.S191: Introduction to Deep Learning | MIT (Alexander Amini, Ava Amini) | A short, accessible course: neural networks, sequence models, computer vision, generative models. Lecture videos plus labs that run in Google Colab. | [GitHub](https://github.com/MITDeepLearning/introtodeeplearning) · [Course site](http://introtodeeplearning.com) |
| CS231n: Deep Learning for Computer Vision | Stanford | Classic course notes on neural networks and convolutional networks, explained step by step. | [GitHub](https://github.com/cs231n/cs231n.github.io) · [Notes](https://cs231n.github.io/) |
| Deep Learning (DS-GA 1008) | NYU (Yann LeCun, Alfredo Canziani) | Lecture videos, written notes and PyTorch notebooks. More advanced: it assumes an earlier machine learning course. | [GitHub](https://github.com/Atcold/NYU-DLSP21) · [Course site](https://atcold.github.io/NYU-DLSP21/) |
| UvA Deep Learning Tutorials | University of Amsterdam, MSc AI (Phillip Lippe) | Jupyter notebooks that pair the theory from lectures with working code, in PyTorch and JAX. | [GitHub](https://github.com/phlippe/uvadlc_notebooks) · [Notebooks](https://uvadlc-notebooks.readthedocs.io/) |
| *Dive into Deep Learning* (book) | Aston Zhang, Zachary Lipton, Mu Li, Alexander Smola | An interactive book written entirely as Jupyter notebooks, combining explanations, math and runnable code. Used as a textbook in many university courses. | [GitHub](https://github.com/d2l-ai/d2l-en) · [Book](https://d2l.ai) |
| *Understanding Deep Learning* (book) | Simon J. D. Prince (MIT Press, 2023) | A clear, up-to-date textbook with a free PDF and Python notebooks for each chapter. | [GitHub](https://github.com/udlbook/udlbook) · [Book](https://udlbook.github.io/udlbook/) |
| Neural Networks: Zero to Hero | Andrej Karpathy | Video lectures that build neural networks from scratch in code, up to a small GPT-style language model. | [GitHub](https://github.com/karpathy/nn-zero-to-hero) |
| Practical Deep Learning for Coders (fastbook) | Jeremy Howard, Sylvain Gugger (fast.ai) | A code-first course and book: train working models first, then learn how they work. | [GitHub](https://github.com/fastai/fastbook) |
| Neuromatch Academy: Deep Learning | Neuromatch Academy | A free, intensive course with Python notebooks, from the same team as the computational neuroscience course in section 2. | [GitHub](https://github.com/NeuromatchAcademy/course-content-dl) |

Questions or suggestions? Open an issue or email me.
