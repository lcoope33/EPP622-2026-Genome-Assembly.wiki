
# Genome Assembly

## Overview

Two genome assemblies will be generated for *Fusarium tricinctum* strain MsR-QD66 to evaluate the effect of incorporating Hi-C data into a long-read genome assembly.

The first assembly will use PacBio HiFi long reads exclusively. The second assembly will incorporate both PacBio HiFi long reads and Hi-C paired-end reads. Both assemblies will be generated using **hifiasm**.

The resulting assemblies will be evaluated using the same quality assessment procedures to determine whether the addition of Hi-C data improves assembly continuity and chromosome-scale organization.

### Assembly Pipelines

| Pipeline | Sequencing Data | Assembly Software |
|---|---|---|
| Long-read-only | PacBio HiFi long reads | hifiasm |
| Hi-C-assisted | PacBio HiFi long reads + Hi-C paired-end reads | hifiasm |

---

## 1. Read Preprocessing

### 1.1 Create the Conda Environment

Create a Conda environment containing the software required for read preprocessing and genome assembly.

```bash
conda create -n assembly fastp fastplong hifiasm oatk samtools gfatools bbmap
```

Activate the environment:

```bash
conda activate assembly
```

### 1.2 Link the Raw Sequencing Data

Create symbolic links to the raw sequencing files in the working directory.

```bash
ln -s ../../raw_data/* .
```

The sequencing data include:

- PacBio HiFi long reads
- Hi-C paired-end Read 1
- Hi-C paired-end Read 2

### 1.3 Trim Hi-C Paired-End Reads

The Hi-C short reads will be processed using `fastp` to remove adapter sequences and poly-G tails.

Example SLURM script:

```bash
#!/bin/bash
#SBATCH --job-name=fastp
#SBATCH --nodes=1
#SBATCH --ntasks=16
#SBATCH --mem=32G
#SBATCH -A ACF-UTK0011
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

eval "$(conda shell.bash hook)"
conda activate assembly

# Input Hi-C reads
READ_1=HIC_R1.fastq.gz
READ_2=HIC_R2.fastq.gz

PREFIX=Ftricinctum_HiC

# Output trimmed reads
TRIMMED_READ_1=${PREFIX}_trimmed_R1.fastq.gz
TRIMMED_READ_2=${PREFIX}_trimmed_R2.fastq.gz

# Run fastp
fastp \
    -i ${READ_1} \
    -o ${TRIMMED_READ_1} \
    -I ${READ_2} \
    -O ${TRIMMED_READ_2} \
    --detect_adapter_for_pe \
    --trim_poly_g \
    --thread 16 \
    --json ${PREFIX}.json \
    --html ${PREFIX}.html
```

Replace the input filenames with the actual Hi-C read filenames.

### 1.4 Trim PacBio HiFi Long Reads

PacBio HiFi reads will be processed using `fastplong`. Quality filtering will be disabled to retain reads regardless of quality-filtering thresholds.

Example SLURM script:

```bash
#!/bin/bash
#SBATCH --job-name=fastplong
#SBATCH --nodes=1
#SBATCH --ntasks=16
#SBATCH --mem=60G
#SBATCH -A ACF-UTK0011
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

eval "$(conda shell.bash hook)"
conda activate assembly

# Input PacBio HiFi reads
FASTQ=Ftricinctum_HiFi.fastq.gz

TRIMMED_FASTQ=Ftricinctum_HiFi.trimmed.fastq
PREFIX=Ftricinctum_HiFi

# Run fastplong
fastplong \
    --in $FASTQ \
    --out $TRIMMED_FASTQ \
    --disable_quality_filtering \
    --thread 16 \
    --json ${PREFIX}.fastplong-report.json \
    --html ${PREFIX}.fastplong-report.html

# Compress trimmed reads
bgzip $TRIMMED_FASTQ
```

The resulting trimmed PacBio HiFi reads will be used as the long-read input for both assembly pipelines.

### 1.5 Read Quality Assessment

MultiQC will be used to combine the preprocessing reports.

```bash
multiqc .
```

The resulting HTML report will summarize read quality and preprocessing statistics.

---

## 2. Genome Assembly Using hifiasm

The genome will be assembled using hifiasm. Two independent assemblies will be generated to compare the effects of using long-read data alone versus incorporating Hi-C information.

### 2.1 Link the Trimmed Reads

Link the trimmed sequencing files into the assembly directory.

```bash
ln -s ../01_read_trimming/*trimmed*fastq.gz .
```

### 2.2 Pipeline A: Long-Read-Only Assembly

The first assembly will use only the trimmed PacBio HiFi reads. No Hi-C data will be supplied to hifiasm.

