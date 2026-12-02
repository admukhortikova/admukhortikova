# Anastasiia Mukhortikova

MSc student in **Biological and Medical Data Analysis** at HSE University, with a background in pharmaceutical software validation and testing.

Research interests: molecular machine learning, computational biology, drug discovery, graph representation learning, and reliable evaluation of predictive models.

## Molecular machine learning

### [Molecular Graph Learning](https://github.com/admukhortikova/molecular-graph-learning)

Reproducible comparison of GCN, GIN, AttentiveFP and a Morgan-fingerprint Random Forest on MoleculeNet BACE and BBBP.

- Scaffold-group holdouts, validation-based training-budget selection and learning curves.
- Paired atom/bond feature ablations with three training seeds.
- On BBBP, AttentiveFP and Random Forest achieved ROC-AUC **0.907 ± 0.018** and **0.904 ± 0.027**, respectively. Additional atom descriptors improved AttentiveFP on both datasets, while the marginal effect of explicit bond features was small with full atom descriptors.
- [Experimental results](https://github.com/admukhortikova/molecular-graph-learning/tree/main/reports) · [Figures](https://github.com/admukhortikova/molecular-graph-learning/tree/main/figures) · [Automated runs](https://github.com/admukhortikova/molecular-graph-learning/actions)

### [Molecular ML Baselines](https://github.com/admukhortikova/molecular-ml-baselines)

Classical molecular activity classification on BACE using Random Forest and CatBoost with Morgan fingerprints and 17 RDKit 2D descriptors.

- Matched comparison of models and molecular representations across ten scaffold-group holdouts.
- Random Forest with Morgan fingerprints achieved ROC-AUC **0.881 ± 0.017** and average precision **0.837 ± 0.033**.
- [Results](https://github.com/admukhortikova/molecular-ml-baselines/tree/main/reports) · [Figures](https://github.com/admukhortikova/molecular-ml-baselines/tree/main/figures)

Reported values are means ± sample standard deviations across overlapping scaffold holdouts, not confidence intervals. These public-data benchmarks are distinct from my MSc thesis. Code and documentation were developed with AI assistance; reported benchmark results come from executed experimental workflows.

## Computational biology

| Project | Scope |
| --- | --- |
| [Single-cell gene expression analysis](https://github.com/admukhortikova/hse23_hw5) | Reanalysis of GEO GSE103967: 34,016 genes, 1,486 cells matched to reference annotations, marker heatmap, PCA and UMAP. |
| [Sequencing QC and genome assembly](https://github.com/admukhortikova/hse23_hw1) | FastQC, MultiQC and Platanus coursework; original assembly FASTA files and automated recalculation of assembly metrics. |
| [RNA-seq and differential expression](https://github.com/admukhortikova/hse23_hw4) | Coursework with original count matrix, sample metadata, QC figures and differential-expression output. |
| [Genome annotation](https://github.com/admukhortikova/hse23_hw2) | Bioinformatics coursework. |
| [Codon-position analysis](https://github.com/admukhortikova/hse23_hw3) | Bioinformatics coursework. |

The repositories document the scope of reproducibility and distinguish original coursework outputs from subsequent reanalysis.

## MSc research

Machine learning and structure-based analysis of DNA-encoded small-molecule libraries, using PGK2 as a case study. The research compares classical ML, convolutional models, graph neural networks and molecular representations, with an emphasis on generalization to structurally dissimilar compounds.

The original thesis code and results are not included in the public benchmarks above.

## Pharmaceutical software engineering

| Project | Scope |
| --- | --- |
| [Pharma QMS](https://github.com/admukhortikova/pharma-qms) | Demonstration application for quality deviation tracking, CAPA and reporting; not a validated GMP system. |
| [Pharma Marketing Calendar](https://github.com/admukhortikova/pharma-marketing-calendar) | Campaign planning, operational analytics and reporting prototype. |

Both applications use Next.js and TypeScript, with automated build and demo API checks.

## Technical skills

- **Scientific programming:** Python, R, SQL, Bash, Linux
- **Machine learning:** scikit-learn, CatBoost, PyTorch, PyTorch Geometric
- **Cheminformatics:** RDKit, molecular fingerprints, descriptors and graphs
- **Bioinformatics:** gene expression analysis, sequencing QC, genome assembly
- **Engineering:** Git, GitHub Actions, pytest, software validation and testing

## Contact

[admukhortikova@gmail.com](mailto:admukhortikova@gmail.com)
