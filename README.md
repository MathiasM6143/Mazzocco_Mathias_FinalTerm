## Final Term Assignment - Exploring Cancer Data in R
Author: Mathias Mazzocco

## Overview: R Markdown analysis of the TCGA Pan-Cancer dataset 
(801 samples, 20,531 expression features, five cancer types). This code does the following: 
data import and summaries, ggplot2 visualizations and PCA, a custom expression-category function, 
and k-NN classification using all features vs. the 50 highest-variance features.

## Requirements:
Needs the following R packages in addition to Pandoc that is included with Rstudio: 
ggplot2, dplyr, class, caret, patchwork, rmarkdown, and knitr.

## How to knit
Open the project (Mazzocco_Mathias_FinalTerm.Rproj) in Rstudio, open analysis.Rmd and click Knit
on the top of the source window.

## Data
data/labels.csv is included in the data folder in this repository. data/data.csv isn't included 
and is listed in the .gitignore as it is too large. Place your own data.csv inside the data 
folder in this repository. To do this, download the data folder from wherever (i.e. canvas if your 
instructor gave it to you) and then copy it into the /data folder 

## Expected outputs are the following: 
analysis.Rmd, analysis.html once knitted, results/cancer_sample_counts.csv, 
results/high_expression_samples.csv, results/expression_category_counts.csv, 
results/knn_raw_vs_filtered_metrics.csv, results/knn_raw_vs_filtered_confusion.csv, 
results/sessionInfo.txt, figures/top_two_variable_genes.pdf,figures/pca_cancer_types.pdf, 
figures/variable_gene_by_cancer.pdf

## AI use:
AI was used to help explain what the question was asking. It also was used for debugging whenever
I couldn't figure out what was going wrong. In addition, it was useful in finding specific 
commands that were needed in specific cases, like when I needed a command that would allow for the 
knitting to not stop, I asked and it told me about the command try.

