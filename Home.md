# Design Document

## Overview
The All of Us research program is a longitudinal cohort study led by NIH (National Institutes of Health). The aim of this longitudinal study is to follow certain individuals over time to study their health throughout life (Bick et al. 2024). This program aims to collect and study up to one million people in the US to further biomedical research and understand disease (Bick et al. 2024). An essential component of All Of Us is the type of data they provide: whole-genome sequencing and genotyping data (Bick et al. 2024). Throughout medical research in humans, white males were the typical choice for clinical trials. This led to a lot of gaps in research for other groups, especially underrepresented groups like women and people of color. This lack of research for these groups led to assumptions about conditions and diseases causing improper treatment. One of All Of Us’s main goals is to create a diverse database so that medicine can be more personalized to a person's genetics and environment. All Of Us’s sample population includes people from all racial, ethnic, and socioeconomic backgrounds allowing for a well-rounded database. Due to the privacy of this personal information from hundreds of thousands of people, this data is accessible in All Of Us’s Cloud called the Workbench. This allows researchers to work with many personal patient data in a secure environment. This grants security on the participant's end but also is beneficial for the researcher. In research, more data can lead to more accurate discoveries due to the statistical power a larger dataset provides. This cloud is also favorable for its usefulness in collaboration, allowing teams to work on projects more efficiently.  The All Of Us program is useful for researchers because it provides access to large amounts of data, delivers unbiased data from all types of people allowing for the identification of health issues and genetic variants across various populations and groups, and it is a safe and secure method to do this research allowing for privacy for both participants and researchers in the cloud environment.

Bioinformatic tools are frequently applied to All of Us genome-wide association study (GWAS) summary statistics to visualize the loci and significant single nucleotide polymorphisms (SNPs) within the dataset and apply the data to identify omic associations with a diverse array of phenotypes. This enables researchers to identify potential therapeutic targets, advance precision medicine approaches, and improve the applicability of genomic research to diverse populations. Popular methods to visualize GWAS summary statistics include plotting Manhattan plots with the qqman R package (Turner, 2018) and plotting SNPs with Locuszoom (Boughton et al., 2021) to analyze linkage disequilibrium or perform fine-mapping of significant GWAS loci. S-PrediXcan (Barbeira et al., 2018) enables researchers to apply GWAS summary statistics and tissue expression reference panels to analyze the effects of gene expression on phenotypic variance. Together, these tools enable more comprehensive visualization and application of All of Us GWAS summary statistics.

Because any external bioinformatic tools must be used within the All of Us Researcher Workbench, a pipeline that uploads and applies such tools to All of Us GWAS summary statistics promotes easier accessibility and interpretation  of All of Us data. This project aims to develop an integrated and reproducible workflow that enables researchers to efficiently retrieve GWAS summary statistics, process the data using established bioinformatics tools, and generate meaningful visualizations and transcriptome-wide association analyses within the secure All Of Us cloud environment. By standardizing data retrieval, formatting, and analysis procedures, this pipeline will lower the technical barriers associated with working in the Workbench and allow for broader adaptations of All Of Us data in genomic research. Ultimately, this approach will facilitate more inclusive and comprehensive genetic studies furthering precision medicine initiatives and improving our understanding of genetic distributions amongst diverse populations.

### Citations
1. Andrew P Boughton, Ryan P Welch, Matthew Flickinger, Peter VandeHaar, Daniel Taliun, Gonçalo R Abecasis, Michael Boehnke, LocusZoom.js: interactive and embeddable visualization of genetic association study results, Bioinformatics, Volume 37, Issue 18, September 2021, Pages 3017–3018, https:/doi.org/10.1093/bioinformatics/btab186. 
1. Barbeira, A. N., Dickinson, S. P., Bonazzola, R., Zheng, J., Wheeler, H. E., Torres, J. M., Torstenson, E. S., Shah, K. P., Garcia, T., Edwards, T. L., Stahl, E. A., Huckins, L. M., GTEx Consortium, Nicolae, D. L., Cox, N. J., & Im, H. K. (2018). Exploring the phenotypic consequences of tissue specific gene expression variation inferred from GWAS summary statistics. Nature communications, 9(1), 1825. https://doi.org/10.1038/s41467-018-03621-1
1. Turner S (2018). “qqman: an R package for visualizing GWAS results using Q-Q and manhattan plots.” The Journal of Open Source Software. [doi:10.21105/joss.00731](https://doi.org/10.21105/joss.00731). 

## Context
A current issue with biomedical and health research is the lack of diversity in data, the limited access to comprehensive and varied data, and assuming that a treatment can work for every type of person. All Of Us can aid in solving this issue by creating a cloud-centric approach for accessing genomic and phenotypic data while enabling researchers to apply a variety of bioinformatic tools. To access this project, other researchers need to know that leveraging All Of Us GWAS summary statistics requires a secure cloud-based environment, proper tool integration, and standardized workflows to ensure reproducibility and ease of use. This project aims to develop a streamlined pipeline within the All Of Us Researcher Workbench that facilitates the extraction, visualization, and analysis of GWAS data for transcriptome-wide association studies (TWAS). By creating a structured workflow that incorporates established bioinformatics visualization tools (qqman & LocusZoomr) and association tools (S-PrediXcan) for TWAS analyses, this project will enhance data accessibility, promote reproducibility, and support researchers in identifying gene and trait associations across diverse populations. The outcome of this work will contribute to improving the applicability of genomic research to underrepresented groups, ultimately advancing precision medicine.

## Goals
* Develop a method to access and manipulate data from the All of Us cloud
* Develop a method to upload various software tools to the cloud. 
* Make a pipeline that can be easily downloaded, operated, and produce consistent results
* Provide thorough documentation of this pipeline, what its for, and how to use it on our GitHub. 

## Non-Goals
* Troubleshooting LocusZoom’s display of linkage disequilibrium patterns will not be prioritized
* Create covariate or reference files, therefore PrediXcan and the pipeline will only be applicable to phenotypes with existing and accessible data
* Improving cloud interface functionality

## Proposed Solution
### Steps
1. Retrieve GWAS summary statistics from All of Us cloud via a user entered phenotype accession number
1. Generate a Manhattan plot of GWAS summary statistics
   1. Install qqman R package into All of Us cloud
   1. Thin data set to less than 1000000 SNPs
   1. Format table for qqman input
   1. Generate final Manhattan plot with qqman R package
1. Plot significant GWAS loci
   1. Install LocusZoom R package into All of Us cloud
   1. Format GWAS summary statistics for LocusZoom input
   1. Use LocusZoomR to generate Manhattan plot
      1. Import any necessary linkage disequilibrium reference files
   1. Isolate most significant GWAS loci
   1. Identify and filter most significant SNPs to proceed with for further analysis
1. Run S-PrediXcan to generate TWAS summary statistics
   1. Install S-PrediXcan into All of Us cloud
   1. Perform S-PrediXcan analysis
      1. Import any necessary tissue expression reference files
1. Generate  a Manhattan plot of TWAS results
   1. Format S-PrediXcan output for qqman input
   1. Generate Manhattan plot with qqman R package

### Workflow
![](images/workflow.png)

### Importance of Tasks
1. Accessing All of Us cloud
1. Retrieving All of Us GWAS summary statistics
1. Uploading bioinformatic tools for use in the cloud in following order;
1.    qqman
1.    LocusZoom
1.    S-PrediXcan
1. Formatting All of Us data for import into bioinformatic tool
1. Retrieving correct output from each tool
1. Pipeline formation and streamlining 

