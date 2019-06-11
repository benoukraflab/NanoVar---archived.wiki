## NanoVar output files
| Output file suffix | File type | Description |
| :--- | :--- | :--- |
| .output.total.vcf   | VCF file | Total SV output produced as a result of clustered _novel adjacencies_ observed in long read alignments (Contains high false positive SVs). |
| .output.filtered.vcf   | VCF file | A high confident subset of SVs from the output.total.vcf file which were filtered by SV confidence score (Enriched for true SVs). |
| .output.report.html | HTML report   | A summary report for convenient viewing of the run overview and statistics of results. |
| .svread-overlap.tsv | SV-read overlap file | A tab-delimited file that associates SV "leader" reads to its overlapping "supporting" reads for each SV (See below). |

### VCF files
Each line in the VCF file body represents an SV. For SVs that have two breakends, the coordinate of one breakend is stored in the first two columns, while the coordinate of the other breakend is store in the INFO column (Column 8). Below are descriptions of each column.

| Column # | Name | Description | 
| :--- | :--- | :--- |
| 1 | CHROM | Chromosome name of the left breakend of the SV. |
| 2 | POS | Coordinate of the left breakend of the SV. |
| 3 | ID | SV identification code formatted as such: (An assigned unique id)\~(read name of a read supporting the SV). |
| 4 | REF | Not in used (Default as .). |
| 5 | ALT | SV type: Deletion (DEL), Insertion (INS), Tandem duplication (DUP), Inversion (INV), Other kinds of breakends (BND). |
| 6 | QUAL | Confidence score of each SV. |
| 7 | FILTER | Not in used (Default as PASS). |
| 8 | INFO | Contains various information about the SV, see table below. |

#### Column 8 INFO description
| Column # | Name | Description |
| :--- | :--- | :--- |
| 1 | SVTYPE | Secondary SV type classification. |
| 2 | CHR2 | Chromosome name of the right breakend of the SV. |
| 3 | END | Coordinate of the right breakend of the SV. |
| 4 | SCOV | Average number of short-reads supporting the/both breakend(s). |
| 5 | LCOV | Average number of long-reads supporting the/both breakend(s). |
| 6 | NCOV | Average number of long-reads NOT supporting the/both breakend(s). |
| 7 | SVRATIO | Calculated by: LCOV/(LCOV + NCOV). Estimates SV zygosity (1.0 ~ Homozygous, 0.5 ~ Heterozygous). |
| 8 | PROB | Raw probability score before Phred conversion to QUAL confidence scores. |
| 9 | SVLEN | Estimated length of SV in base pairs (Labeled as "SVLEN_UNKN" if SV length cannot be determined). |

_Note that columns are separated by semi-colons ";"._

### HTML report
<<<<<<< HEAD
Please visit the NanoVar report page [here](https://github.com/cytham/nanovar-dev/wiki/NanoVar-report).
=======
Please visit the NanoVar report page [here](https://github.com/benoukraflab/NanoVar/wiki/NanoVar-report).
>>>>>>> 63d7e38063a34d4af88d664ef4be070c5096874b

### SV-read overlap file
This file allows you to search for the names of all the long reads which support a particular SV. The ID of an SV (column 3 of VCF file) is defined by a unique id followed by the read name of a read which produced the SV (aka the "leader" read). The "leader" read can be used to find all other SV supporting reads through this TSV file. This file connects the "leader" read to its "supporting" reads for each SV. See example below. 

| Column 1 (Leader read) | Column 2 (Comma-seperated supporting reads) |
| :--- | :--- |
| (unique_id1)\~(read_name1) | (read_name2)\~(unique_id2),(read_name3)\~(unique_id3) |

In column 1, (unique_id1)\~(read_name1) is the ID of a SV where read_name1 is the read name of a "Leader" read. Its adjacent column (column 2) shows the names of the "supporting" reads (read_name2, read_name3). Please omit the unique id of the "supporting" reads (unique_id2, unique_id3). In order to search for all supporting reads of a SV, you can search the SV ID amongst the file using regular expression (e.g. grep "(unique_id1)\~(read_name1)" sample.svread-overlap.tsv | cut -f 2). Most of the time, there are two entries for each SV ID as a result of having two breakends. The "uniq" command can be piped at the end to retrieve unique lines (e.g. grep "(unique_id1)\~(read_name1)" sample.svread-overlap.tsv | cut -f 2 | sort | uniq). 
