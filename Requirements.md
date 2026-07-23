<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Hardware Requirements</h2><p>dnaEPICO can run on a workstation or an HPC cluster. Required resources depend on the number of samples, number of CpGs, statistical model, interaction terms, omnibus testing, and requested workers.</p><h3>Recommended starting resources</h3><div><div>
Pipeline route | CPUs | Memory | Main purpose
-- | -- | -- | --
make f3 | 8–16 | 100–256 GiB | Preprocessing, QC, SVA, and phenotype preparation
make f4 | 16–32 | 256–512 GiB | Preprocessing and CpG-wise GLM
make f3lme | 32–64 | 400–512 GiB | Preprocessing and longitudinal LME
make all | 32–64 | 400–512 GiB | Complete GLM, LME, and reporting workflow

</div></div><p>These are planning ranges rather than fixed minimum requirements. Small datasets and test runs may require substantially less memory.</p><p>The current model implementation:</p><ul><li>Processes CpGs in bounded response blocks.</li><li>Does not retain one complete native model object for every CpG.</li><li>Treats <code>N_CORES</code> as a maximum.</li><li>Can reduce the effective worker count according to available CPUs, memory, and workload.</li><li>Saves one compact summary after each phenotype is completed.</li></ul><p>Memory and CPU use should be checked after the first complete run before selecting permanent HPC resources.</p><p>Additional hardware considerations:</p><ul><li>A 64-bit processor and operating system are required.</li><li>GPU and FPGA resources are not required.</li><li>Sufficient disk space is needed for IDAT files, preprocessing objects, methylation matrices, figures, workbooks, report assets, and logs.</li><li>At least 100 GiB of free storage is a reasonable starting point for a full EPIC or EPICv2 project, but large cohorts may require more.</li><li>RStudio is optional. The pipeline can run entirely from the command line.</li><li>A modern web browser is recommended for inspecting the generated Quarto report.</li></ul><hr><h2>Software Requirements</h2><h3>Operating system</h3><ul><li>Linux is recommended for the complete GNU Make and HPC workflow.</li><li>The PBS examples are suitable for environments such as QUT’s Aqua cluster.</li><li>Package functions and PSOCK parallel processing are also tested on Windows.</li><li>The Make workflow requires a Unix-like command-line environment.</li></ul><h3>R</h3><ul><li>R version 4.4.0 or later.</li><li>The same R installation and package library should be available on the login and compute nodes.</li></ul><p>Confirm the R version with:</p><pre><code>R --version</code></pre><h3>Command-line software</h3><p>The following software is required:</p><ul><li><a href="https://www.gnu.org/software/make/"><span><span>GNU Make</span></span></a></li><li><a href="https://quarto.org/docs/get-started/"><span><span>Quarto command-line interface</span></span></a></li><li>Git when installing dnaEPICO from GitHub</li><li>PBS Pro commands when submitting to a PBS-based HPC environment</li></ul><p>Check the installations with:</p><pre><code>make --version
quarto --version
git --version</code></pre><h3>R packages</h3><p>Install dnaEPICO and its declared dependencies using <code>BiocManager</code>:</p><pre><code>if (!requireNamespace("BiocManager", quietly = TRUE)) {
    install.packages("BiocManager")
}

BiocManager::install(
    "paulYRP/dnaEPICO",
    ask = FALSE,
    update = FALSE
)</code></pre><p>Confirm the installation:</p><pre><code>library(dnaEPICO)

