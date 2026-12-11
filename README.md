### Clinicopathology × transcriptomics · tissue aging · meal timing and sleep

I work where the pathology report meets the RNA-seq count matrix: **endometrial carcinoma**,
the **WHO 2020 / ESGO–ESTRO–ESP molecular classification** (POLEmut · MMRd · p53abn · NSMP),
and what lies inside those classes once the class is held fixed.

```text
specimen  →  FIGO · grade · LVSI · MI · IHC (ER/PR/L1CAM/PD-L1) · ProMisE
          →  bulk RNA-seq  →  DESeq2  →  unsupervised states
          →  cell of origin (scRNA-seq)  →  TCGA / CPTAC  →  Cox, stratified by molecular class
```

**What I care about**

- Molecular-class-aware survival analysis: `strata(subtype)`, honest endpoints (OS vs PFS), C-index *increments*
- Confounders that hide in clinical cohorts: batch aliased with outcome, cold ischaemia time, indication bias
- Public cohort hygiene: TCGA survival fields, rebuilding TCGA molecular subtypes, GDC treatment records
- Reporting to **REMARK**: limitations written next to the result, not after it

**Toolbox**

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![Bioconductor](https://img.shields.io/badge/Bioconductor-1A81C2)
![DESeq2](https://img.shields.io/badge/DESeq2-6E4C9E)
![survival](https://img.shields.io/badge/survival%20·%20survminer-444)
![ComplexHeatmap](https://img.shields.io/badge/ComplexHeatmap-8E24AA)
![fgsea](https://img.shields.io/badge/clusterProfiler%20·%20fgsea-2E7D32)
![TCGAbiolinks](https://img.shields.io/badge/TCGAbiolinks-B71C1C)
![Seurat](https://img.shields.io/badge/Seurat%20·%20harmony-1F77B4)
![edgeR](https://img.shields.io/badge/edgeR%20·%20limma-5D4037)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![statsmodels](https://img.shields.io/badge/pandas%20·%20statsmodels%20·%20SciPy-0B5394)

**Current work**

| Project | Working title | Data |
|---|---|---|
| 🩺 Endometrial cancer | Transcriptomic heterogeneity within the molecular classes of endometrioid endometrial carcinoma | Bulk RNA-seq + clinicopathology; TCGA-UCEC, CPTAC, scRNA-seq |
| 🧬 Muscle aging | *Age-Associated Remodeling of the PGE2-Vascular Niche in Skeletal Muscle* | Single-cell and bulk transcriptomics of young vs aged mouse muscle |
| 🌙 Chrono-nutrition | *Resetting the Body Clock: Exploring the Effects of Time-Restricted Eating on Sleep Health in University Students* | Free-living cohort; 4-week baseline, then 4 weeks of 8-hour TRE; daily wearable sleep and nocturnal heart rate |

<sub>All three are manuscripts in preparation. Code is released on publication.</sub>
