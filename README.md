# LAVrefiner software testing example v2

**[Download the complete demo v2 ZIP](https://github.com/StellaXiaoxuanXia/LAVrefiner_demo/releases/download/v2/demo_resources_chr1_10_linux_x86_64_v2.zip)** · Linux x86-64 · 670 MiB · [SHA256SUMS](https://github.com/StellaXiaoxuanXia/LAVrefiner_demo/releases/download/v2/SHA256SUMS) · [Release notes](https://github.com/StellaXiaoxuanXia/LAVrefiner_demo/releases/tag/v2)

This example runs LAVrefiner v0.4.0 and estimates heritability using variants in variable number tandem repeat (VNTR) regions on chromosomes 1–10 and expression phenotypes on chromosome 1. It retains the [v1 example](https://github.com/StellaXiaoxuanXia/LAVrefiner_demo/releases/tag/v1) inputs, downstream tools and analysis parameters. The v1 reference outputs apply to LAVrefiner v0.3.1. For the study workflow, see [manuscript-v0.3.0](https://github.com/StellaXiaoxuanXia/LAVrefiner/tree/manuscript-v0.3.0).

The input variants are provided in `inputs/LAV_VNTR.chr1_10.vcf.gz`.

The analysis compares four genetic relationship matrix (GRM) models: LAV, rLAV+nLAV, VNTR copy number (CN), and a combined model containing VNTR CN and CN-pruned rLAV+nLAV. Reference counts and heritability estimates for this subset are provided in [EXPECTED_OUTPUT.md](EXPECTED_OUTPUT.md).

## Requirements

- Linux x86-64 with glibc 2.17 or later, Bash and Conda or Miniforge.
- Python 3.12 for the reference environment. The supplied LAVrefiner 0.4.0 wheel requires Python 3.12 or later and includes MAFFT 7.526.
- Recommended resources: 4 CPU cores, 16 GiB RAM and at least 10 GiB of free disk space for the environment and analysis outputs.

PLINK 1.9.0-b.7.7 and GCTA 1.94.4 are included in `bin/`. The demo uses these executables and the MAFFT launcher included in the wheel. Tool versions and SHA-256 checksums are recorded in [tool_manifest.json](tool_manifest.json).

Runtime depends on the available CPUs, storage and parallelism. The first run also builds a TR database index. Allow about an hour for the full example on four CPU cores. The reference run took about 55 minutes including setup.

## Installation

Download the ZIP and `SHA256SUMS` to the same directory. Verify the archive, then extract it into a fresh directory.

```bash
sha256sum -c SHA256SUMS
unzip demo_resources_chr1_10_linux_x86_64_v2.zip
cd demo_resources_chr1_10_linux_x86_64_v2
sha256sum -c checksums.sha256
conda create -n lavrefiner-demo-v2 python=3.12 -y
conda activate lavrefiner-demo-v2
python -m pip install ./wheel/lavrefiner-0.4.0-py3-none-manylinux_2_17_x86_64.whl
lavrefiner --version
```

## Run the analysis

From the package root, with the Conda environment active:

```bash
export OMP_NUM_THREADS=1
export OPENBLAS_NUM_THREADS=1
export MKL_NUM_THREADS=1
export BLIS_NUM_THREADS=1
export NUMEXPR_NUM_THREADS=1

python run_pipeline.py --threads 4 --workers 4
```

This command uses four LAVrefiner threads and runs up to four REML fits concurrently. Each REML fit uses one GCTA thread. Adjust these two options to match the CPUs allocated to the analysis. The environment variables limit additional threads used by numerical libraries.

The pipeline performs the following steps:

| Step | Analysis |
|---|---|
| 00 | Check input files, environment and sample order |
| 01 | Generate rLAV/nLAV variants and VNTR CN dosage |
| 02 | Convert variants to PLINK files and merge rLAV+nLAV |
| 03 | Build the LAV, rLAV+nLAV and VNTR CN GRMs |
| 04 | Apply CN-based pruning and build the combined GRM |
| 05 | Estimate heritability with GCTA REML |

The combined model removes an rLAV or nLAV when its maximum r² with VNTR CN exceeds 0.05 within a ±1,000,000 bp window. GRM construction uses variant-mean imputation, excludes zero-variance variants, and standardizes with `ddof=1` before calculating `G = Z @ Z.T / P`.

## Resuming the demo

Rerun the same command to resume. Keep inputs unchanged during a run. If you replace files or change the environment, use a fresh extraction or restart from the earliest affected step with `--force`.

For example, to rebuild refinement and dosage and then rerun the remaining steps, use

```bash
python run_pipeline.py --from-step 01 --to-step 01 --force
python run_pipeline.py --from-step 02
```

Allow extra disk space for previous outputs in `work/previous_*/` and `results/previous_reml_*/`. Protect these directories in the same way as the original files.

## Results

Inspect the logs in `work/01_lavrefiner/` for input and genotype warnings. The detailed log `pipeline_error.log` is created when warnings or errors occur. Check completion of all six steps before interpreting the results.

| Output | Contents |
|---|---|
| `results/mean_hsq.tsv` | Mean heritability and valid-fit counts for each model |
| `results/summary_REML.tsv` | Per-phenotype REML estimates and fit status |
| `results/reml/` | Individual GCTA logs and output files |
| `work/` | Intermediate variants, CN dosage, PLINK files, GRMs and pruning reports |

Compare the generated counts and estimates with [EXPECTED_OUTPUT.md](EXPECTED_OUTPUT.md). Some phenotypes do not yield valid REML estimates because of variance-component constraints; the reference lists the expected valid-fit counts for each model.

The [reference run](EXPECTED_OUTPUT.md#2-refinement-and-dosage) explains the input normalization warning.

- PLINK may report multiple variants at the same position because distinct LAVs can share a genomic position.
- LAVrefiner may retain complex LAVs as nLAV rather than include them in rLAV refinement.

## Package contents

```text
demo_resources_chr1_10_linux_x86_64_v2/
├── bin/
│   ├── plink
│   └── gcta64
├── inputs/
├── phenotype/
│   ├── phenotype_chr1.tsv
│   ├── discrete_covar.txt
│   └── quantitative_qcovar.txt
├── wheel/
│   └── lavrefiner-0.4.0-py3-none-manylinux_2_17_x86_64.whl
├── pipeline/
│   ├── 00_check_env.sh
│   ├── 01_run_lavrefiner.sh
│   ├── 02_make_bfiles.sh
│   ├── 03_build_grms.sh
│   ├── 04_build_combined_grm.sh
│   ├── 05_run_reml.sh
│   ├── build_grms.py
│   ├── build_combined_grm.py
│   └── run_reml.py
├── run_pipeline.py
├── README.md
├── EXPECTED_OUTPUT.md
├── LICENSE
├── THIRD_PARTY_NOTICES.md
├── licenses/
├── tool_manifest.json
└── checksums.sha256
```

`work/`, `results/` and the TR index cache are generated during execution.

## File integrity

To verify the extracted files, run from the package root:

```bash
sha256sum -c checksums.sha256
```

If executable permissions were lost during extraction, restore them with:

```bash
chmod +x bin/plink bin/gcta64 pipeline/*.sh
```

## License and data sources

The original demo scripts are available under the [MIT license](LICENSE). See [software licenses and data sources](THIRD_PARTY_NOTICES.md) for the bundled tools and example data.
