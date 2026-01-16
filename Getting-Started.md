### **Step 1: Install Packages**

```r
# Install and load required packages
instalload <- function(cran, bioc, github = NULL) {
  pkgs_cran <- cran[!(cran %in% installed.packages()[, "Package"])]
  if (length(pkgs_cran) > 0) {
    install.packages(pkgs_cran, dependencies = T)
  }
  
  if (!requireNamespace("BiocManager", quietly = T)) 
          install.packages("BiocManager")
  pkgs_bioc <- bioc[!(bioc %in% installed.packages()[, "Package"])]
  if (length(pkgs_bioc) > 0) {
    BiocManager::install(pkgs_bioc, ask = F)
  }

  if (!is.null(github)) {
    if (!requireNamespace("devtools", quietly = T))
      install.packages("devtools")
    
    for (repo in github) {
      pkg_name <- basename(repo)
      if (!pkg_name %in% installed.packages()[, "Package"]) {
        devtools::install_github(repo, quiet = T)
      }
    }

  pkgs <- c(cran, bioc, if (!is.null(github)) basename(github))
  invisible(lapply(pkgs, require, character.only = T))
  
  cat("Packages are installed and loaded successfully.\n")
  }
}

# CRAN & Bioconductor packages
cran <- c("rstudioapi", "memoise", "knitr", "RColorBrewer", "stringr", "rmarkdown",
          "gridExtra", "ggplot2", "dplyr", "glm2", "e1071", "Amelia",
          "naniar", "misty", "mvnmle", "VIM", "miceRanger", "mice", "ggmice",
          "missForest", "skimr", "lme4", "lmerTest", "tidyr", "pheatmap")

bioc <- c("minfi", "IlluminaHumanMethylationEPICv2anno.20a1.hg38", 
          "IlluminaHumanMethylationEPICv2manifest", "limma", "missMethyl", 
          "Gviz", "DMRcate", "ENmix", "wateRmelon", "FDb.InfiniumMethylation.hg19")

github <- c("hhhh5/ewastools")

instalload(cran, bioc, github)
```

### **Step 2: Install dnapipeR**

```bash
devtools::install_github("paulYRP/dnapipeR"

```
### **Step 3: Data Structure**

Place your inputs exactly as the following:

```bash
Example/
├── data/                                   # Processed data outputs (per model)
│   ├── preprocessingMinfiEwasWater/
│   │   ├── idats/                          # Folder containing raw IDAT files
│   │   ├── pheno.csv                       # Phenotype file with sample metadata
│   │   └── 12864_2024_10027_MOESM8_ESM.csv # Cross-reactivity comparison reference
│   ├── Makefile                            # Arguments 

```