packageVersion("dnaEPICO")
BiocManager::valid()</code></pre><p>Core dependencies include packages used for:</p><ul><li>Methylation-array processing: <code>minfi</code>, <code>ENmix</code>, and <code>wateRmelon</code></li><li>GLM analysis: <code>glm2</code></li><li>Mixed-effects analysis: <code>lme4</code>, <code>lmerTest</code>, and <code>nlme</code></li><li>Data handling and workbooks: <code>data.table</code> and <code>openxlsx</code></li><li>Figures: <code>ggplot2</code>, <code>ggrepel</code>, and <code>RColorBrewer</code></li></ul><p>Additional array-specific packages may be required. For EPICv2 with the <code>20a1.hg38</code> annotation:</p><pre><code>BiocManager::install(c(
    "IlluminaHumanMethylationEPICv2manifest",
    "IlluminaHumanMethylationEPICv2anno.20a1.hg38"
))</code></pre><p>Additional reference packages may be required for the selected cell-composition method. Kenward–Roger omnibus tests require <code>pbkrtest</code>:</p><pre><code>install.packages("pbkrtest")</code></pre><hr><h2>Project Structure</h2><p>The directory structure separates shared input files from model-specific outputs. This supports reproducible analyses and prevents outputs from different models from being mixed.</p><p>Only the phenotype file, IDAT files, optional probe-exclusion file, and <code>Makefile</code> need to be prepared manually. The remaining folders are created by the pipeline.</p><pre><code>Example/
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
            └── index.html</code></pre><h3>Important distinctions</h3><ul><li><code>data/preprocessingMinfiEwasWater/</code> contains shared input files.</li><li><code>data/model1/</code> contains model-specific tables and workbooks.</li><li><code>rData/model1/</code> contains R objects and compact model summaries.</li><li><code>results/model1/</code> contains text summaries and selected CpG results.</li><li><code>reports/model1/assets/results/</code> contains the TSV files used by the web report.</li><li><code>reports/model1/docs/index.html</code> is the main report page.</li><li>The complete <code>reports/model1</code> folder must remain together because the HTML report depends on its assets.</li></ul><p>When <code>METHYLATION_SCALE</code> changes, merged object names also change:</p><ul><li><code>beta</code> produces <code>phenoB*</code></li><li><code>m</code> produces <code>phenoM*</code></li><li><code>cn</code> produces <code>phenoCN*</code></li></ul><hr><h2>Running the Pipeline with Makefile and PBS</h2><p>dnaEPICO supports automated execution through its packaged <a href="https://github.com/paulYRP/dnaEPICO/blob/devel/inst/extdata/make/Makefile.model.pipeline"><span><span>Makefile template</span></span></a>.</p><p>Create a project Makefile from R:</p><pre><code>library(dnaEPICO)

extractMake(
    destDir = "/path/to/Example",
    overwrite = FALSE
)</code></pre><p>Edit the exported Makefile so that the sample columns, phenotype variables, array annotation, timepoints, covariates, and model settings agree with the input data.</p><h3>Available commands</h3><p>Run preprocessing, QC, SVA, and phenotype preparation:</p><pre><code>make f3 MODEL=model1</code></pre><p>Add the GLM analysis:</p><pre><code>make f4 MODEL=model1</code></pre><p>Run preprocessing and the longitudinal LME analysis:</p><pre><code>make f3lme MODEL=model1</code></pre><p>Run the complete workflow:</p><pre><code>make all MODEL=model1</code></pre><p>Check which outputs already exist:</p><pre><code>make status MODEL=model1</code></pre><p>Remove generated files for one model:</p><pre><code>make clean MODEL=model1</code></pre><p><code>make clean</code> retains the shared raw IDAT and phenotype input directory.</p><h3>Resuming model stages</h3><p>The Makefile should contain:</p><pre><code>RESUME_FROM_SUMMARY = TRUE</code></pre><p>When a compatible completed phenotype summary exists, dnaEPICO reuses it instead of fitting that phenotype again.</p><p>An interrupted phenotype without a complete summary restarts from its first CpG.</p><hr><h2>Submit via PBS</h2><p>The following PBS script is an example for a full analysis. Queue names, modules, memory, wall time, and CPU allocations must be adapted to the local HPC environment.</p><p>Save the file as <code>pipeline.pbs</code>:</p><pre><code>#!/bin/bash -l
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

make all MODEL=model1 N_CORES=32</code></pre><p>Submit the job:</p><pre><code>qsub pipeline.pbs</code></pre><p>Monitor active jobs:</p><pre><code>qstat -u "$USER"</code></pre><p>Inspect detailed job information:</p><pre><code>qstat -f JOB_ID</code></pre><p>The value passed through <code>N_CORES</code> is a maximum. dnaEPICO can use fewer workers according to the available memory, scheduler allocation, and CpG workload.</p><p>After the first completed run, use the recorded peak memory and CPU utilisation to select resources for later analyses. Fixed recommendations such as requiring several terabytes for every GLM or LME run are no longer appropriate because memory use now depends on the worker cap and bounded CpG processing.</p></body></html><!--EndFragment-->
</body>
</html>## Hardware Requirements

dnaEPICO can run on a workstation or an HPC cluster. Required resources depend on the number of samples, number of CpGs, statistical model, interaction terms, omnibus testing, and requested workers.

### Recommended starting resources

