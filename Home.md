# NanoVar

NanoVar is a structural variant (SV) caller that uses low-depth long-read sequencing data generated from Oxford Nanopore Technologies (ONT). It performs both long-read mapping (using HS-BLASTN) and SV discovery in a single pipeline. NanoVar can produce rapid and accurate results by employing shallow (4x depth) whole genome long-read sequencing data, which saves time and sequencing cost, especially for large-scale cohort SV-association studies or clinical SV investigations. NanoVar is able to characterize the main SV classes (Novel-insertion, genomic-sequence-insertion, translocation, deletion, inversion and tandem duplication) which are detected through split-read and hard-clipped read analysis. NanoVar utilizes a neural-network-based algorithm to evaluate the confidence of each SV event based on features of true SV events in simulations, thereby producing reliable SV output. 

### Publication
Submission in progress

### Contents
1. [Home](https://github.com/benoukraflab/NanoVar/wiki)
2. [Inputs and parameters](https://github.com/benoukraflab/NanoVar/wiki/Inputs-and-Parameters)
3. [NanoVar report](https://github.com/benoukraflab/NanoVar/wiki/NanoVar-report)
4. [Output](https://github.com/benoukraflab/NanoVar/wiki/Output)

