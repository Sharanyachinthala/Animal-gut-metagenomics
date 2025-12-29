# Animal Gut Metagenomics Pipeline
A bash-based metagenomics analysis pipeline implemented on an HPC environment to
identify host mitochondrial DNA from animal gut metagenomic sequencing data.

## Project Overview
This project involved processing Illumina metagenomic reads from animal gut samples
to identify, extract, assemble, and annotate host mitochondrial DNA. The analysis
was performed using standard command-line bioinformatics tools on a high-performance
computing (HPC) system.

## Organisms
- Pig
- Chicken

## Tools and Software
- SRA Toolkit
- FastQC
- Trimmomatic
- BWA
- SAMtools
- SPAdes
- QUAST
- Prokka

## Pipeline Steps
1. Downloaded sequencing reads from SRA
2. Performed quality control on raw reads
3. Trimmed low-quality bases and adapters
4. Indexed host mitochondrial DNA references
5. Mapped reads to host mtDNA
6. Extracted mapped reads
7. Assembled mitochondrial contigs
8. Evaluated assembly quality
9. Annotated mitochondrial genomes

## Notes
This repository documents the analysis workflow only. Raw sequencing data,
intermediate files, and large outputs are not included.
