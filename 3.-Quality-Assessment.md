
# Assembly Quality Assessment

## Overview

The long-read-only and Hi-C-assisted assemblies will be evaluated using two quality assessment tools: **BBMap** and **compleasm**.

BBMap will be used to calculate basic assembly statistics, while compleasm will evaluate gene-space completeness by identifying conserved single-copy orthologs.

Both assemblies will be assessed using the same procedures to ensure a consistent comparison.

---

## 1. Create the Compleasm Environment

Compleasm will be installed in a separate Conda environment to avoid potential dependency conflicts with other assembly tools.

```bash
conda create -n compleasm compleasm
conda activate compleasm
```

Check the installed version:

```bash
compleasm --version
```

The reference workflow uses compleasm version 0.2.8.

---

## 2. Link the Assembly Files

Create symbolic links to both assembly FASTA files in the quality assessment directory.

```bash
ln -s ../02_genome_assembly/*.fasta .
```

The directory should contain:

- `Ftricinctum_longread.p_ctg.fasta`
- `Ftricinctum_hic.p_ctg.fasta`

The exact paths should be adjusted to match the project directory structure.

---

## 3. Assembly Statistics Using BBMap

BBMap will be used to calculate basic assembly statistics for both assemblies.

The `stats.sh` utility reports information such as:

- Total assembly length
- Number of contigs
- N50 and other contiguity statistics
- Largest contig
- GC content

### 3.1 Run BBMap

Example SLURM script:

```bash
#!/bin/bash
#SBATCH --job-name=bbmap_stats
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH --mem=8G
#SBATCH -A ACF-UTK0011
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=00:30:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

eval "$(conda shell.bash hook)"
conda activate assembly

# Calculate statistics for both assemblies
for ASM in *.fasta
do
    STATS=$(basename $ASM .fasta).stats.txt

    stats.sh \
        -Xmx8g \
        in=$ASM \
        > $STATS
done
```

This script loops through all FASTA files in the directory and generates a separate statistics report for each assembly.

### 3.2 Expected Output

Two statistics files will be generated:

| Output File | Assembly |
|---|---|
| `Ftricinctum_longread.p_ctg.stats.txt` | Long-read-only assembly |
| `Ftricinctum_hic.p_ctg.stats.txt` | Hi-C-assisted assembly |

These reports will be used to compare assembly size and contiguity.

---

## 4. Genome Completeness Using Compleasm

Compleasm will be used to evaluate the completeness of each assembly by identifying conserved genes from a reference BUSCO lineage dataset.

Because *Fusarium tricinctum* belongs to the class Sordariomycetes, the `sordariomycetes_odb12` lineage dataset will be used.

### 4.1 Run Compleasm

Example SLURM script:

```bash
#!/bin/bash
#SBATCH --job-name=compleasm
#SBATCH --nodes=1
#SBATCH --ntasks=12
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0011
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH -o outfiles/%x_%A.out
#SBATCH -e outfiles/%x_%A.err

eval "$(conda shell.bash hook)"
conda activate compleasm

LINEAGE=sordariomycetes_odb12

# Run compleasm on both assemblies
for ASM in *.fasta
do
    PREFIX=$(basename $ASM .fasta)
    OUTDIR=${PREFIX}.COMPLEASM

    echo "Assembly: $ASM"
    echo "Output directory: $OUTDIR"
    echo "Lineage: $LINEAGE"

    compleasm run \
        -a $ASM \
        -o $OUTDIR \
        -t 12 \
        -l $LINEAGE
done
```

### 4.2 Compleasm Results

Compleasm reports the proportion of conserved orthologs identified in the assembly.

The results are categorized as:

| Category | Description |
|---|---|
| Complete (C) | Conserved orthologs identified as complete |
| Single-copy (S) | Complete orthologs present in one copy |
| Duplicated (D) | Complete orthologs present in multiple copies |
| Fragmented (F) | Orthologs identified but incomplete |
| Missing (M) | Orthologs not identified |

The percentage of complete, duplicated, fragmented, and missing BUSCOs will be compared between the two assemblies.

---

## 5. Assembly Quality Comparison

The results from BBMap and compleasm will be combined to evaluate the overall quality of each assembly.

| Quality Metric | Long-Read-Only Assembly | Hi-C-Assisted Assembly |
|---|---|---|
| Total assembly length | To be determined | To be determined |
| Number of contigs | To be determined | To be determined |
| N50 | To be determined | To be determined |
| L50 | To be determined | To be determined |
| Largest contig | To be determined | To be determined |
| GC content | To be determined | To be determined |
| Complete BUSCOs (%) | To be determined | To be determined |
| Single-copy BUSCOs (%) | To be determined | To be determined |
| Duplicated BUSCOs (%) | To be determined | To be determined |
| Fragmented BUSCOs (%) | To be determined | To be determined |
| Missing BUSCOs (%) | To be determined | To be determined |

The long-read-only assembly will provide a baseline for evaluating the contribution of Hi-C data. The Hi-C-assisted assembly will be assessed for improvements in contiguity and long-range genome organization.

---

## 6. Expected Outputs

| Output | Description |
|---|---|
| `*.stats.txt` | BBMap assembly statistics |
| `*.COMPLEASM/` | Compleasm output directories |
| Compleasm summary files | BUSCO completeness results for each assembly |

The resulting statistics will be used in the comparison of the two assembly pipelines and in the evaluation of the assemblies relative to the published MsR-QD66 genome.
