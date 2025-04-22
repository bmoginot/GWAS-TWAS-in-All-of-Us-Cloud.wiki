## Pulling All of Us GWAS Summary Statistics from the cloud

**IMPORTANT: The Hail Genomic Analysis environment must be activated prior to opening terminal and running the pipeline**

To change environments select Jupyter Notebook Icon on the right tool bar, select Hail Genomic Analysis, click Next at the bottom of the pop-up

<img width="500" alt="Screenshot 2025-04-18 at 6 58 10 PM" src="https://github.com/user-attachments/assets/ebce78fe-f09c-4360-9504-87568d5cf04c" />

------------------------
**The following command will:**

`python3 ~/GWAS-TWAS-in-All-of-Us-Cloud/pull_data.py --phecode <phenotype_id> --pop <population_abbreviation>`
- Save the full GWAS Summary Statistics Hail Table to your All of Us workspace bucket [name: `POP_full_PHECODE.tsv`]
- Save a GWAS Summary Statistics Hail Table filtered with high p-value SNPs filtered out until the number of SNPs in the table is below 2 million [name: `POP_filtered_PHECODE.tsv`]
------------------------
**Population Abbreviation Options**
- META (combination of available populations)
- AFR (African Ancestry)
- AMR (Admixed American ancestry)
- EAS (East Asian ancestry)
- EUR (European ancestry)
- MID (Middle Eastern ancestry)
- SAS (South Asian ancestry)
------------------------
**Phenotype ID Options**

This pipeline accommodates both Phecode and PhecodeX accession numbers

List of available phenotype accession numbers: https://docs.google.com/spreadsheets/d/e/2PACX-1vT6SQhuX1xO-f2SOg7m5UoPmapKI3lnSb7xYRt9Vn6bYvaFevz16Ou2gsPfQPnjvJZ_DczJhOdfsKfg/pub?output=xlsx

To check if a phecode/phecodeX is available for a population of interest, use the following in command in the terminal:

`gsutil -u $GOOGLE_PROJECT ls gs://fc-aou-datasets-controlled/AllxAll/v1/ht/ACAF/{pop}/phenotype_{phecode}_ACAF_results.ht`

To view all available phecode/phecodeX for a population of interest, use the following command in the terminal:

`gsutil -u $GOOGLE_PROJECT ls gs://fc-aou-datasets-controlled/AllxAll/v1/ht/ACAF/{pop}/`

## Formatting All of Us GWAS Summary Statistics for qqman, locuszoomr, and S-PrediXcan input

**The following command will:**

`Rscript ~/GWAS-TWAS-in-All-of-Us-Cloud/table_format.R --phecode <phenotype_id> --pop <population_abbreviation>`
- Save a GWAS Summary Statistics filtered to only include SNPs included in GTEx models to your All of Us workspace bucket for S-PrediXcan input [name: `POP_formatted_gtex_PHECODE.tsv`]
- Save a GWAS Summary Statistics merged with rsIDs to your All of Us workspace bucket for qqman and locuszoomr input [name: `POP_formatted_filtered_PHECODE.tsv`]

*Note 1:* Within command 7 of the table formatting script, `/GWAS-TWAS-in-All-of-Us-Cloud/predixcan_models_varids-effallele.txt.gz` is used as the reference file for SNPs included in the GTEx models and is included in this GitHub repository. Prior to performing analysis, confirm this SNP file aligns with new releases of GTEx models.

https://github.com/idgregga7100/AoU_to_PrediXcan/tree/main can be followed to create updated files.

*Note 2:* The file used as reference for rsIDs is for Genome Reference Consortium Human Build 38 to align with the v8 All of Us release

