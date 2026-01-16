--------------
## Hardware Requirements

- HPC or workstation with sufficient RAM for large array datasets (≥ 1TB recommended for the option `make f3 MODEL=MNAME`). You will need > 2TB to run GLM and LME steps.
- For visualization, interactive usage of RStudio (desktop/server) is recommended.

## Software Requirements

- OS: Linux (tested on Rocky Linux 9.2 via Aqua HPC)
- R version: ≥4.4.0 (tested on 4.4.1)
- R packages (CRAN + Bioconductor):

--------------
## Project Structure
- The repository is organized to facilitate reproducible analysis, modular development, and HPC compatibility. 
- Below is an overview of the directory layout and the role of each file and folder:

```bash
DNAm_ArrayWorkflow/
├── data/                                   # Processed data outputs (per model)
│   ├── preprocessingMinfiEwasWater/
│   │   ├── idats/                          # Folder containing raw IDAT files
│   │   ├── pheno.csv                       # Phenotype file with sample metadata
│   │   └── 12864_2024_10027_MOESM8_ESM.csv # Cross-reactivity comparison reference
│   ├── model1/                             # Outputs specific to the first model
│   │   ├── preprocessingMinfiEwasWater/    # Preprocessed phenotype + QC from Minfi
│   │   ├── svaEnmix/                       # Surrogate variable analysis (batch correction)
│   │   ├── preprocessingPheno/             # Cleaned and merged phenotype files (T1, T2, T1T2)
│   │   ├── methylationGLM_T1/              # CpG-level GLM results (single timepoint)
│   │   ├── methylationGLMM_T1T2/           # Longitudinal LME results (T1 vs T2)
│   │   └── ...                             # Additional subfolders by model
│   ├── model2/
│   └── model3/
├── rData/                                  # Processed R objects (MSet, Beta, CN matrices, etc.)
├── logs/                                   # Logging output from script runs
├── figures/                                # QC plots and visualization output
├── results/                     # Output tables and summary statistics
├── reports/                                # Optional rendered reports (e.g., HTML, PDF)

```
--------------
## Running the Pipeline with Makefile and PBS

- This package supports automated execution of all major steps using a [`Makefile`](https://github.com/paulYRP/dnapipeR/blob/main/Makefile). 
- For high-performance computing (HPC) environments (QUT's Aqua cluster), the pipeline is compatible with PBS Pro job submission.

```bash
make all MODEL=model1
make status MODEL=model1
make clean MODEL=model1
```

**Submit via PBS (on Aqua HPC)**: 
To run the full pipeline in a high-performance environment as Aqua (QUT). 

```bash
qsub pipeline.pbs
```