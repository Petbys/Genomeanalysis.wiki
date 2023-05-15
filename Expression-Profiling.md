# RNA Mapping

## Burrows-Wheeler Aligner

The sample consists of 3 sequencing runs for each of the two mediums, brain heart infusion and human blood serum. The raw RNA data used in this project is generated from Trimmomatic. Hence the RNA data that is used for the mapping is the paired output from Trimmomatic. The 6 different sequencing data is run separately using BWA mem.

    bwa mem $Assembly $RNA_1_1_BH $RNA_1_2_BH | samtools view -b | samtools sort -o $Output/RNA_map_BH_paired_ERR1797972.bam
    bwa mem $Assembly $RNA_2_1_BH $RNA_2_2_BH | samtools view -b | samtools sort -o $Output/RNA_map_BH_paired_ERR1797973.bam
    bwa mem $Assembly $RNA_3_1_BH $RNA_3_2_BH | samtools view -b | samtools sort -o $Output/RNA_map_BH_paired_ERR1797974.bam

    bwa mem $Assembly $RNA_1_1_Serum $RNA_1_2_Serum | samtools view -b | samtools sort -o $Output/RNA_map_Serum_paired_ERR1797969.bam
    bwa mem $Assembly $RNA_2_1_Serum $RNA_2_2_Serum | samtools view -b | samtools sort -o $Output/RNA_map_Serum_paired_ERR1797970.bam
    bwa mem $Assembly $RNA_3_1_Serum $RNA_3_2_Serum | samtools view -b | samtools sort -o $Output/RNA_map_Serum_paired_ERR1797971.bam

# RNA Count

For the expression profiling HTseq is used to count genes in the annotated genome to which the RNA reads are mapped.

## HTseq

    for file in $BWA_Dir/*.bam 
    do
    base=$(basename "$file" .bam)
    htseq-count -f bam -r pos -i locus_tag -t CDS -c ${base}_count.csv $file $Annotation
    done


# Expression profiling

The counts of the expressed genes are exported to DESeq2 for statistical analysis of the expression.

## DESeq2

Taking the 30 genes with highest difference in expression. 

    sigRes <- res[which(res$padj < 0.001 & (res$log2FoldChange < -5 | res$log2FoldChange > 7)),]

![Log fold change](https://github.com/Petbys/Genomeanalysis/blob/main/LFCvsCounts.png)