| Pipeline route | CPUs | Memory | Main purpose |
|---|---:|---:|---|
| `make f3` | 8–16 | 100–256 GiB | Preprocessing, QC, SVA, and phenotype preparation |
| `make f4` | 16–32 | 256–512 GiB | Preprocessing and CpG-wise GLM |
| `make f3lme` | 32–64 | 400–512 GiB | Preprocessing and longitudinal LME |
| `make all` | 32–64 | 400–512 GiB | Complete GLM, LME, and reporting workflow |

These are planning ranges rather than fixed minimum requirements. Small datasets and test runs may require substantially less memory.

The current model implementation:

- Processes CpGs in bounded response blocks.
- Does not retain one complete native model object for every CpG.
- Treats `N_CORES` as a maximum.
- Can reduce the effective worker count according to available CPUs, memory, and workload.
- Saves one compact summary after each phenotype is completed.

Memory and CPU use should be checked after the first complete run before selecting permanent HPC resources.

Additional hardware considerations:

- A 64-bit processor and operating system are required.
- GPU and FPGA resources are not required.
- Sufficient disk space is needed for IDAT files, preprocessing objects, methylation matrices, figures, workbooks, report assets, and logs.
- At least 100 GiB of free storage is a reasonable starting point for a full EPIC or EPICv2 project, but large cohorts may require more.
- RStudio is optional. The pipeline can run entirely from the command line.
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

The following software is required:

- [[GNU Make](https://www.gnu.org/software/make/)](https://www.gnu.org/software/make/)
- [[Quarto command-line interface](https://quarto.org/docs/get-started/)](https://quarto.org/docs/get-started/)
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

Additional array-specific packages may be required. For EPICv2 with the `20a1.hg38` annotation:

```r
BiocManager::install(c(
    "IlluminaHumanMethylationEPICv2manifest",
    "IlluminaHumanMethylationEPICv2anno.20a1.hg38"
))
```

Additional reference packages may be required for the selected cell-composition method. Kenward–Roger omnibus tests require `pbkrtest`:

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

- `data/preprocessingMinfiEwasWater/` contains shared input files.
- `data/model1/` contains model-specific tables and workbooks.
- `rData/model1/` contains R objects and compact model summaries.
- `results/model1/` contains text summaries and selected CpG results.
- `reports/model1/assets/results/` contains the TSV files used by the web report.
- `reports/model1/docs/index.html` is the main report page.
- The complete `reports/model1` folder must remain together because the HTML report depends on its assets.

When `METHYLATION_SCALE` changes, merged object names also change:

- `beta` produces `phenoB*`
- `m` produces `phenoM*`
- `cn` produces `phenoCN*`

---

## Running the Pipeline with Makefile and PBS

dnaEPICO supports automated execution through its packaged [[Makefile template](https://github.com/paulYRP/dnaEPICO/blob/devel/inst/extdata/make/Makefile.model.pipeline)](https://github.com/paulYRP/dnaEPICO/blob/devel/inst/extdata/make/Makefile.model.pipeline).

Create a project Makefile from R:

```r
library(dnaEPICO)

extractMake(
    destDir = "/path/to/Example",
    overwrite = FALSE
)
```

Edit the exported Makefile so that the sample columns, phenotype variables, array annotation, timepoints, covariates, and model settings agree with the input data.

### Available commands

Run preprocessing, QC, SVA, and phenotype preparation:

```bash
make f3 MODEL=model1
```

Add the GLM analysis:

```bash
make f4 MODEL=model1
```

Run preprocessing and the longitudinal LME analysis:

```bash
make f3lme MODEL=model1
```

Run the complete workflow:

```bash
make all MODEL=model1
```

Check which outputs already exist:

```bash
make status MODEL=model1
```

Remove generated files for one model:

```bash
make clean MODEL=model1
```

`make clean` retains the shared raw IDAT and phenotype input directory.

### Resuming model stages

The Makefile should contain:

```make
RESUME_FROM_SUMMARY = TRUE
```

When a compatible completed phenotype summary exists, dnaEPICO reuses it instead of fitting that phenotype again.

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

Submit the job:

```bash
qsub pipeline.pbs
```

Monitor active jobs:

```bash
qstat -u "$USER"
```

Inspect detailed job information:

```bash
qstat -f JOB_ID
```

The value passed through `N_CORES` is a maximum. dnaEPICO can use fewer workers according to the available memory, scheduler allocation, and CpG workload.

After the first completed run, use the recorded peak memory and CPU utilisation to select resources for later analyses. Fixed recommendations such as requiring several terabytes for every GLM or LME run are no longer appropriate because memory use now depends on the worker cap and bounded CpG processing.