# Bacterial Genome Assembly Pipeline (Nextflow)

A Nextflow pipeline that takes paired-end short reads and long reads and produces a polished, annotated bacterial genome assembly. Built for *Alteromonas macleodii* as a Boston University Bioinformatics coursework project (BF528).

![Circos plot of the polished assembly](circos.png)

## Overview

The pipeline filters Oxford Nanopore long reads, builds a draft assembly with Flye, and polishes it with Illumina short reads (Bowtie2 alignment, SAMtools sorting, Pilon). Assembly quality is assessed with BUSCO and QUAST, and the polished genome is annotated with Prokka.

**Headline results**
- Assembled into **1 contig**, total length **4,627,921 bp** (reference: 4,653,851 bp)
- GC content **44.70%** (reference: 44.71%), duplication ratio **1.001**
- BUSCO completeness **99.6%** (n = 1,828)
- Annotation: **3,881 CDS**, 16 rRNA, 71 tRNA, 1 tmRNA

## Workflow

```
Nanopore reads ──► Filtlong ──► Flye (draft assembly) ──────────────┐
                                    │                               │
                         Bowtie2 index                              │
                                    │                               │
Illumina reads ──► FastQC           ▼                               ▼
        └────────► Bowtie2 align ──► SAMtools sort/index ──► Pilon (polished assembly)
                                                                    │
                                   ┌────────────────────────────────┼───────────────┐
                                   ▼                                ▼               ▼
                                BUSCO                             Prokka    QUAST (draft vs polished,
                                                                            + NCBI reference)
NCBI Datasets CLI ──► reference genome (GCF_000172635.2) ──────────────────────────► QUAST
```

### Pipeline steps

| Step | Input | Depends on |
|---|---|---|
| QC filtering of long reads (Filtlong) | long-read FASTQ | samplesheet |
| Draft genome assembly (Flye) | filtered long-read FASTQ | long-read QC |
| QC of short reads (FastQC) | paired short-read FASTQ | samplesheet |
| Build Bowtie2 index | draft assembly FASTA | draft assembly |
| Align short reads (Bowtie2) | short-read FASTQ, Bowtie2 index | index build, samplesheet |
| Sort and index alignment (SAMtools) | SAM alignment | alignment |
| Polish assembly (Pilon) | draft assembly, sorted/indexed BAM | draft assembly, sorted alignment |
| Annotate polished assembly (Prokka) | polished assembly FASTA | polishing |
| Download NCBI reference genome | accession `GCF_000172635.2` | none |
| Assess completeness (BUSCO) | polished assembly FASTA | polishing |
| Compare draft vs polished assemblies (QUAST) | draft and polished assembly FASTA | draft assembly, polishing |

### Outputs (per sample)

- QC reports for short reads
- Filtered long reads
- Draft and polished genome assemblies
- BUSCO outputs
- QUAST outputs comparing the unpolished and polished assemblies
- Prokka genome annotation

## Validation

| Step | Parameter justification | Confidence | Validation |
|---|---|---|---|
| Long-read filtering (Filtlong) | Quick-start parameters: filter short reads, drop the lowest-quality 10% of bases, keep the best 500 million bases | High | Filtered reads assembled into a single contig of sufficient length and quality |
| Draft assembly (Flye) | `--nano-hq` for high-accuracy ONT reads | High | 98.4% genome fraction and 99.4% alignment to the reference genome |
| Short-read QC (FastQC) | Default parameters, no adapter trimming | High | Total sequence 2,915,321 bp, read length 159 bp; GC content 44–45% with no sign of contamination; passed per-base quality, per-sequence GC content, per-base N content, and adapter content checks |
| Short-read alignment (Bowtie2) | Default end-to-end mode, paired | High | 97.54% of paired-end reads aligned to the draft assembly |
| Polishing (Pilon) | Defaults: `--fix all`, `--changes`; draft FASTA with sorted, indexed BAM | Medium | Mismatches changed from 18.33 to 18.18 after polishing |
| Completeness (BUSCO) | `-m genome` with a bacterial lineage | High | C: 99.6% [S: 99.5%, D: 0.1%], F: 0.0%, M: 0.4%, n = 1,828 |
| Assembly comparison (QUAST) | Default parameters, draft and polished assemblies | High | GC 44.70% (reference 44.71%), duplication ratio 1.001, 19 misassemblies, total length 4,627,921 bp (reference 4,653,851 bp) |
| Annotation (Prokka) | `--kingdom Bacteria`, `--prefix bac.samples` | High | 1 contig; CDS 3,881 (NCBI RefSeq: 3,963), rRNA 16, tRNA 71, tmRNA 1 |

Validation, aggregation, and interpretation of genome statistics are done manually in the accompanying notebook.

## Repository contents

- `week3.nf`: main Nextflow workflow
- `modules/`: one process definition per tool
- `envs/`: per-tool conda environment files
- `nextflow.config`: parameters, resource labels, and execution profiles (`conda`, `singularity`, `cluster`, `local`)
- `bac_samples.csv`: sample sheet
- `bf528_caseykho_project1.ipynb`: statistics and figures
- `circos.ipynb`, `circos.png`: genome visualization
- `output.png`: summary figure

## Usage

```bash
nextflow run week3.nf -profile conda,local
```

Use `-profile conda,cluster` on an SGE cluster such as the BU SCC.

### Input

`bac_samples.csv` has one row per sample:

| name | nano | short1 | short2 |
|---|---|---|---|
| sample name | Nanopore FASTQ | Illumina R1 FASTQ | Illumina R2 FASTQ |

The paths in this repository point to course-provided data on the BU SCC. The reads are not included here, so replace the paths with your own data to run the pipeline.

Reference genome: NCBI accession `GCF_000172635.2` (set in `nextflow.config`).

### Testing without data

Every process defines a `stub:` block that creates placeholder outputs named after the sample in the CSV, so you can test the wiring without running any tools:

```bash
nextflow run week3.nf -profile conda,local -stub-run
```

## Reproducibility

Each tool has its own pinned conda environment in `envs/`.

| Tool | Env file | Version |
|---|---|---|
| Nextflow | `nextflow_env.yml` | 25.04.6 |
| Bowtie2 | `bowtie2_env.yml` | 2.5.4 |
| SAMtools | `samtools_env.yml` | 1.22.1 |
| BUSCO | `busco_env.yml` | 6.0.0 |
| FastQC | `fastqc_env.yml` | 0.12.1 |
| Filtlong | `filtlong_env.yml` | 0.3.1 |
| Flye | `flye_env.yml` | 2.9.6 |
| NCBI Datasets CLI | `ncbi_datasets_env.yml` | 18.6.0 |
| Pilon | `pilon_env.yml` | 1.24 |
| Prokka | `prokka_env.yml` | 1.14.6 |
| QUAST | `quast_env.yml` | 5.3.0 |
| pyCirclize (plots) | circos env | 0.69-9 |

## Resource requirements

Each process is assigned a resource label in `nextflow.config`. The most demanding steps are Bowtie2 indexing and alignment, Flye assembly, and Pilon polishing.

## Acknowledgments

Completed as coursework for BF528, Boston University. Raw sequencing data were provided by the course and are not redistributed here.
