# Introduction-to-Biomics-Using-R-and-R-studio
A beginner-friendly project exploring biological data analysis using R and RStudio used creating over 2,000 lines of codes. Learn to work with FASTA sequences, analyse gene expression, calculate averages, identify expression patterns, and create bar charts and data visualisations using R and ggplot2. Includes practical exercises, scripts and learning notes.
# Introduction to Biomics Using R and RStudio

*A beginner-friendly, hands-on journey into biological data analysis using R and RStudio.*

## About This Project

Welcome to my learning repository!

I created this project using over 2,000 lines of codes to explore how R and RStudio can be used to understand, process, analyse and visualise biological data.

This repository documents my learning journey through practical exercises, R scripts, notes and examples. It is intended for students and beginners who want to develop foundational programming skills and become familiar with biological data analysis.

My focus is on learning by doing, starting with biological sequences and gene expression data before progressing towards more advanced omics applications.

## Learning Objectives

Through this project, I aim to:

- Develop fundamental R programming skills.
- Become familiar with the RStudio environment.
- Understand biological data formats.
- Explore DNA and other biological sequences.
- Learn to import, organise and manipulate biological datasets.
- Perform basic calculations and statistical analysis.
- Understand gene expression patterns.
- Generate bar charts and other graphical representations of biological data.
- Learn data visualisation using R and `ggplot2`.
- Interpret graphical representations and biological patterns.
- Gradually explore genomics, transcriptomics and other omics-related applications.

## Practical Exercises

### Exercise 1: Introduction to FASTA Format and Biological Sequence Identification

**Topics covered:**

- Understanding FASTA file format.
- Identifying FASTA headers and sequence records.
- Counting biological sequences.
- Understanding sequence identifiers and descriptions.
- Distinguishing DNA, RNA and protein sequences.
- Exploring biological sequence databases.

**What I learned:**

FASTA is a commonly used format for storing biological sequences. Each sequence begins with a header marked by `>`, followed by its nucleotide or amino acid sequence.

The exercise uses examples labelled as human insulin (INS) and human growth hormone (GH1).

### Exercise 2: Introduction to Gene Expression Data Analysis

**Topics covered:**

- Understanding gene expression datasets.
- Identifying genes and experimental samples.
- Understanding control and treatment groups.
- Calculating average gene expression.
- Comparing gene expression between conditions.
- Identifying apparent upregulation and downregulation.
- Understanding challenges in analysing large-scale gene expression datasets.

**What I learned:**

Gene expression analysis helps us understand how gene activity changes under different experimental conditions.

Using R, I practised calculating average expression values and comparing control and treatment groups.

| Gene | Control Mean | Treatment Mean | Observation |
|---|---:|---:|---|
| BRCA1 | 10.85 | 15.95 | Upregulated |
| TP53 | 8.90 | 5.05 | Downregulated |
| EGFR | 12.55 | 18.85 | Upregulated |

These observations are based on average expression values and do not establish statistical significance.

### Exercise 3: Introduction to Data Visualisation Using R

**Topics covered:**

- Understanding the importance of data visualisation.
- Generating bar charts to compare gene expression.
- Visualising control and treatment groups.
- Presenting biological data graphically.
- Understanding how graphical representations help identify patterns.
- Introduction to `ggplot2` for creating visualisations.

**Learning objectives:**

Learn how to transform numerical biological data into meaningful graphical representations, making comparisons and interpretation easier.

## Tools and Technologies

- **R:** Programming language for statistical computing and data analysis.
- **RStudio:** Integrated development environment for writing and executing R code.
- **R scripts (.R):** For writing, organising and saving code.
- **R Markdown (.Rmd):** For combining code, explanations and analytical reports.
- **ggplot2:** R package for creating graphs and visualising data.
- **GitHub:** For documenting, organising and sharing this learning project.

## Repository Structure

```text
Introduction-to-Biomics/
│
├── README.md
│
├── Exercises/
│   ├── Exercise_1_FASTA.R
│   ├── Exercise_2_Gene_Expression.R
│   └── Exercise_3_Data_Visualisation.R
│
├── Data/
│   └── gene_expression.csv
│
└── Notes/
    ├── Exercise_1_Review.md
    ├── Exercise_2_Review.md
    └── Exercise_3_Review.md
```

## Future Learning Goals

As I progress, I plan to expand this repository with exercises covering:

- Biological data import and manipulation.
- Basic statistics using R.
- Data visualisation using `ggplot2`.
- Bar charts, scatter plots, line graphs and other visualisations.
- Genomics and sequence analysis.
- Transcriptomics and gene expression analysis.
- Introduction to Bioconductor.
- Exploratory analysis of omics datasets.

## Who Is This Project For?

This repository is intended for:

- Students interested in biological data analysis.
- Beginners learning R and RStudio.
- Biotechnology and life science students.
- Anyone interested in exploring computational approaches to biological research.

## A Note About This Project

This is an independent educational project documenting my learning and practical experience with R and biological data analysis.

The exercises are introductory examples. Where external biological datasets are used, their original sources and references should be documented.

I believe that learning programming through practical biological examples is a valuable way to connect computational skills with life sciences.

**Learning step by step, one dataset at a time!**
