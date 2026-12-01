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

Questions or suggestions? Open an issue or email me.
