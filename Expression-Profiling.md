# RNA Mapping

## Burrows-Wheeler Aligner

The sample consists of 3 sequencing runs for each of the two mediums, brain heart infusion and human blood serum. The raw RNA data used in this project is generated from Trimmomatic. Hence the RNA data that is used for the mapping is the paired output from Trimmomatic. The 6 different sequencing data is run separately using BWA mem.

    bwa mem $Assembly $RNA_1_1_BH $RNA_1_2_BH | samtools view -b | samtools sort -o $Output/RNA_map_BH_paired_ERR1797972.bam
    bwa mem $Assembly $RNA_2_1_BH $RNA_2_2_BH | samtools view -b | samtools sort -o $Output/RNA_map_BH_paired_ERR1797973.bam
    bwa mem $Assembly $RNA_3_1_BH $RNA_3_2_BH | samtools view -b | samtools sort -o $Output/RNA_map_BH_paired_ERR1797974.bam

    bwa mem $Assembly $RNA_1_1_Serum $RNA_1_2_Serum | samtools view -b | samtools sort -o $Output/RNA_map_Serum_paired_ERR1797969.bam
    bwa mem $Assembly $RNA_2_1_Serum $RNA_2_2_Serum | samtools view -b | samtools sort -o $Output/RNA_map_Serum_paired_ERR1797970.bam
    bwa mem $Assembly $RNA_3_1_Serum $RNA_3_2_Serum | samtools view -b | samtools sort -o $Output/RNA_map_Serum_paired_ERR1797971.bam

## Questions
What percentage of your reads map back to your contigs? Why do you think that
is?
- What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
- What percentage of reads map to genes?
- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?
- What do you interpret from your read coverage differences across the genome?
- Do you see big differences between replicates?


# RNA Count

For the expression profiling HTseq is used to count genes in the annotated genome to which the RNA reads are mapped.