Example SLURM script:

```bash
#!/bin/bash
#SBATCH --job-name=hifiasm_long
#SBATCH --nodes=1
#SBATCH --ntasks=40
#SBATCH --mem=120G
#SBATCH -A ACF-UTK0011
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

eval "$(conda shell.bash hook)"
conda activate assembly

# PacBio HiFi reads
HIFI_READS=Ftricinctum_HiFi.trimmed.fastq.gz

# Assembly prefix
PREFIX=Ftricinctum_longread

# Run hifiasm using long reads only
hifiasm \
    -o $PREFIX \
    -t 40 \
    --hg-size 46m \
    $HIFI_READS \
    > ${PREFIX}.log 2>&1
```

The `--hg-size` parameter specifies the estimated genome size. The value of 46 Mb is an initial estimate and should be confirmed against the expected genome size for MsR-QD66.

This pipeline generates an assembly using PacBio HiFi reads exclusively and provides the baseline for comparison with the Hi-C-assisted assembly.

### 2.3 Pipeline B: Hi-C-Assisted Assembly

The second assembly will incorporate both PacBio HiFi long reads and trimmed Hi-C paired-end reads.

Hi-C read pairs provide long-range linkage information that can help hifiasm resolve genomic relationships and improve assembly organization.

Example SLURM script:

```bash
#!/bin/bash
#SBATCH --job-name=hifiasm_hic
#SBATCH --nodes=1
#SBATCH --ntasks=40
#SBATCH --mem=120G
#SBATCH -A ACF-UTK0011
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

eval "$(conda shell.bash hook)"
conda activate assembly

# PacBio HiFi reads
HIFI_READS=Ftricinctum_HiFi.trimmed.fastq.gz

# Trimmed Hi-C reads
HIC_R1=Ftricinctum_HiC_trimmed_R1.fastq.gz
HIC_R2=Ftricinctum_HiC_trimmed_R2.fastq.gz

# Assembly prefix
PREFIX=Ftricinctum_hic

# Run hifiasm using HiFi and Hi-C reads
hifiasm \
    -o $PREFIX \
    -t 40 \
    --hg-size 46m \
    --n-hap 1 \
    --n-weight 10 \
    --f-perturb 0.25 \
    --n-perturb 100000 \
    --h1 $HIC_R1 \
    --h2 $HIC_R2 \
    $HIFI_READS \
    > ${PREFIX}.log 2>&1
```

#### Description of hifiasm parameters

| Parameter | Description |
|---|---|
| `-o` | Output assembly prefix |
| `-t 40` | Number of threads |
| `--hg-size 46m` | Estimated genome size |
| `--n-hap 1` | Number of haplotypes to assemble |
| `--n-weight 10` | Hi-C link reweighting parameter |
| `--f-perturb 0.25` | Fraction used for perturbation during assembly optimization |
| `--n-perturb 100000` | Number of perturbation rounds |
| `--h1` | Hi-C Read 1 input |
| `--h2` | Hi-C Read 2 input |

The Hi-C-specific options are included only in Pipeline B. The long-read-only assembly does not include the Hi-C input or associated parameters.

**Note:** Confirm that the hifiasm version installed on the cluster supports these parameters and that the selected settings are appropriate before running the assembly.

### 2.4 Convert Assembly Graphs to FASTA

Hifiasm generates assembly graphs in GFA format. The primary contig sequences will be converted to FASTA using `gfatools`.

For the long-read-only assembly:

```bash
gfatools gfa2fa \
    Ftricinctum_longread.bp.p_ctg.gfa \
    > Ftricinctum_longread.p_ctg.fasta
```

For the Hi-C-assisted assembly:

```bash
gfatools gfa2fa \
    Ftricinctum_hic.hic.p_ctg.gfa \
    > Ftricinctum_hic.p_ctg.fasta
```

The resulting FASTA files will be used for downstream assembly quality assessment.

**Note:** Confirm the exact GFA filenames generated by hifiasm before running these commands. Output suffixes depend on the assembly mode and hifiasm version.

---

## 3. Expected Assembly Outputs

| Output | Description |
|---|---|
| `Ftricinctum_longread.p_ctg.fasta` | Primary contig assembly generated using PacBio HiFi reads only |
| `Ftricinctum_hic.p_ctg.fasta` | Primary contig assembly generated using PacBio HiFi and Hi-C reads |
| `Ftricinctum_longread.log` | Long-read-only assembly log |
| `Ftricinctum_hic.log` | Hi-C-assisted assembly log |
| `*.gfa` | Hifiasm assembly graph files |

Both FASTA assemblies will be retained for quality assessment and comparison with the published MsR-QD66 genome.