🔗 [**Makefile**](https://github.com/paulYRP/dnapipeR/blob/main/Makefile)

**Minimal columns in `pheno.csv`**

* `SID` — unique ID per sample.
* `Basename` — must match the IDAT mapping.
* `Sentrix_ID` — slide ID (e.g., `2034567890`).
* `Sentrix_Position` — array position (e.g., `R01C01`).
* `Timepoint` — single or multiple timepoints (1, 2, 3)
* Basic covariates used in models: `Sex`, `Age`, `Timepoint`.

**You can download the list of off-target cross-hybridisation sites for EPICv2 probes from [`12864_2024_10027_MOESM8_ESM.csv`](https://springernature.figshare.com/articles/dataset/Additional_file_8_of_Characterisation_and_reproducibility_of_the_HumanMethylationEPIC_v2_0_BeadChip_for_DNA_methylation_profiling/26689706?file=48531323)**.

**Raw methylation data (`IDATs`)**

* Idat files (e.g., `2034567890_R01C01_Red.idat` and `2034567890_R01C01_Grn.idat`) in `data/preprocessingMinfiEwasWater/idats/`.

### **Step 4: Makefile Update**

- You need to create your own Makefile or download and adjust all the arguments inside of the [`Makefile`](https://github.com/paulYRP/dnapipeR/blob/main/Makefile) based on your **file, variable and phenotype names**. 
- It is optional to adjust the defult thresholds (e.g., `--pvalThreshold`, `--mafThreshold` in *Step 1*) as they are already allign with the literature.
- You can see the full command-line arguments in the R files with the following:

```r
library(dnapipeR)
ls("package:dnapipeR")
?dnamReport # Example

```

### **Step 5: Run Makefile**

⚠️ **After making the changes in the [`Makefile`](https://github.com/paulYRP/dnapipeR/blob/main/Makefile), you can choose among the following steps depending on your output needs.**

#### **Step 6: Preprocess + QC (objects + beta/M + cells + SVA + clock files)**

```bash
make f3 MODEL=model1
```

Runs the first three stages and produces:

* Beta/M matrices
* Core R objects (e.g., RGSet/MSet)
* Cell composition estimates
* SVA report
* Epigenetic clock–ready files

#### **Step 5: Include  [Generalized Linear Model](https://cran.r-project.org/web/packages/glm2/glm2.pdf)**

```bash
make f4 MODEL=model1
```

Generates `matrices + objects + annotatedGLM.csv`, adding gene/region context to significant CpGs (columns like `IlmnID`, `Name`, `chr`, `pos`, `UCSC_RefGene_Group`, etc.). 

```bash
  | IlmnID             | Phenotype1P.Value | Phenotype2P.Value | Phenotype3P.Value | Phenotype4P.Value | Phenotype5P.Value | Phenotype6P.Value | Phenotype7P.Value | Name               | chr   | pos       | UCSC_RefGene_Group                           | UCSC_RefGene_Name         | Relation_to_Island | GencodeV41_Group                     |
  |--------------------|------------------------|----------------------|---------------------|-------------------------|--------------------------|------------------------|--------------------------|--------------------|-------|-----------|-----------------------------------------------|----------------------------|---------------------|--------------------------------------|
  | cgXXXXXXXX_TC21    |                        |                      |                     |                         |                          |                        |                          | cgXXXXXXXX_TC21    | chrX  | ######### | TSS1500;Exon1;5UTR;...                      | RBL2;RBL2;...              | Shore / OpenSea     | exon_1;TSS1500;...                    |
  ``` 

#### **Step 6: Include [Linear Mixed-Effects Model](https://cran.r-project.org/web/packages/lme4/lme4.pdf)**

```bash
make f3lme MODEL=model1
```

Produces `matrices + objects + annotatedLME.csv` for longitudinal effects.

 ```bash
  | IlmnID             | Phenotype1_Timepoint3_P.Value | Phenotype2_Timepoint3_P.Value | Phenotype3_Timepoint3_P.Value | Phenotype4_Timepoint3_P.Value | Phenotype5_Timepoint3_P.Value | Phenotype6_Timepoint3_P.Value | Phenotype7_Timepoint3_P.Value | Name               | chr   | pos       | UCSC_RefGene_Group                           | UCSC_RefGene_Name         | Relation_to_Island | GencodeV41_Group                     |
  |--------------------|------------------------|----------------------|---------------------|-------------------------|--------------------------|------------------------|--------------------------|--------------------|-------|-----------|-----------------------------------------------|----------------------------|---------------------|--------------------------------------|
  | cgXXXXXXXX_TC21    |                        |                      |                     |                         |                          |                        |                          | cgXXXXXXXX_TC21    | chrX  | ######### | TSS1500;Exon1;5UTR;...                      | RBL2;RBL2;...              | Shore / OpenSea     | exon_1;TSS1500;...                    |
  ```

📑 **Report generation**

Running `make` will always produce an updated PDF report (`DNA.pdf`) that summarises all steps completed.

---
### Cluster / HPC Option

This pipeline can be executed on a `High-Performance Computing (HPC)` such as **Aqua (QUT)** using a PBS job.
Below is an example configuration file `pipeline.pbs` that can be adapted to any project at QUT:

```bash
#!/bin/bash -l
#PBS -N Example
#PBS -q batch_name
#PBS -l select=1:ncpus=64:mem=5000gb
#PBS -l walltime=48:00:00
#PBS -j oe

module purge
module load GCC/13.2.0
module load R/4.4.1

cd $PBS_O_WORKDIR
make all MODEL=model1
```

#### **Description**

* `#PBS -N`: Job name displayed in the queue
* `#PBS -q`: Queue or partition name 
* `#PBS -l select`: Number of nodes, CPUs, and memory allocated (2T: make -j1 f3, 5T for others)
* `#PBS -l walltime`: Maximum job runtime
* `#PBS -j oe`: Joins standard output and error logs
* `module load`: Loads required modules for compilation and R execution
* `cd $PBS_O_WORKDIR`: Moves to the directory where the job was submitted
* `make all MODEL=model1`: Executes all steps in the pipeline (make f3 MODEL=model1, others).

#### **Usage**

1. Submit your job to the cluster using:

```bash
qsub pipeline.pbs
```
2. Monitor job progress:

```bash
qstat -u $USER
```