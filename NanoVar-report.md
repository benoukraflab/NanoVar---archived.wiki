## About
The NanoVar report is an output file that reports the run details, results summary, and quality control statistics of a NanoVar run. It is a convenient and quick way to visualize results and evaluate the credibility of a run. The report is in HTML format and can be viewed using a web browser (e.g. Chrome, Firefox). Please note that the report is not a standalone file and has to be placed within the directory of "nanovar_results" when it is accessed as it requires other supporting files in the same directory.

### i. Run details
<p style="text-align:center;"><img src="images/nanovar_run_details.png" width="670" align="middle" alt="run_details"></p>

<p style="text-align:center;"><img src="images/nanovar_run_details.png" width="670" alt="Logo"></p>

This table reports basic information such as the full paths to the input files (sample long-read FASTA and reference genome), the full path to the output filtered VCF file, and the SV score threshold used for the true SV enrichment.

### ii. Results
#### Fig 1. Table of output SVs
[ ![images/table.png](images/table.png) ](images/table.png)
_Click image to enlarge_

This table contains characterized SV information for the **top 1000 SVs** in the filtered VCF file ranked by confidence score (Column 8). The table can be customized by display order according to any columns, or by searching for specific SVs using the search box. The customized table can be exported in CSV or MS Excel formats, or copied to clipboard as a tab-separated text. Below are descriptions of each column.

| Column # | Name | Description |
| :--- | :--- | :--- |
| 1 | # | A numerical index number for each SV. |
| 2 | SV type | Type of SV: Deletion (DEL), Insertion (INS), Tandem duplication (DUP), Inversion (INV), Other kinds of breakends (BND). |
| 3 | Chrom1 | Chromosome name of the left breakend of the SV. |
| 4 | Pos1 | Coordinate of the left breakend of the SV. |
| 5 | Chrom2 | Chromosome name of the right breakend of the SV. |
| 6 | Pos2 | Coordinate of the right breakend of the SV. |
| 7 | Length | Estimated length of SV in base pairs. |
| 8 | Score | Raw probability score before Phred conversion to QUAL confidence scores. |
| 9 | No. of breakend-sup reads | Average number of long-reads supporting the/both breakend(s). |
| 10 | No. of breakend-opp reads | Average number of long-reads NOT supporting the/both breakend(s). |
| 11 | Breakend read ratio | Same as SVRATIO in VCF (See [Output](https://github.com/benoukraflab/NanoVar/wiki/Output)). Estimates SV zygosity (1.0 ~ Homozygous, 0.5 ~ Heterozygous). |
| 12 | No. of breakend-sup short reads | Average number of short-reads supporting the/both breakend(s). |
| 13 | SV ID | Shortened SV identification code formatted as such: (An assigned unique id)\~(first eight characters of the read name of a SV supporting read). |

#### Fig 2. Distribution of SV types
![images/sv_type_donut.png](images/sv_type_donut.pngg)

<p style="text-align:center;"><img src="images/sv_type_donut.png" width="520" align="midd
le" alt="donut"></p>

A donut chart showing the distribution of the different SV types characterized in the sample.

#### Fig 3. Size distribution of SVs across SV types
![images/sv_lengths.png](images/sv_lengths.pngg)

<img src="images/sv_lengths.png" width="500" align="middle">

Bar-charts displaying the size distribution of each SV types for SVs characterized in the sample. The sizes of tandem duplications are not be determined by NanoVar.

#### Fig 4. Scatter plot between SV confidence score and read ratio
![images/scatter1.png](images/scatter1.pngg)

<img src="images/scatter1.png" width="500" align="middle">

Scatter plot showing the confidence score and breakend read ratio of each SV characterized in the sample. Each point in the plot represents an SV. Generally, a positive correlation should be observed in the plot. SVs with a breakend read ratio of <0.3 would usually have a confidence score of <2.6 and be removed from the filtered VCF file together with all other SVs that fall below the threshold score (red line).

#### Fig 5. Scatter plot between SV confidence score and read depth
![images/scatter2.png](images/scatter2.pngg)

<img src="images/scatter2.png" width="500" align="middle">

Scatter plot showing the confidence score and supporting read depth of each SV characterized in the sample. Each point in the plot represents an SV. The plot should show a positive correlation between the two variables. SVs with only a single breakend-supporting read should fall below the threshold value of 2.6 (red line) and be removed from the filtered VCF file together with all other SVs that fall below the threshold score.

### iii. Quality control (QC) statistics
#### Fig 6. Distribution of read lengths of input FASTA
![images/read_length_dist.png](images/read_length_dist.pngg)

<img src="images/read_length_dist.png" width="500" align="middle">

Histogram showing the distribution of read lengths of the long reads from the input sample FASTA file. Ideally, majority of the reads should have lengths more than 1000 bases for reliable SV characterization analysis by NanoVar.

#### Fig 7. Depth of coverage across genome
![images/depth_of_coverage.png](images/depth_of_coverage.pngg)

<img src="images/depth_of_coverage.png" width="500" align="middle">

This plot shows the estimated depth of coverage across the reference genome by mapped long reads of the input sample. The curve is estimated from calculating the read depth across 10000 random points in the reference genome. Ideally, the plot should look similar to the one shown here or has a curve that is shifted more toward the right. For comprehensive SV discovery, the peak of the curve should be more than or close to 4X depth of coverage as shown in the plot here.