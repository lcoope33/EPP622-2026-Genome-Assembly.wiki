# Quality Assessment

## Overview

The quality of the genome assemblies will be evaluated using assembly statistics, genome completeness, and read-based validation.

The initial PacBio HiFi assembly and final Hi-C-scaffolded assembly will be assessed independently and compared with the published *Fusarium tricinctum* MsR-QD66 reference genome.

## 1. Assembly Statistics

Use BBMap's `stats.sh` to calculate basic assembly statistics.

```bash
stats.sh \
    in=assemblies/[ASSEMBLY].fasta \
    > quality_control/[ASSEMBLY]_stats.txt
```

### Assembly Statistics

| Metric | HiFi-Only | Hi-C-Scaffolded | Published Reference |
|---|---|---|---|
| Total Assembly Size | | | 46.2 Mb |
| Number of Contigs | | | |
| Number of Scaffolds | | | 10 |
| N50 | | | 5.14 Mb |
| N90 | | | 3.08 Mb |
| L50 | | | |
| L90 | | | |
| Largest Sequence | | | 7.06 Mb |
| GC Content | | | 47.61% |

## 2. BUSCO Completeness

BUSCO will be used to evaluate the completeness of conserved single-copy orthologs in each assembly.

```bash
busco \
    -i assemblies/[ASSEMBLY].fasta \
    -o quality_control/[ASSEMBLY]_busco \
    -l [FUNGAL_LINEAGE] \
    -m genome \
    -c [THREADS]
```

Use the same BUSCO lineage and software version for all assemblies being compared.

### BUSCO Results

| BUSCO Category | HiFi-Only | Hi-C-Scaffolded | Published Reference |
|---|---|---|---|
| Complete | | | 100% |
| Single-Copy | | | |
| Duplicated | | | 0% |
| Fragmented | | | 0% |
| Missing | | | 0% |

The published study reported 290 complete fungal BUSCOs, with no duplicated, fragmented, or missing BUSCOs.

## 3. Read Mapping Validation

Evaluate how well the original Illumina reads align to the generated assembly.

The published study used BWA to align Illumina reads and reported a mapping ratio of 96.1%.

```bash
bwa index assemblies/[ASSEMBLY].fasta

bwa mem \
    assemblies/[ASSEMBLY].fasta \
    data/illumina/reads_R1.fastq.gz \
    data/illumina/reads_R2.fastq.gz \
    > quality_control/illumina_alignment.sam
```

Convert and sort the alignment file using SAMtools, then calculate mapping statistics.

Document:

- Percentage of reads mapped
- Percentage of properly paired reads
- Coverage distribution
- Unmapped reads

## 4. Base-Level Assembly Accuracy

The published study used Merqury to estimate assembly quality using k-mer comparisons with Illumina sequencing data.

The published assembly achieved a quality value of approximately QV 34.7–34.8.

Record the Merqury quality value for the generated assembly if this analysis is performed.

## 5. Published Reference Quality Metrics

| Validation Method | Published Result |
|---|---|
| BUSCO | 100% complete |
| Complete BUSCOs | 290 |
| Duplicated BUSCOs | 0 |
| Fragmented BUSCOs | 0 |
| Missing BUSCOs | 0 |
| CEGMA Complete | 95.6% |
| CEGMA Complete or Partial | 98% |
| Illumina Mapping Ratio | 96.1% |
| Merqury QV | Approximately 34.7–34.8 |

## 6. Quality Assessment Summary

Discuss the results of the assembly evaluation.

Questions to address:

- Did the Hi-C-scaffolded assembly contain fewer sequences than the initial HiFi assembly?
- Did the Hi-C data improve chromosome-level organization?
- Did the total assembly size change substantially?
- Did BUSCO completeness change between assemblies?
- How did the assemblies compare with the published reference?
- Were there any signs of missing or duplicated genomic regions?

## Interpretation

N50 and scaffold number are particularly informative when evaluating chromosome-level scaffolding.

However, changes in N50 or BUSCO completeness should not be assumed in advance. Hi-C scaffolding primarily improves long-range organization and does not necessarily improve base-level accuracy or the completeness of the underlying sequence.