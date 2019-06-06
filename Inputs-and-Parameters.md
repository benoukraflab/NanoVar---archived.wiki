## NanoVar inputs
### Mandatory
* Long-read FASTQ/FASTA file
* Reference genome in FASTA format (e.g. GRCH38 Human reference genome hg38)
### Recommended
* Coordinate exclusion BED file (See option -f below)
  
## NanoVar options
| Parameter | Argument | Comment |
| :--- | :--- | :--- |
| -h, --help | Nil | Show this help menu |
| -v, --version | Nil | Print NanoVar version |
| -q, --quiet | Nil | Disable progress bar verbose |
| -r | reference.fa | Reference genome in FASTA |
| -l | longread.fa | Long reads (ONT/PacBio/etc) in FASTQ/FASTA or gzip/zip-compressed FASTQ/FASTA |
| -s1 | shortread1.fa | NGS paired-end short read first mates in FASTQ/FASTA or gzip-compressed FASTQ/FASTA (Optional) |
| -s2 | shortread2.fa | NGS paired-end short read second mates in FASTQ/FASTA or gzip-compressed FASTQ/FASTA (Optional) |
| -o |DIR | Output directory [Default=./]|
| -t |INT | Number of threads available for use. (<=53) [Default=1] |
| -f, --filter | file.BED | BED file with genomic regions to be excluded (e.g. telomeres and centromeres). Either specify name of supported reference genome filter (i.e. hg38, hg19, mm10, mm9) or provide FULL path to own BED file. |[Default=None] |
| -w, --SVlen | INT | Minimum length estimation of SV to be detected, >=100 bases recommended. [Default=100] |
| -n, --mincov | INT | Minimum coverage of short reads spanning over SV breakpoint region on long read [Default=0] |
| -m, --maxcov | INT | Maximum coverage of short reads spanning over SV breakpoint region on long read [Default=100] |
| -p | FLOAT | Minimum percentage of unmapped bases within a long read to be considered as a split-read (0.05 to 0.50) [Default=0.05] |
| -S | FLOAT | SV threshold score, increasing this will increase precision but decrease recall (>=0) [Default=2.6] |

### Please note
* The input of short-reads in NanoVar is not recommended because the current version is not yet optimized for short-read incorporation and may slow down computational speed.
* Default option settings such as --SVlen 100 and -S 2.6 were pre-determined to be optimal based on simulation datasets.
