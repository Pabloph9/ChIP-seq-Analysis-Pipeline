# ChipIpe – ChIP-seq Analysis Pipeline for *Arabidopsis thaliana*

ChipIpe is a specialized bioinformatics pipeline designed for the analysis of ChIP-seq data in *Arabidopsis thaliana*. The package includes a main execution script (`chipipe.sh`) that runs the full analysis workflow based on a user-defined parameter file.

The pipeline performs quality control, genome alignment, peak calling, motif discovery, and functional enrichment analysis, providing a complete end-to-end solution for studying transcription factor binding and histone modifications.

---

## Usage

The pipeline is executed by passing a parameter file to the main script:

```bash
bash chipipe.sh <parameter_file>
```

Example:
```bash
bash chipipe.sh params_chipipe.txt
```

A sample parameter file is provided in:
```
tarea2_definitiva/test/test_params.txt
```

---

## Parameter File Description

The parameter file defines all paths, experimental settings, and biological assumptions used by the pipeline.

---

### Core Parameters

**installation_directory**  
Path where the ChipIpe package is installed  
Example:
```
/home/bag2023_2/tarea2_definitiva
```

**working_directory**  
Directory where the analysis output will be generated  
Example:
```
/home/bag2023_2/tarea2_definitiva
```

**experiment_name**  
Name used to label output folders and result files  
Example:
```
prr5_test
```

**number_replicas**  
Number of biological replicates for ChIP/Input samples  
Example:
```
1
```

---

### Reference Files

**path_genome**  
Path to the reference genome FASTA file  
Example:
```
/home/bag2023_2/chipmuestras/chromosome1.fa
```

**path_annotation**  
Path to the genome annotation file (GTF format)  
Example:
```
/home/bag2023_2/chipmuestras/chromosome1.gtf
```

---

### Sample Files

**path_sample_chip_i**  
Path to the ChIP-seq FASTQ file for replicate *i*  
Example:
```
/home/bag2023_2/chipmuestras/chip_prr5_chr1.fq
```

If paired-end data are used, both file paths should be written on the same line, separated by a space.

**path_sample_input_i**  
Path to the corresponding Input control FASTQ file for replicate *i*  
Example:
```
/home/bag2023_2/chipmuestras/input_prr5_chr1.fq.gz
```

---

### Biological Parameters

**universe_chromosomes**  
Chromosome ID(s) used as the genetic universe for GO and KEGG enrichment analysis.  
Multiple chromosomes should be separated by commas (no spaces).  
To use all chromosomes, write:
```
all
```
Example:
```
1
```

**type_of_peak**  
Defines the expected peak type:
- `1` → Narrow peaks (e.g. transcription factor binding)
- `2` → Broad peaks (e.g. histone modifications)

**single_or_paired**  
Defines read type:
- `1` → Single-end
- `2` → Paired-end

---

### TSS Region Definition

**tss_upstream**  
Number of bases upstream of the transcription start site  
Example:
```
1000
```

**tss_downstream**  
Number of bases downstream of the transcription start site  
Example:
```
1000
```

This defines a TSS window of:
```
-1000 bp to +1000 bp
```

---

## Pipeline Workflow

### Main Steps (chipipe.sh)

1. Load parameter file  
2. Create working directory structure  
3. Build reference genome index  
4. Process each biological replicate  

---

## Sample Processing (sample_proc.sh)

For each replicate, the pipeline performs:

- Parameter loading  
- Quality control (FastQC)  
- Genome alignment  
- SAM to BAM conversion  
- BAM sorting and indexing  
- Peak calling using MACS2  

---

## Replicate Integration and Motif Analysis (peak_call.sh)

After all replicates are processed:

- Peaks are intersected across replicates using Bedtools  
- Motif discovery is performed using HOMER  
- HOMER parameters can be customized by the user  

---

## Statistical and Functional Analysis (chipipe.R)

This R script performs downstream biological interpretation:

- Parameter loading  
- Definition of promoter regions  
- Peak distribution analysis across the genome  
- Annotation of peaks by genomic region (promoter, exon, intron, UTR)  
- Identification of regulated genes (regulome)  
- GO term enrichment analysis  
- KEGG pathway enrichment analysis  

---

## Regulome Definition

ChipIpe defines the regulome differently depending on peak type:

**Narrow peaks (Type 1):**  
Genes are considered regulated if peaks are found in promoter regions.

**Broad peaks (Type 2):**  
Genes are considered regulated if peaks are found in promoters, exons, introns, or UTR regions.

This behavior can be customized by editing `chipipe.R`.

---

## Output Structure

### genome/
Contains:
- Reference genome  
- Genome index files  

### annotation/
Contains:
- Reference genome annotation files  

### samples/
Contains one folder per replicate:
- `chip/` → BAM files and FastQC reports for ChIP samples  
- `input/` → BAM files and FastQC reports for Input samples  
- `replica_results/` → MACS2 peak files  

If only one replicate is used, the peak file is moved directly to the results directory.

---

### results/
Contains:
- Merged peak files across replicates  
- HOMER motif discovery output  
- Functional enrichment results  

If a replicate fails quality or alignment thresholds, merged peak files can be regenerated manually using Bedtools and the R script can be rerun using the corrected peak set.

---

## Adaptability

Although designed for *Arabidopsis thaliana*, ChipIpe can be adapted to other organisms by modifying:
- The reference genome and annotation files  
- The TxDb object in `chipipe.R`  
- The GO and KEGG organism databases  

---

## License

This project is intended for academic and research use.
