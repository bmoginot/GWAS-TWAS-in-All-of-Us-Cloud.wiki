# Overview
## biomaRt
To visualize S-Predixcan TWAS gene association results, we needed to determine the chromosomal locations of the gene. We did this using the ```biomaRt``` package in R. This package enables data retrieval from databases like ensembl. For our purposes, we used this package to search the Ensembl database for chromosomal gene locations that S-Predixcan determined to be significantly associated with our phenotype. Once chromosomal location was found, the information was added to the dataframe and then visualized with ```qqman```.
***
## qqman
For more information about ```qqman``` package, please see: [qqman Overview](https://github.com/bmoginot/GWAS-TWAS-in-All-of-Us-Cloud/wiki/5.-qqman-for-GWAS-summary-statistic-data#overview)
***
# Running biomaRt and qqman script for TWAS
## Script 
[biomaRt and qqman script for TWAS](https://github.com/bmoginot/GWAS-TWAS-in-All-of-Us-Cloud/blob/main/06twas_qqman.R)

This script uses ```biomaRt``` to retrieve gene chromosomal locations from the ensembl database and then merges that information to the data frame. Then, ```qqman``` uses the appropriate columns and plots the genes associated with the phenotype. 
***
# Results
## Manhattan Plot:
## How to interpret the Manhattan Plot:
This plot is a visual representation of the association between gene expression and the phenotype/disease/trait of interest. It is similar to GWAS manhattan plot, but instead of SNPs, it reflects association with genes. 

### The X-axis:
The X-axis is the representation of chromosomal position. Genes will be ordered based on where they are located on the chromosome. Each point on the graph is a gene. 

### The Y-axis:
The Y-axis represents the -log10(p-value) or strength of the association between the gene and the phenotype/disease/trait. The higher the point on the graph, the more likely it may be associated with that gene.

### The threshold line: 
The line horizontal across the graph is the threshold for significance. It is calculated using the Bonferroni-correction. For this threshold, we wanted something more fitting so the Bonferroni threshold is 0.05 divided by the number of genes sampled. This is to correct for multiple testing, so the threshold may change if the sample size does. 
Genes ABOVE this threshold are considered more significantly associated with the phenotype/disease/trait of interest. 

### Colors: 
The chromosomes alternate colors, to allow for easier visualization. 
