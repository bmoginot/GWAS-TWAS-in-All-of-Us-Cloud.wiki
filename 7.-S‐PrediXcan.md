# Overview
S-PrediXcan is a python tool that imputes TWAS summary statistics from GWAS summary statistics. GWAS summary statistics are retrieved by `00wrapper.sh`, but they can also be obtained by running the `pull_data.py` and `table_format.R` scripts individually. This is detailed in [the Wiki](https://github.com/bmoginot/GWAS-TWAS-in-All-of-Us-Cloud/wiki/4.-Retrieve-Summary-Statistics). These data are compared against a transcriptome prediction model database and SNP covariance matrices. These files are downloaded by running the first cell of the S-PrediXcan wrapper. There are several databases that each correspond to a different tissue type. These can be listed by running the second cell of the wrapper. 

# How to Run S-PrediXcan
Open up the `05predixcan-wrapper` jupyter notebook.

## Cell 1
Runs a bash script that
* Downloads and initializes miniconda3
* Clones MetaXcan GitHub repository, which contains S-PrediXcan
* Creates conda virtual environment with dependencies
* Downloads reference files, which include, for several tissue types,
    * Transcriptome prediction model databases
    * SNP covariance matrices

### **This cell only needs to be run once**

## Cell 2
Shows values that can be passed to the --reference option  
These correspond to transcriptome model databases and SNP covariance matrices that S-PrediXcan uses as reference  
Choose a tissue type that fits your input data  

## Cell 3
Runs S-PrediXcan  
Variables can be changed based on input file, output file, and reference model  
* **Input File:** `POP_formatted_gtex_PHECODE.tsv` file that was created by running `table_format.R`
    * Input is assumed to be in gtex format, which corresponds with output from `table_format.R`
* **Output File:** Name of output csv file to be created  
* **Reference:** model to use as reference; run `Cell 2` to see possible inputs for this option  