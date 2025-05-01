# Overview
## biomaRt
To visualize S-Predixcan TWAS gene association results, we needed to determine the chromosomal locations of the gene. We did this using the ```biomaRt``` package in R. This package enables data retrieval from databases like ensembl. For our purposes, we used this package to search the Ensembl database for chromosomal gene locations that S-Predixcan determined to be significantly associated with our phenotype. Once chromosomal location was found, the information was added to the dataframe and then visualized with ```qqman```.

## qqman
For more information about ```qqman``` package, please see: [qqman Overview](https://github.com/bmoginot/GWAS-TWAS-in-All-of-Us-Cloud/wiki/5.-qqman-for-GWAS-summary-statistic-data#overview)