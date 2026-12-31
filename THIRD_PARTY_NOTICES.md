# Software licenses and data sources

The [demo license](LICENSE) covers the original demo scripts, including `run_pipeline.py` and `pipeline/`. Each bundled tool and data resource retains its own terms.

## Software

### PLINK 1.9

`bin/plink` is the unmodified Linux x86-64 executable from the [22 October 2024 release](https://s3.amazonaws.com/plink1-assets/plink_linux_x86_64_20241022.zip), version 1.9.0-b.7.7. Copyright © 2005–2024 Shaun Purcell and Christopher Chang.

- [GNU General Public License v3](licenses/PLINK-GPL-3.0.txt)
- [PLINK 1.9 source and build files](https://github.com/chrchang/plink-ng/tree/8bf44299e6eed58f3ebd27f7e28cead11b814785/1.9) · [Download the source snapshot](https://github.com/chrchang/plink-ng/archive/8bf44299e6eed58f3ebd27f7e28cead11b814785.zip) and open the `1.9/` directory.

### GCTA 1.94.4

The [GCTA download page](https://yanglab.westlake.edu.cn/software/gcta/#Download) specifies the [MIT license](licenses/GCTA-MIT.txt) for the executable. This demo supplies the Linux executable as `bin/gcta64`. The [upstream source repository](https://github.com/JianYang-Lab/GCTA) describes the terms for its source code.

### LAVrefiner 0.4.0 and MAFFT 7.526

The Linux wheel includes the [LAVrefiner MIT license](https://github.com/StellaXiaoxuanXia/LAVrefiner/blob/v0.4.0/LICENSE) in its `.dist-info/licenses/` directory. MAFFT uses the [upstream portable launcher](https://mafft.cbrc.jp/alignment/software/linuxportable.html) and 32 C executables from [conda-forge](https://anaconda.org/conda-forge/mafft/files?version=7.526) (`linux-64/mafft-7.526-h4bc722e_0.conda`). These executables link dynamically to the system GNU C Library.

The wheel carries the [upstream MAFFT license](https://mafft.cbrc.jp/alignment/software/license.txt) in `LAVrefiner/vendor/mafft/LICENSE.txt`. The same directory contains `LICENSE.conda-forge-MAFFT.txt` from the conda-forge package and `MAFFT-NOTICES.txt` with the Go and GNU C Library notices. The optional DASH client is included but unused by this demo.

## Data

- **Reference genome.** The T2T Consortium's [T2T-CHM13 v2.0](https://github.com/marbl/CHM13#data-reuse-and-license) assembly (GCA_009914755.4, CC0) supplies the reference sequence for chromosomes 1–10. Chromosome labels follow the demo VCF.
- **Tandem repeats.** Bida Gu and Mark Chaisson, [TRcompDB v1.0](https://doi.org/10.5281/zenodo.13263615), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The demo uses a sites-only version of the T2T-CHM13 original-motif VCF for the selected chromosomes.
- **Variants.** The demo uses a filtered subset of variants in variable number tandem repeat regions on chromosomes 1–10. See the [HGSVC3 PanGenie genotypes for the 1000 Genomes Project](https://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC3/release/Genotyping_1kGP/PanGenie-genotypes/1.0/), the [HGSVC3 study](https://doi.org/10.1038/s41586-025-09140-6) and the [HGSVC3 data reuse policy](https://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC3/README_HGSVC3_datareuse_statement.md).
- **Expression and covariates.** The example uses chromosome 1 expression phenotypes and covariates prepared for the study. The upstream RNA sequencing project is [MAGE, PRJNA851328](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA851328). See [Taylor et al.](https://doi.org/10.1038/s41586-024-07708-2) and the [public MAGE release by Dylan Taylor and Rajiv McCoy](https://doi.org/10.5281/zenodo.10535719). The [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) designation on Zenodo applies to that deposit.

## Study

Xia X., Wu J., Gao Z. *et al.* (2026). [Refining indel–trait and structural variant–trait associations with LAVrefiner](https://doi.org/10.1101/gr.282617.126). *Genome Research* **36**, 2539–2553.
