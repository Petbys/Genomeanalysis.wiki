

# Quast

To check the quality, quast was run for all the assemblies. Together with reference genome [Genome](https://www.ncbi.nlm.nih.gov/data-hub/genome/?taxon=1352&reference_only=true) the following command was run.

    quast.py $input -r $reference -o $output --gene-finding

For all the assemblies, the visualization with quast showed that there were a lot of misassemblies. So to further investigate the quality of the assemblies, MUMmer plot was used.




## Canu

The Canu assembly resulted in 10 contigs of with the longest being 2,767,054 bp long. The long contig most likely corresponds to the bacterial chromosomes and the remaining ones, shorter than 50 000 bp, corresponds to the 8 plasmids present in the E745 strain.

One of the contigs is misassembled. This contig is 2,767,054 long.

### Quast report

|                              |                               |
|------------------------------|-------------------------------|
| # contigs (>= 10000 bp)      | 10                            |
| # contigs (>= 25000 bp)      | 5                             |
| # contigs (>= 50000 bp)      | 2                             |
| Total length (>= 0 bp)       | 3176687                       |
| Total length (>= 50000 bp)   | 3100856                       |
| # contigs                    | 3001846                       |
| Largest contig               | 10                            |
| Total length                 | 3176687                       |
| Reference length             | 2919198                       |
| GC (%)                       | 37.75                         |
| Reference GC (%)             | 37.88                         |
| N50                          | 2767054                       |
| L50                          | 1                             |
| # misassemblies              | 190                           |
| # misassembled contigs       | 1                             |
| Misassembled contigs length  | 2767054                       |
| # local misassemblies        | 37                            |
| # unaligned contigs          | 3+7                           |
| Unaligned length             | 577951                        |
| Genome fraction (%)          | 84.947                        |

## Spades

The Spades assembly resulted in 79 contigs. All of the being significantly smaller than the canu assembly. The largest one is only 550,349     nt long.

### Quast report

|                              |                               |
|------------------------------|-------------------------------|
| # contigs (>= 0 bp)          | 79                            |
| # contigs (>= 1000 bp)       | 26                            |
| # contigs (>= 5000 bp)       | 23                            |
| # contigs (>= 10000 bp)      | 21                            |
| # contigs (>= 25000 bp)      | 18                            |
| # contigs (>= 50000 bp)      | 13                            |
| Total length (>= 0 bp)       | 3119065                       |
| Total length (>= 1000 bp)    | 3108806                       |
| Total length (>= 5000 bp)    | 3100817                       |
| Total length (>= 10000 bp)   | 3086190                       |
| Total length (>= 25000 bp)   | 3044246                       |
| Total length (>= 50000 bp)   | 2873328                       |
| # contigs                    | 27                            |
| Largest contig               | 550349                        |
| Total length                 | 3109325                       |
| Reference length             | 2919198                       |
| GC (%)                       | 37.65                         |
| Reference GC (%)             | 37.88                         |
| N50                          | 278298                        |
| L50                          | 4                             |
| # misassemblies              | 176                           |
| # misassembled contigs       | 14                            |
| Misassembled contigs length  | 2715231                       |
| # local misassemblies        | 36                            |
| # unaligned contigs          | 6                             |
| Unaligned length             | 17                            |
| Genome fraction (%)          | 84.267                        |



## Canu + Pilon

The polishing with pilon did not have a significant impact on the assembly. The resulting report is very similar to the Canu, however, with polishing with Illumina reads there is a higher likelihood of correct resemblance to the sequence genome. Hence, moving forward, the Canu + Pilon assembly will be used instead of the Canu assembly.

### Quast report

| Metric                     | Value    |
|----------------------------|----------|
| contigs (>= 0 bp)          | 10       |
| contigs (>= 25000 bp)      | 5        |
| contigs (>= 50000 bp)      | 2        |
| Total length (>= 0 bp)     | 3177288  |
| Total length (>= 25000 bp) | 3101434  |
| Total length (>= 50000 bp) | 3002331  |
| # contigs                  | 10       |
| Largest contig             | 2767448  |
| Total length               | 3177288  |
| Reference length           | 2919198  |
| GC (%)                     | 37.74    |
| Reference GC (%)           | 37.88    |
| N50                        | 2767448  |
| NG50                       | 2767448  |
| N75                        | 2767448  |
| NG75                       | 2767448  |
| L50                        | 1        |
| L75                        | 1        |
| # misassemblies            | 190      |
| # misassembled contigs     | 1        |
| Misassembled contigs length| 2767448  |
| # local misassemblies      | 37       |
| # scaffold gap ext. mis.   | 0        |
| # scaffold gap loc. mis.   | 0        |
| # unaligned mis. contigs   | 5        |
| # unaligned contigs        | 3 + 7 part|
| Unaligned length           | 578224   |
| Genome fraction (%)        | 85.062   |
| Duplication ratio          | 1.047    |
| # mismatches per 100 kbp   | 391.64   |

## Questions

- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

The choice of the best measure to summarize the quality of an assembly depends on the specific goals and requirements of the analysis. The  overall contiguity is best summarized by the N50 measure. For gene content, completeness  or the number of ORFs may be more relevant. For these assembly, it is best to consider multiple metrics together to obtain a comprehensive evaluation of the assembly quality.

- How does your assembly compare with the reference assembly? What can have
caused the differences? 

The reference assembly has only one chromosome and one plasmid compared to the assembly of the E745 strain obtained in Zhangs paper. The Chromosome is assembled as one complete sequence using Canu + Pilon, however, as later showcased in the synteny comparison, there are both inversions and translocations in the sequence compared to the reference. Since the chromosome is circular, there is room for such synteny changes in the assembly. Which could be evaluated and fixed by remapping reads and trying to get a better alignment of the reads. 

- Why do you think your assembly is better/worse than the public one? 



# MUMmerplot

MUMmer generates a dot plot that is used to visualize the contiguity of the assembly compared to the reference genome.

    nucmer --mum -p nucmer_spades $reference $input
    mummerplot -p nucmer_spades --png -l ./nucmer_spades.delta


## Spades


![Spades](https://github.com/Petbys/Genomeanalysis/blob/main/nucmer_spades.png)


## Canu + Pilon

![Pilon](https://github.com/Petbys/Genomeanalysis/blob/main/nucmer_plion.png)

The plots of the two different assemblies gave different similarity toward the reference genome. Canu + Pilon had a good sequence similarity and contiguity however with translocations and inversions. Whilst the Spades assembly has very good synteny with worse contiguity and sequence identity toward the reference.

# ACT

ACT is used to visualize the alignment of the assembled genome to the reference genome.

In order to visualize the synteny comparison with ACT, a blast alignment must first be conducted.
A local database with the reference genome is set up and which is then used to align the assembly with.

    makeblastdb -in $reference -title Assembly_db -dbtype nucl -out $output/Assembly_db
    cd $output
    blastn -db Assembly_db -query $input1 -out $output/Canu_Pilon_blast.blastn -outfmt 6
    blastn -db Assembly_db -query $input2 -out $output/Spades_blast.blastn -outfmt 6
 

## Pilon 

![ACT_Canu_Pilon](https://github.com/Petbys/Genomeanalysis/blob/main/act_Canu_pilon_cutoff_11188.png)

This clearly visualizes that there is a significant amount of inversions and translocations between the assembled genome and the reference genome. Since the reference genome should be very similar to the strain that is investigated, the synten showcased in the image is most probably due to errors in the assembly

## Spades


![Spades](https://github.com/Petbys/Genomeanalysis/blob/main/act_spades_min_cutoff_2508.png)

- How relevant is the output format that you choose?
- How do the resulting hits vary when you change the minimum e-value?
- How is the alignment score calculated?
- How important is the number of threads when you blast against a database, or
against a particular sequence?


