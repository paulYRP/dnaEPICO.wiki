## Hardware Requirements

dnaEPICO can run on a workstation or an HPC cluster. Required resources depend on the number of samples, number of CpGs, statistical model, interaction terms, omnibus testing, and requested workers.

### Recommended starting resources

| Pipeline route | CPUs | Memory | Purpose |
|:---|---:|---:|:---|
| `make f3` | 8–16 | 100–256 GiB | Preprocessing, QC, SVA, and phenotype preparation |
| `make f4` | 16–32 | 256–512 GiB | Preprocessing and GLM |
| `make f3lme` | 32–64 | 400–512 GiB | Preprocessing and longitudinal LME |
| `make all` | 32–64 | 400–512 GiB | Complete GLM, LME, and report workflow |

These are planning ranges rather than fixed minimum requirements. Small datasets and test runs may require substantially fewer resources.

The current model implementation:

- Processes CpGs in bounded response blocks.
- Does not retain one complete native model object for every CpG.
- Treats `N_CORES` as a maximum.
- Can reduce the effective worker count according to available CPUs, memory, and workload.
- Saves one compact summary after each phenotype is completed.
- Can reuse a compatible completed phenotype summary when `RESUME_FROM_SUMMARY = TRUE`.

Memory and CPU use should be checked after the first complete run before selecting permanent HPC resources.

Additional hardware considerations:

- A 64-bit processor and operating system are required.
- GPU and FPGA resources are not required.
- Sufficient disk space is needed for IDAT files, preprocessing objects, methylation matrices, figures, workbooks, report assets, and logs.
- At least 100 GiB of free storage is a reasonable starting point for a full EPIC or EPICv2 project, but large cohorts may require more.
- RStudio is optional because the pipeline can run from the command line.
- A modern web browser is recommended for inspecting the generated Quarto report.

---

## Software Requirements

### Operating system

- Linux is recommended for the complete GNU Make and HPC workflow.
- The PBS examples are suitable for environments such as QUT’s Aqua cluster.
- Package functions and PSOCK parallel processing are also tested on Windows.
- The Make workflow requires a Unix-like command-line environment.

### R

- R version 4.4.0 or later.
- The same R installation and package library should be available on the login and compute nodes.

Confirm the R version with:

```bash
R --version
```

### Command-line software

The following command-line software is required:

