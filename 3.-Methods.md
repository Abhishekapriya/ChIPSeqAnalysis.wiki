To elucidate the regulatory potential of these factors, we analyzed publicly available ChIP-seq data, which we analyzed using a standard pipeline as illustrated in the Workflow process overview:

![Workflow process overview](https://github.com/Abhishekapriya/ChIPSeqAnalysis/blob/main/Images/Workflow.png)

_The steps that are interlinked have been highlighted in similar colour scheme. The input content and filetype are represented to the left of each step and the output content and file type to the right of each step. The tools used for each step are mentioned under the step itself._

***

The Chip-seq data of TFs was obtained from [Faure et al., Genome Research, Nov. 201233; ArrayExpress accession number E-MTAB-941.](https://github.com/Abhishekapriya/ChIPSeqAnalysis/blob/main/Papers/TFPaper.pdf)

The histone marks data was obtained from [Villar et al., Cell, Jan. 201534; ArrayExpress accession number E-MTAB-2633.](https://github.com/Abhishekapriya/ChIPSeqAnalysis/blob/main/Papers/HMPaper.pdf)


***

The steps of the process with the samples of respective codes used for the Chip-seq analysis are detailed below.


### 1. Quality control (QC) 
The fastq files of each set of factors were subjected to QC analysis through FastQC (version 0.11.8) and then compiled to give a single, comprehensive report using MultiQC (version 1.9). The following commands were run for FastQC and MultiQC before and after trimming:

> ```> fastqc *.fastq.gz```
 ```> multiqc *.zip```



### 2. Adapter trimming
Adapter ligation is a part of library construction in NGS experiments. It is done as adapters acts as binding site to prepare for the sequencing reaction to capture endogenous small RNA inserts. The short insert size causes the 3’ adapter sequence to be included in raw data reads and it becomes mandatory to remove the adapter from these reads. Here, adapters at the end of reads were trimmed using Trimmomatic (version 0.36). Initially, comparison of Trimmomatic versus TrimGalore was done and Trimmomatic gave better, more consistent results and was thus chosen. Trimmed files were also subjected to QC analysis through FastQC and MultiQC as detailed in the step above. This ensured appropriate quality of the read data. Example of trimming command used for one of the samples is as below:

> `> trimmomatic SE -phred33 INPUT2_C57BL6xAJ_do28mmuC57AJ1CRI01_ERR136982.fastq.gz Input_2_out.fastq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:30`



### 3. Alignment 
The trimmed reads were aligned to the most recent reference mouse (mm10) genome via BWA (version 0.7.17)  using the “mem” option which aligns query sequences (reads and reference) with the BWA-MEM algorithm (seeds alignments with maximal exact matches (MEMs), then extends seeds with Smith-Waterman algorithm (SW)). The set of commands given below for alignment of one of the samples were run for all the samples subsequently: 

> `>  bwa mem -M /crex/proj/sllstore2017022/Abhi_folder/Data/Ref/mm10_bt2_refgenome/GRCm38.p6.genome.fa /crex/proj/sllstore2017022/Abhi_folder/Data/Trimming/Trimmomatic/Input_2_out.fastq.gz > Aligned_Input_2.sam`

> `>  samtools view -bS Aligned_Input_2.sam > Aligned_Input_2.bam`

> `>  samtools sort Aligned_Input_2.sam > Aligned_Input_2.bam`

> `>  samtools index Aligned_Input_2.bam`



### 4. Filtering 
The blocklisted regions of the genome have unstructured and anomalous signals in sequencing experiments irrespective of experiment. This necessitates their removal, otherwise they would lead to inaccuracy in downstream analysis35. Removal of reads mapping to blocklisted regions was done using NGSUtils (version 0.5.9), with the option “excludebed” which removes reads that are in any of the regions from the given BED file. The following command used for the example was applied on all the samples to remove blocklisted regions:

> ```> bamutils filter Aligned_Input_2.bam  \```
```Input_2_BL.bam \```
```-excludebed/proj/uppstore2018110/Chris/ChIP_Seq/191129_ChIP_Seq_analysis/mm10-blacklist.v2.bed  nostrand```

PCR duplicates are formed by multiple PCR products from the same template molecule, binding on the flow cell. Variant calling is a conclusion that there is a nucleotide difference in comparison to a reference at a given position in a genome. These duplicates need to be removed to avoid false positives (an error where the variant is incorrectly indicated to be present when in reality it is not)36. Removal of reads that are marked as duplicates was done using SAMtools (version 1.10). The options used were “sort” which sorts the data by read names instead of chromosomal coordinates, followed by “fixmate” that fills in mate coordinates and inserts size fields and finally the “markdup” option that marks duplicate alignments in a coordinate sorted file. The following set of commands used for the example was applied on all the samples to remove duplicates:

>`> samtools sort -n -o Input_2_nsort_BL.bam -@ 10  Input_2_BL.bam`
`> samtools fixmate -m Input_2_nsort_BL.bam Input_2_nsort_BL_fix.bam`
`> samtools sort -o Input_2_psort_BL_fix.bam -@ 10  Input_2_nsort_BL_fix.bam`
`> samtools markdup Input_2_psort_BL_fix.bam Input_2_psort_BL_mkdup.bam`



During alignment, some reads can get aligned to multiple locations due to repetitive regions in the genome. This would lower the accuracy of the further downstream analysis and so needs to be removed37. Reads that map to multiple locations were also removed using SAMtools (version 1.10). The following command used for the example was applied on all the samples to remove reads aligned to multiple regions:

> `>  samtools view -b -q 20 -@ 10 Input_2_psort_BL_mkdup.bam -o Input_2_psort_BL_mkdup_mum.bam`


### 5. Fingerprint plot 
This was obtained using deepTools (version 3.3.2). Here the indexed BAM file of each sample is used to obtain cumulative read coverages for each sample. Then, reads overlapping with a window of specified length are counted. These counts are then sorted and plotted to obtain the fingerprint plots. The plot helps determine the differentiation of ChIP-seq sample signal from the control sample’s background distribution of reads. The plot aids in assessing the quality of the enrichment in the ChIP. The following command is used on one group of data, the same was then altered and applied to each group of data, to obtain fingerprint plots for all the samples:

> `> plotFingerprint \`
> `-b Input_1_psort_BL_mkdup_mum.bam Input_2_psort_BL_mkdup_mum.bam Input_3_psort_BL_mkdup_mum.bam FOXa1_ChIP1_psort_BL_mkdup_mum.bam FOXa1_ChIP2_psort_BL_mkdup_mum.bam FOXa2_ChIP1_02_psort_BL_mkdup_mum.bam FOXa2_ChIP1_03_psort_BL_mkdup_mum.bam FOXa2_ChIP2_psort_BL_mkdup_mum.bam \`
> `--labels Input_1 Input_2 Input_3  Foxa1_ChIP1 FOxa1_ChIP2 Foxa2_ChIP1_02 Foxa2_ChIP1_03 Foxa2_ChIP2  \`
> `--minMappingQuality 30 --skipZeros \`
> `--numberOfSamples 50000 \`
> `-T "Fingerprints of FoxA1/2 in mouse liver vs Input"  \`
> `--plotFile FoxA_1_2_Ordered_fingerprints.pdf \`
> `--outRawCounts fingerprints_ordered.tab`


### 6. Peak calling 
Calling broad/narrow peaks was done using MACS2 (version 2.1.2). Peak calling is a computational method used when performing ChIP sequencing experiments, to identify genomic regions that are enriched with sequence reads in comparison to the negative control38. This helps define protein-DNA binding sites. The peak calling command for one of the samples is given below, the same was modified and applied to all the samples:

> `>  macs2 callpeak -t FOXa1_ChIP1_psort_BL_mkdup_mum.bam -c  Input_2_psort_BL_mkdup_mum.bam  -n MACS2_PeakCalling --outdir MACS2_Foxa1_ChIP1 -g 2308125349 -q 0.05`

Genome Browser annotation tracks are based on files in line-oriented format. Here, every line gives information needed for the track. Browser lines, track lines, and data lines form the annotation file39. Bedgraph is an accepted track file format. Here, it was obtained from the “bam” format input file. 


### 7. Bedgraph file creation 
This was done using deepTools (version 3.3.2) using the option “bamCoverage” and specifying the output format as bedgraph. This is a format that preserves data in original state and displays continuous-value data in track format. The command for obtaining bedgraph file from bam format file is as below and the same was modified and applied to all samples:

> `>  bamCoverage --bam Input_2_psort_BL_mkdup_mum.bam --outFileName Input_2.bedgraph \`
`--effectiveGenomeSize 2308125349 --extendReads 75 --binSize 50 \`
`--outFileFormat bedgraph`

### 8. Data visualization 
This is done by creating a session file containing bedGraph tracks on UCSC genome browser. The required tracks in bedgraph format with header modified as per UCSC requirement are then uploaded and regions of the genome visualized. This gives an understanding of the location and distribution of the binding sites in different genomic regions.