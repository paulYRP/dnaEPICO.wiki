## Getting Started

Place your inputs exactly as the following:

```
DNAm_ArrayWorkflow/
└─ data/
   └─ preprocessingMinfiEwasWater/
      ├─ idats/          # All raw .idat files (both *Red.idat and *Grn.idat)
      └─ pheno.csv       # Sample (phenotype) table
```
### Minimal columns in **pheno.csv**

* `SID` — unique ID per sample.
* `Basename` — must match the IDAT mapping.
* `Sentrix_ID` — slide ID (e.g., `2034567890`).
* `Sentrix_Position` — array position (e.g., `R01C01`).
* Basic covariates used in models: `Sex`, `Age`, `Timepoint`.

### Raw methylation data (**IDATs**)

* Idat files (e.g., `2034567890_R01C01_Red.idat` and `2034567890_R01C01_Grn.idat`) in `data/preprocessingMinfiEwasWater/idats/`.

**Step 1 — Clone repository**

```bash
git clone https://github.com/n10962646/DNAm_ArrayWorkflow.git
cd DNAm_ArrayWorkflow
```
⚠️ **After Step 1, you may proceed directly to Step 2, 3, or 4 depending on your output needs.**

**Step 2 — Preprocess + QC (objects + beta/M + cells + SVA + clock files)**

```bash
make -j1 f3
```

Runs the first three stages and produces:

* Beta/M matrices
* Core R objects (e.g., RGSet/MSet)
* Cell composition estimates
* SVA report
* Epigenetic clock–ready files

**Step 3 — Cross-sectional GLM**

```bash
make -j1 f4
```

Generates `matrices + objects + annotatedGLM.csv`, adding gene/region context to significant CpGs (columns like `IlmnID`, `Name`, `chr`, `pos`, `UCSC_RefGene_Group`, etc.). 

```bash
  | IlmnID             | Phenotype1P.Value | Phenotype2P.Value | Phenotype3P.Value | Phenotype4P.Value | Phenotype5P.Value | Phenotype6P.Value | Phenotype7P.Value | Name               | chr   | pos       | UCSC_RefGene_Group                           | UCSC_RefGene_Name         | Relation_to_Island | GencodeV41_Group                     |
  |--------------------|------------------------|----------------------|---------------------|-------------------------|--------------------------|------------------------|--------------------------|--------------------|-------|-----------|-----------------------------------------------|----------------------------|---------------------|--------------------------------------|
  | cgXXXXXXXX_TC21    |                        |                      |                     |                         |                          |                        |                          | cgXXXXXXXX_TC21    | chrX  | ######### | TSS1500;Exon1;5UTR;...                      | RBL2;RBL2;...              | Shore / OpenSea     | exon_1;TSS1500;...                    |
  ``` 

**Step 4 — Longitudinal (LME)**

```bash
make -j1 f3lme
```

Produces `matrices + objects + annotatedLME.csv` for longitudinal effects.

 ```bash
  | IlmnID             | Phenotype1_Timepoint3_P.Value | Phenotype2_Timepoint3_P.Value | Phenotype3_Timepoint3_P.Value | Phenotype4_Timepoint3_P.Value | Phenotype5_Timepoint3_P.Value | Phenotype6_Timepoint3_P.Value | Phenotype7_Timepoint3_P.Value | Name               | chr   | pos       | UCSC_RefGene_Group                           | UCSC_RefGene_Name         | Relation_to_Island | GencodeV41_Group                     |
  |--------------------|------------------------|----------------------|---------------------|-------------------------|--------------------------|------------------------|--------------------------|--------------------|-------|-----------|-----------------------------------------------|----------------------------|---------------------|--------------------------------------|
  | cgXXXXXXXX_TC21    |                        |                      |                     |                         |                          |                        |                          | cgXXXXXXXX_TC21    | chrX  | ######### | TSS1500;Exon1;5UTR;...                      | RBL2;RBL2;...              | Shore / OpenSea     | exon_1;TSS1500;...                    |
  ```

📑 **Report generation**

Running `make` will always produce an updated PDF report (`DNA.pdf`) that summarises all steps completed.