- [GNU Make](https://www.gnu.org/software/make/)
- [Quarto command-line interface](https://quarto.org/docs/get-started/)
- Git when installing dnaEPICO from GitHub
- PBS Pro commands when submitting to a PBS-based HPC environment

Check the installations with:

```bash
make --version
quarto --version
git --version
```

### R packages

Install dnaEPICO and its declared dependencies using `BiocManager`:

```r
if (!requireNamespace("BiocManager", quietly = TRUE)) {
    install.packages("BiocManager")
}

BiocManager::install(
    "paulYRP/dnaEPICO",
    ask = FALSE,
    update = FALSE
)
```

Confirm the installation:

```r
library(dnaEPICO)

packageVersion("dnaEPICO")
BiocManager::valid()
```

Core dependencies include packages used for:

- Methylation-array processing: `minfi`, `ENmix`, and `wateRmelon`
- GLM analysis: `glm2`
- Mixed-effects analysis: `lme4`, `lmerTest`, and `nlme`
- Data handling and workbooks: `data.table` and `openxlsx`
- Figures: `ggplot2`, `ggrepel`, and `RColorBrewer`

Additional array-specific packages may be required.

For EPICv2 using the `20a1.hg38` annotation:

```r
BiocManager::install(c(
    "IlluminaHumanMethylationEPICv2manifest",
    "IlluminaHumanMethylationEPICv2anno.20a1.hg38"
))
```

Additional reference packages may be required for the selected cell-composition method.

Kenward–Roger omnibus tests require `pbkrtest`:

```r
install.packages("pbkrtest")
```

---

## Project Structure

The directory structure separates shared input files from model-specific outputs. This supports reproducible analyses and prevents outputs from different models from being mixed.

Only the phenotype file, IDAT files, optional probe-exclusion file, and `Makefile` need to be prepared manually. The remaining folders are created by the pipeline.

```text
Example/
├── Makefile
│
├── data/
│   ├── preprocessingMinfiEwasWater/
│   │   ├── idats/
│   │   │   ├── 2034567890_R01C01_Grn.idat
│   │   │   └── 2034567890_R01C01_Red.idat
│   │   ├── pheno.csv
│   │   └── 12864_2024_10027_MOESM8_ESM.csv
│   │
│   └── model1/
│       ├── preprocessingMinfiEwasWater/
│       │   └── phenoLC.csv
│       ├── svaEnmix/
│       │   └── .sva_complete
│       ├── preprocessingPheno/
│       │   ├── phenoT1.csv
│       │   ├── phenoT2.csv
│       │   └── phenoT1T2.csv
│       ├── methylationGLM/
│       │   └── annotatedGLM.xlsx
│       └── methylationLME/
│           └── annotatedLME.xlsx
│
├── rData/
│   └── model1/
│       ├── preprocessingMinfiEwasWater/
│       │   ├── objects/
│       │   ├── metrics/
│       │   └── qc/
│       ├── svaEnmix/
│       ├── preprocessingPheno/
│       │   └── mergeData/
│       │       ├── phenoBT1.RData
│       │       ├── phenoBT2.RData
│       │       └── phenoBT1T2.RData
│       ├── methylationGLM/
│       │   └── models/
│       │       └── PhenotypeSummaryGLM.rds
│       └── methylationLME/
│           └── models/
│               └── PhenotypeSummaryLME.rds
│
├── logs/
│   └── model1/
│       └── log files for each pipeline stage
│
├── figures/
│   └── model1/
│       ├── preprocessingMinfiEwasWater/
│       ├── svaEnmix/
│       ├── methylationGLM/
│       └── methylationLME/
│
├── results/
│   └── model1/
│       ├── cpgs/
│       └── summary/
│
└── reports/
    └── model1/
        ├── assets/
        │   └── results/
        │       ├── glm_results/
        │       │   ├── annotatedGLM.tsv.gz
        │       │   ├── annotatedGLM.report.tsv
        │       │   ├── annotatedGLM.metadata.tsv
        │       │   └── annotatedGLM.dictionary.tsv
        │       └── lme_results/
        │           ├── annotatedLME.tsv.gz
        │           ├── annotatedLME.report.tsv
        │           ├── annotatedLME.metadata.tsv
        │           └── annotatedLME.dictionary.tsv
        └── docs/
            └── index.html
```

### Important distinctions

- `data/preprocessingMinfiEwasWater/` contains the shared input files.
- `data/model1/` contains model-specific phenotype tables and workbooks.
- `rData/model1/` contains preprocessing objects, methylation matrices, merged modeling objects, and compact phenotype summaries.
- `results/model1/` contains text summaries and selected CpG results.
- `figures/model1/` contains quality-control and model diagnostic plots.
- `logs/model1/` contains the logs produced by each pipeline stage.
- `reports/model1/assets/results/` contains the TSV files used by the web report.
- `reports/model1/docs/index.html` is the main report page.
- The complete `reports/model1/` directory must remain together because the HTML report depends on its assets.

When `METHYLATION_SCALE` changes, the merged modeling object names also change:

- `beta` produces `phenoB*`
- `m` produces `phenoM*`
- `cn` produces `phenoCN*`

For example, a beta-value analysis using timepoints 1 and 2 produces:

```text
phenoBT1.RData
phenoBT2.RData
phenoBT1T2.RData
```

---

## Running the Pipeline with Makefile and PBS

dnaEPICO supports automated execution through its packaged [Makefile template](https://github.com/paulYRP/dnaEPICO/blob/devel/inst/extdata/make/Makefile.model.pipeline).

### Create the Makefile

Create a project Makefile from R:

```r
library(dnaEPICO)

extractMake(
    destDir = "/path/to/Example",
    overwrite = FALSE
)
```

If a Makefile already exists and should be replaced:

```r
extractMake(
    destDir = "/path/to/Example",
    overwrite = TRUE
)
```

Edit the exported Makefile so that the sample columns, phenotype variables, array annotation, timepoints, covariates, and model settings agree with the input data.

### Available commands

Run preprocessing, quality control, SVA, and phenotype preparation:

```bash
make f3 MODEL=model1
```

Run preprocessing and the GLM analysis:

```bash
make f4 MODEL=model1
```

Run preprocessing and the longitudinal LME analysis:

```bash
make f3lme MODEL=model1
```

Run the complete GLM, LME, and report workflow:

```bash
make all MODEL=model1
```

Check which expected outputs already exist:

```bash
make status MODEL=model1
```

Remove generated outputs for one model:

```bash
make clean MODEL=model1
```

`make clean` retains the shared raw IDAT and phenotype input directory.

### Multiple models

If the Makefile contains:

```make
MODELS = modelA modelB modelC
```

the following commands are available:

```bash
make f3_models
make f4_models
make f3lme_models
make models
```

Each model must have an appropriate `PHENO_FILE` entry in the per-model configuration section.

### Resuming model stages

The Makefile should contain:

```make
RESUME_FROM_SUMMARY = TRUE
```

When a compatible completed phenotype summary exists, dnaEPICO reuses it instead of fitting that phenotype again.

A summary is reused only when the input file and model configuration match the completed analysis.

An interrupted phenotype without a complete summary restarts from its first CpG.

---

## Submit via PBS

The following PBS script is an example for a full analysis. Queue names, modules, memory, wall time, and CPU allocations must be adapted to the local HPC environment.

Save the file as `pipeline.pbs`:

```bash
#!/bin/bash -l
#PBS -N dnaEPICO_model1
#PBS -q batch_name
#PBS -l select=1:ncpus=32:mem=512gb
#PBS -l walltime=48:00:00
#PBS -j oe

module purge
module load GCC/13.2.0
module load R/4.4.1

cd "$PBS_O_WORKDIR"

Rscript -e "library(dnaEPICO); print(packageVersion('dnaEPICO'))"
quarto --version

make all MODEL=model1 N_CORES=32
```

### PBS configuration

- `#PBS -N` defines the job name displayed in the queue.
- `#PBS -q` selects the queue.
- `#PBS -l select` requests the number of nodes, CPUs, and memory.
- `#PBS -l walltime` defines the maximum permitted runtime.
- `#PBS -j oe` combines standard output and error messages.
- `module purge` removes previously loaded software modules.
- `module load` loads the required compiler and R environment.
- `cd "$PBS_O_WORKDIR"` moves to the directory where the job was submitted.
- The R command confirms which dnaEPICO version is used on the compute node.
- `quarto --version` confirms that report generation is available.
- `make all MODEL=model1 N_CORES=32` runs the complete workflow with a maximum of 32 model workers.

The requested resources are examples rather than universal minimum requirements. They should be adjusted according to the cohort size, number of CpGs, model complexity, and observed resource use.

### Submit the job

```bash
qsub pipeline.pbs
```

### Monitor active jobs

```bash
qstat -u "$USER"
```

### Inspect a specific job

```bash
qstat -f JOB_ID
```

The value passed through `N_CORES` is a maximum. dnaEPICO can use fewer workers according to the scheduler allocation, available memory, and CpG workload.