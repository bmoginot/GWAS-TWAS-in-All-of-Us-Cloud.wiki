## How to Run S-PrediXcan
Open up the `predixcan-wrapper` jupyter notebook.

### Cell 1
Runs a bash script that
1. downloads and initializes miniconda3
1. clones MetaXcan GitHub repository, which contains S-PrediXcan
1. creates conda virtual environment with dependencies
1. downloads reference files, which include, for several tissue types,
    1. transcriptome prediction model databases
    1. SNP covariance matrices

This cell only needs to be run once

### Cell 2
Shows values that can be passed to the --reference option  
These correspond to transcriptome model databases and SNP covariance matrices that S-PrediXcan uses as reference  
Choose a tissue type that fits your input data  

### Cell 3
Runs S-PrediXcan  
Variables can be changed based on input file, output file, and reference model  
**Input File:** `POP_formatted_gtex_PHECODE.tsv` file that was created by running `table_format.R`  
**Output File:** Name of output csv file to be created  
**Reference:** model to use as reference; run `Cell 2` to see possible inputs for this option  