## Overview
`locuszoomr` is an R package desigined to visualize genetic association results, typically from GWAS data, at a specific locus. It creates detailed, information rich plots showing how single-nucleotide polymorphisms (SNPs) are associate with a trait/phenotype across a genomic region of choice. The utilization of `locuszoomr` with *All of Us* in a script allows for ease of use data visulization of statistically significant SNPs when investigating specific phenotypes of choice, all the while being fully customizable.

## Features
*   Plots p-values of SNPs across a specific genomic locus and higlights a specificed index SNP. Displays detailed gene tracks associated with the locus and SNPs.
*   `locuszoomr` accesses Ensembl databases up to version 86 for *Homo sapiens*, which are available as individual packages loaded through Bioconductor. For simplicity, version 86 of the Ensembl database is used in the `locuszoomr` script, utilizing the `"EnsDb.Hsapiens.v86"` package. More up to date databases are avaiable through the `AnnotationHub` Bioconductor package.
*   Linkage disequilibrium (LD) information is available through `locuszoomr`. In order to access LD information, an access token must be obtained with the LDlink API, which will then be called using the `link_LD()` function.

##  Information on Running
To utilize the `locuszoomr` script, make sure all depencies are downloaded and all previous steps are completed. There are primarily two optional flags for the `locuszoomr` script:

| Flag | Description 
|-------------|-------|
| `--rsid` | Specify a index SNP rsID to plot. If one is not povided, the most statistically significant SNP will be chosen as the index SNP to plot. Example: `"rs12345"`  |
| `--token` | Specifiy a unique LD Link API user token to plot with LD information. If one is not provided, `locuszoomr` will continue to plot without the use of LD information.  |

# Output

The primary output of `locuszoomr` is a **locus plot**: a figure that visualizes **genetic association data** for a specific genomic region (locus). It integrates SNP p-values, gene models, and optionally, linkage disequilibrium (LD), all aligned along a genomic axis.

---
## Example
![download (1)](https://github.com/user-attachments/assets/f0214919-755e-4fee-a4b8-db7e7df5d0d1)

## Plot Components 

### 1. **X-axis: Genomic Coordinates**
- Represents the **base-pair positions** across a selected chromosome region.
- Can be centered on:
  - An **index SNP** (e.g., `rs123456`)
  - A **defined range**, usually bp start and end coordinates on chromosome (e.g., `c(20000000, 21000000)`)

---

### 2. **Y-axis: Association Significance**
- Displays **–log₁₀(p-value)** for each SNP:
  - Higher values = stronger statistical association.
- Each plotted point represents a **SNP** from your the phenotype GWAS summary statisitics dataset.

---

### 3. **Points: SNPs**
- Each point is a SNP, plotted by:
  - **X**: Genomic location
  - **Y**: –log10(p-value)
- The **index SNP** is typically:
  - **Highlighted** (e.g., in purple)
  - **Labeled**
- **LD coloring (optional)**:
  - SNPs can be colored based on **LD (r²)** with the index SNP.
  - Red = high LD, Blue = low LD.

---

### 4. **Gene Track**
- Shows **gene models** below the SNP plot using an Ensembl database (`EnsDb.Hsapiens.v86`).
- Includes:
  - Gene **names**
  - **Exons** (thick blocks)
  - **Introns** (connecting lines)
  - **Strand direction** (arrows)