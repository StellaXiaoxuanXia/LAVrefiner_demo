# Expected output for LAVrefiner demo v2

These reference values describe the packaged chromosome 1–10 VNTR example and chromosome 1 expression phenotypes. They apply to the bundled Linux wheel and the workflow described in [README.md](README.md).

## 1. Tools and input

Reference environment

```text
Python 3.12.13
LAVrefiner 0.4.0
MAFFT 7.526 (bundled)
PLINK 1.9.0-b.7.7 64-bit
GCTA 1.94.4 Linux
VCF samples       731
Phenotypes      1,974
Phenotype samples 731
```

The reference command is `python run_pipeline.py --threads 4 --workers 4`. The [tool manifest](tool_manifest.json) identifies the exact Linux wheel by its SHA-256 checksum. Use the [v1 reference](https://github.com/StellaXiaoxuanXia/LAVrefiner_demo/blob/v1/EXPECTED_OUTPUT.md) for LAVrefiner v0.3.1.

## 2. Refinement and dosage

The run-all summary reports the following counts.

```text
Total variants                   43,918
INV count                        0
nLAV count                       32,999
Overlapping LAVs                 10,919
Total variant groups             4,383
Final rLAV count                 13,547
Overlapping LAVs percentage       24.86%
Mode                             TR-Aware
```

The denominator is 43,918 non-SNP input records. The dosage step processes 23,727 TR loci and writes two tables in `work/02_dosage/`.

- `VNTR.copy_number_exact.tsv` contains 15,448 data rows and supplies the copy-number values used in the analysis.
- `VNTR.motif_dosage_exact.tsv` contains 37,575 data rows.

Both tables omit rows with only zero or missing values. For a complex replacement fully inside a selected TR, the per-allele change is the ALT length minus the REF length, divided by the length of the first repeat unit and rounded to the nearest integer (ties to even). GRM construction excludes zero-variance features.

The overlap calculation includes the deletion anchor. Each of the 4,383 groups has one final alignment and one D matrix.

**Expected normalization warning.** The reference run retains 2,266 records in `nLAV.vcf` without refinement. These records are included in the nLAV count above.

## 3. PLINK and genetic relationship matrices

PLINK data sets, each with 731 samples

```text
LAV                          43,918
rLAV                         13,547
nLAV                         32,999
rLAV_nLAV                    46,546
```


Effective features in each genetic relationship matrix (GRM)

```text
LAV                          43,918
rLAV_nLAV                    46,546
VNTR_CN                      15,448
CN_rLAV_nLAV_pruned          23,673
```

## 4. Copy-number-based pruning

Each refined or non-overlapping variant is removed if its maximum squared correlation with a VNTR copy-number feature within ±1,000,000 bp exceeds 0.05.

Counts before pruning

```text
Chr1   CN=1,978   rLAV+nLAV=5,698
Chr2   CN=2,041   rLAV+nLAV=6,336
Chr3   CN=1,348   rLAV+nLAV=3,859
Chr4   CN=1,619   rLAV+nLAV=4,956
Chr5   CN=1,465   rLAV+nLAV=4,423
Chr6   CN=1,568   rLAV+nLAV=4,648
Chr7   CN=1,527   rLAV+nLAV=4,888
Chr8   CN=1,378   rLAV+nLAV=4,428
Chr9   CN=1,100   rLAV+nLAV=3,075
Chr10  CN=1,424   rLAV+nLAV=4,235
Before pruning  46,546
Removed         38,321
Retained        8,225
```

## 5. Heritability estimates

The workflow requests 7,896 GCTA restricted maximum likelihood (REML) fits. Each model is evaluated across 1,974 expression phenotypes. Mean_hsq is the mean across all valid phenotypes for that model in this run. The set of valid phenotypes can differ between models and software builds. N_valid counts finite estimates. A missing estimate is excluded from the mean.


Compare results/mean_hsq.tsv against the reference run.

```text
Model                     Mean_hsq              N_valid   N_total
LAV                       0.15327779310344827   1856      1974
rLAV_nLAV                 0.156353601936525     1859      1974
VNTR_CN                   0.15809937158176943   1865      1974
CN_rLAV_nLAV_pruned       0.1660416096372496    1847      1974
```

GCTA returned estimates for 7,427 of 7,896 fits. The other 469 fits did not meet the variance-component constraints and are excluded from the means. Check `results/summary_REML.tsv` and `results/reml/` for individual fit statuses and GCTA logs. Numerical results may depend on the software environment and the set of estimable fits. The final message is `PIPELINE COMPLETE`.