## HTseq

    for file in $BWA_Dir/*.bam 
    do
    base=$(basename "$file" .bam)
    htseq-count -f bam -r pos -i locus_tag -t CDS -c ${base}_count.csv $file $Annotation
    done
## Questions
What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed? - In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?


# Expression profiling

The counts of the expressed genes are exported to DESeq2 for statistical analysis of the expression.

## DESeq2

Taking the 30 genes with highest difference in expression. 

    sigRes <- res[which(res$padj < 0.001 & (res$log2FoldChange < -5 | res$log2FoldChange > 7)),]

![Log fold change](https://github.com/Petbys/Genomeanalysis/blob/main/LFCvsCounts.png)

| Gene           | Name                                                | Bio                                               | Mol                                                     | Component                          | Upregulated |
|----------------|-----------------------------------------------------|---------------------------------------------------|---------------------------------------------------------|------------------------------------|-------------|
| MHPDDMCC_00189 | None                                                | regulation of DNA-templated transcription           | DNA-binding transcription factor activity               | None                               | FALSE       |
| MHPDDMCC_00190 | Tagatose/fructose phosphokinase                     | carbohydrate metabolic process                    | phosphotransferase activity, alcohol group as acceptor | None                               | FALSE       |
| MHPDDMCC_00191 | None                                                | phosphoenolpyruvate-dependent sugar phosphotransferase system | protein-N(PI)-phosphohistidine-sugar phosphotransferase activity  | membrane                           | FALSE       |
| MHPDDMCC_00305 | Glycosyl transferase, family 8                       | None                                              | glycosyltransferase activity                           | None                               | TRUE        |
| MHPDDMCC_00306 | Glycosyl transferase, family 8                       | None                                              | glycosyltransferase activity                           | None                               | TRUE        |
| MHPDDMCC_00308 | Mg2+ transporter protein, CorA-like/Zinc transport protein ZntB  | transmembrane transport, metal ion transport | metal ion transmembrane transporter activity           | membrane                           | TRUE        |
| MHPDDMCC_00309 | Short-chain dehydrogenase/reductase SDR              | None                                              | oxidoreductase activity                                | None                               | TRUE        |
| MHPDDMCC_00517 | None                                                | None                                              | None                                                    | None                               | TRUE        |
| MHPDDMCC_00570 | Phosphoribosylglycinamide synthetase                 | purine nucleobase biosynthetic process             | ATP binding, metal ion binding , phosphoribosylamine-glycine ligase activity | None                               | TRUE        |
| MHPDDMCC_00571 | Bifunctional purine biosynthesis protein PurH-like  | purine nucleotide biosynthetic process             | IMP cyclohydrolase activity                            | None                               | TRUE        |
| MHPDDMCC_00572 | Phosphoribosylglycinamide formyltransferase          | Biosynthetic process, de novo IMP Biosynthetic process | phosphoribosylaminoimidazolecarboxamide formyltransferase activity  | None                               | TRUE        |
| MHPDDMCC_00573 | Phosphoribosylformylglycinamidine cyclo-ligase       | 'de novo' IMP biosynthetic process                 | phosphoribosylformylglycinamidine cyclo-ligase activity | None                               | TRUE        |
| MHPDDMCC_00574 | Amidophosphoribosyltransferase                       | purine nucleobase biosynthetic process             | amidophosphoribosyltransferase activity                | None                               | TRUE        |
| MHPDDMCC_00575 | Phosphoribosylformylglycinamidine subunit PurL       | 'de novo' IMP biosynthetic process                 | phosphoribosylformylglycinamidine synthase activity    | None                               | TRUE        |
| MHPDDMCC_00576 | Phosphoribosylformylglycinamidine synthase subunit PurQ | 'de novo' IMP biosynthetic process  | phosphoribosylformylglycinamidine synthase activity    | None                               | TRUE        || MHPDDMCC_00577 | Phosphoribosylformylglycinamidine synthase subunit PurS | None | None | None | TRUE |
| MHPDDMCC_00578 | Phosphoribosylaminoimidazole-succinocarboxamide synthase | purine nucleotide biosynthetic process, cobalamin biosynthetic process | phosphoribosylaminoimidazolesuccinocarboxamide synthase activity | None | TRUE |
| MHPDDMCC_00821 | Acetyl-CoA carboxylase, biotin carboxylase | None | ATP binding, metal ion binding, ligase activity | None | FALSE |
| MHPDDMCC_00822 | Beta-hydroxydecanoyl thiol ester dehydrase, FabA/FabZ | fatty acid biosynthetic process | hydro-lyase activity | None | FALSE |
| MHPDDMCC_00823 | Acetyl-CoA biotin carboxyl carrier  | fatty acid biosynthetic process | acetyl-CoA carboxylase activity | acetyl-CoA carboxylase complex | FALSE |
| MHPDDMCC_00824 | Beta-ketoacyl synthase | fatty acid biosynthetic process | acyltransferase activity | None | FALSE |
| MHPDDMCC_00825 | Short-chain dehydrogenase/reductase SDR | fatty acid biosynthetic process | NAD binding | None | FALSE |
| MHPDDMCC_00826 | Malonyl CoA-acyl carrier protein transacylase | None | transferase activity | None | FALSE |
| MHPDDMCC_00827 | Acyl carrier protein (ACP) | fatty acid biosynthetic process | None | None | FALSE |
| MHPDDMCC_01325 | None | None | None | None | FALSE |
| MHPDDMCC_01832 | Lactose permease-like  | sodium ion transport,carbohydrate transport | transmembrane transporter activity, symporter activity | membrane | FALSE |
| MHPDDMCC_02131 | Phosphotransferase system, cellobiose-type IIC component  | phosphoenolpyruvate-dependent sugar phosphotransferase system | protein-N(PI)-phosphohistidine-sugar phosphotransferase activity | membrane | TRUE |
| MHPDDMCC_02280 | Solute-binding protein family 5  | transmembrane transport | None | ATP-binding cassette (ABC) transporter complex | TRUE |
| MHPDDMCC_02282 | None | transmembrane transport | None | Membrane | TRUE |
| MHPDDMCC_02968 | None | phosphoenolpyruvate-dependent sugar phosphotransferase system | protein-N(PI)-phosphohistidine-sugar phosphotransferase activity | membrane | FALSE |

## Questions

- If your expression results differ from those in the published article, why could it be?
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant? - Do you need a normalization step? What would you normalize against? Does
DESeq do it? - What would you do to increase the statistical power of your expression analysis? - In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data?








