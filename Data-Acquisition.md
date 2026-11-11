# Data Acquisition

## Publicly Available Sequencing Data

Sequencing datasets for *Fusarium tricinctum* strain MsR-QD66 are available through the NCBI Sequence Read Archive (SRA).

## NCBI Project Information

| Database Record | Accession |
|---|---|
| BioProject | PRJNA1264057 |
| SRA Study | SRP586064 |
| Published Genome Assembly | GCA_050859235.1 |

## Sequencing Datasets

| Data Type | SRA Accession | Sequencing Platform | Purpose |
|---|---|---|---|
| Illumina paired-end | SRR33612022 | NovaSeq 6000 | Genome survey and assembly validation |
| PacBio HiFi | SRR33612568 | PacBio Sequel II | De novo genome assembly |
| Hi-C | SRR33613311 | Illumina NovaSeq 6000 | Chromosome-level scaffolding |

## Downloading Sequencing Data

The SRA datasets can be downloaded using the NCBI SRA Toolkit.

### PacBio HiFi Reads

```bash
prefetch SRR33612568

fasterq-dump SRR33612568 \
    --outdir data/hifi/

gzip data/hifi/*.fastq
```

### Hi-C Reads

```bash
prefetch SRR33613311

fasterq-dump SRR33613311 \
    --split-files \
    --outdir data/hic/

gzip data/hic/*.fastq
```

### Illumina Reads

```bash
prefetch SRR33612022

fasterq-dump SRR33612022 \
    --split-files \
    --outdir data/illumina/

gzip data/illumina/*.fastq
```

**Note:** Verify the downloaded file formats and read layouts before proceeding. Confirm that the Hi-C dataset produces the expected paired-end files.

## File Organization

```text
Fusarium_tricinctum_Assembly/
│
├── data/
│   ├── hifi/
│   ├── hic/
│   └── illumina/
│
├── assemblies/
│   ├── hifi_only/
│   └── hic_scaffolded/
│
├── quality_control/
│
├── results/
│
├── scripts/
│
└── README.md
```

## Data Verification

Record the following information after downloading each dataset:

- Total file size
- Number of reads
- Total number of bases
- Read length distribution
- Sequencing coverage
- File format
- Successful completion of download

## Data Sources

- [NCBI BioProject PRJNA1264057](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1264057)
- [NCBI SRA Study SRP586064](https://www.ncbi.nlm.nih.gov/sra/SRP586064)
- [NCBI Assembly GCA_050859235.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_050859235.1/)