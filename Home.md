# NanoVar

NanoVar is a structural variant (SV) caller that uses low-depth long-read sequencing data generated from Oxford Nanopore Technologies (ONT). It performs both long-read mapping (using HS-BLASTN) and SV discovery in a single pipeline. NanoVar can produce rapid and accurate results by employing shallow (4x depth) whole genome long-read sequencing data, which saves time and sequencing cost, especially for large-scale cohort SV-association studies or clinical SV investigations. NanoVar is able to characterize the main SV classes (Novel-insertion, genomic-sequence-insertion, translocation, deletion, inversion and tandem duplication) which are detected through split-read and hard-clipped read analysis. NanoVar utilizes a neural-network-based algorithm to evaluate the confidence of each SV event based on features of true SV events in simulations, thereby producing reliable SV output. 

### Publication
NanoVar: Accurate Characterization of Patients’ Genomic Structural Variants Using Low-Depth Nanopore Sequencing by Tham et al.


