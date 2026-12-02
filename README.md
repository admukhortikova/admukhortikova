# Anastasiia Mukhortikova

MSc student in **Biological and Medical Data Analysis** at HSE University. My interests include molecular machine learning, computational biology, representation learning, and reliable model evaluation.

## Selected projects

**[Molecular ML Baselines](https://github.com/admukhortikova/molecular-ml-baselines)** — molecular activity classification on the public MoleculeNet BACE dataset using RDKit Morgan fingerprints and Random Forest. Compared Random Forest and CatBoost on 10 paired scaffold-group holdouts. Random Forest reached **ROC-AUC 0.881 ± 0.017** and **average precision 0.837 ± 0.033**; CatBoost reached **0.873 ± 0.021** and **0.832 ± 0.029**, respectively (mean ± standard deviation). A further matched comparison tested Morgan fingerprints against 17 RDKit 2D descriptors; Morgan yielded higher mean ROC-AUC and average precision with both models under the fixed settings. Includes reproducible code, tests, comparison plots, and GitHub Actions. Reported standard deviations describe variation across overlapping scaffold splits, not confidence intervals.

**[Molecular Graph Learning](https://github.com/admukhortikova/molecular-graph-learning)** — reproducible molecular graph benchmark on BACE and BBBP, comparing GCN, GIN, AttentiveFP and Morgan Random Forest across scaffold-group holdouts. Includes validation-based training-budget selection, three-seed feature ablations, learning curves and cross-dataset analysis. On BBBP, AttentiveFP and Random Forest achieved mean ROC-AUC 0.907 and 0.904, respectively; additional atom descriptors improved AttentiveFP on both datasets.

**[Gene Expression Analysis](https://github.com/admukhortikova/hse23_hw5)** — bioinformatics coursework with a reproducible main reanalysis of GEO GSE103967 (34,016 genes and 1,486 cells matched to the original annotations); marker heatmap, PCA and UMAP figures and source code are available.

**[Genome Assembly and Read Quality Control](https://github.com/admukhortikova/hse23_hw1)** — bioinformatics coursework on read quality control and Platanus assembly. Includes original assembly FASTA files, a notebook, and reproducible post-hoc metrics (contigs, scaffolds and gap closing), verified with GitHub Actions.

## Research

My MSc research examines machine learning and structure-based analysis of **DNA-encoded small-molecule libraries**, using PGK2 as a case study. It includes comparisons of classical machine learning, convolutional models, graph neural networks, and molecular representations, with an emphasis on generalization to structurally dissimilar compounds.

The BACE project above is an independent benchmark on public data. It does **not** contain the original code or results of my MSc thesis.

## Additional software projects

- [Pharma QMS](https://github.com/admukhortikova/pharma-qms) — a demo application for pharmaceutical quality deviation tracking and reporting.
- [Pharma Marketing Calendar](https://github.com/admukhortikova/pharma-marketing-calendar) — a web application for campaign planning and analytics.

## Technical skills

Python, R, SQL, Bash; RDKit, scikit-learn, PyTorch, PyTorch Geometric; scientific computing, bioinformatics workflows, and software testing.

Contact: admukhortikova@gmail.com
