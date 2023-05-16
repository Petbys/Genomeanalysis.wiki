# Determining the reference genome

Utilizing a reference genome when assembling a denovo genome is beneficial. Since the E. Faecium is a well known species with plenty of assembled genomes publicly available it is possible to find a well annotated genome to reference. In this project this [genome ](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009734005.1/) is a used as reference when assembling the genome of the E745 strain.

# Assembly
With Illumina, PacBio and Nanopore sequencing data available there are several different assembly methods to chose from. There are two main methods that has been chosen, Canu and Spades. 

# Assembly - Canu
## Method
Canu uses the Pacbio and Nanopore reads to create an assembly that is later polished with the Illumina reads using Pilon. 

The initial Canu assembly was executed using the following command:

    canu -p E745_2 -d $output genomeSize=3.2m -nanopore $read1 -pacbio $read2 $read3 $read4 $read5 $read6 $read_7

The input for the approximate genome size is utilized and set to the size of the genome of the reference.
## Results
The top 10 largest contigs produced by Canu are displayed in the following table

| #tigID | tigLen | coverage | tigClass | sugRept | sugBubb | sugCirc | numChildren |
| ------ | ------ | -------- | -------- | ------- | ------- | ------- | ----------- |
| 1      | 2767054| 39.02    | contig   | no      | no      | yes     | 13160       |
| 6      | 14593  | 2.69     | contig   | no      | yes     | no      | 5           |
| 8      | 40319  | 30.53    | contig   | no      | no      | yes     | 158         |
| 9      | 16040  | 9.74     | contig   | no      | no      | yes     | 22          |
| 10     | 14926  | 5.79     | contig   | no      | no      | yes     | 12          |
| 11     | 32210  | 13.08    | contig   | no      | no      | no      | 53          |
| 12     | 17977  | 9.04     | contig   | no      | no      | no      | 25          |
| 14     | 26481  | 10.74    | contig   | no      | no      | no      | 38          |
| 760    | 234792 | 24.82    | contig   | no      | no      | no      | 713         |
| 761    | 12295  | 13.85    | contig   | yes     | no      | no      | 21          |

These 10 contigs correspond to a coverage of 179.39%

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

**10 contigs**, 

# Assembly - Spades
Spades uses Nanopore and Illumina reads to create the assembly. These two methods will be evaluated and then the best of the two assemblies will be chosen to be annotated.

Uses nanopore as scaffold to assemble Illumina reads

It was executed using the following command:

    spades.py -1 Illumina_read1 -2 Illumina_read2 --nanopore Nanopore_read -o $output


## spades report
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
| NG50                         | 278298                        |
| N75                          | 156078                        |
| NG75                         | 156078                        |
| L50                          | 4                             |
| LG50                         | 4                             |
| L75                          | 8                             |
| LG75                         | 8                             |
| # misassemblies              | 176                           |
| # misassembled contigs       | 14                            |
| Misassembled contigs length  | 2715231                       |
| # local misassemblies        | 36                            |
| # scaffold gap ext. mis.     | 0                             |
| # scaffold gap loc. mis.     | 0                             |
| # unaligned mis. contigs     | 6                             |
| # unaligned contigs          | 6                             |
| Unaligned length             | 17                            |
| Genome fraction (%)          | 84.267                        |
| Duplication ratio            | 1.036                         |
| # N's per 100 kbp            | 0.00                          |
| # mismatches per 100 kbp     | 389.16                        |
| # indels per 100 kbp         | 14.63                         |
| Largest alignment            | 137660                        |
| Total aligned length         | 2548881                       |
| NA50                         | 24242                         |
| NGA50                        | 25233                         |
| NA75                         | 4045                          |
| NGA75                        | 9362                          |
| LA50                         | 32                            |
| LGA50                        | 28                            |
| LA75                         | 92                            |
| LGA75                        |                              |


# Polishing - Pilon

Pilon [manual](https://github.com/broadinstitute/pilon/wiki/Requirements-&-Usage) Illumina reads were mapped to the canu assembled gemnome to polish the alignment.

In order to do the polishing, the Illumina reads are mapped to the canu alignment. And the aligned Illumina reads are sorted and converted to .bam format

Then pilon can be run with the --frags setting for paired Illumina reads

    java -jar $PILON_HOME/pilon.jar --genome $input --frags Illumina_reference_aligned.sorted.bam --outdir $output

# Questions
- What information can you get from the plots and reports given by the assembler (if you get any)? 

Contig size and coverage might be the ones of most importance. The rest of the information is gathered in the evaluation step.

- What intermediate steps generate informative output about the assembly? 

Correction, Trimming and unitgging.

- How many contigs do you expect? How many do you obtain? 

In the paper by Zhang, the genome of the E745 strain is described to have one chromosome and 6 plasmids. Hence, a perfect assembly would obtain 7 contigs. Canu produces 10 contigs and Spades produced 79.

- What is the difference between a ‘contig’ and a ‘unitig’? 

contigs and unitigs are assembled DNA sequences, contigs are continuous stretches of a genome or chromosome obtained by assembling overlapping reads, whereas unitigs represent unique sequence paths through the assembly graph and are free from sequencing errors and ambiguities. Unitigs are more refined representations of the genome and are particularly useful for analyzing unique genomic features.

- What is the difference between a ‘contig’ and a ‘scaffold’? 

 contigs are contiguous DNA sequences obtained by assembling reads, while scaffolds are representations of the assembly that connect and order contigs based on additional information. Contigs provide information about local regions of the genome, while scaffolds provide a higher-level organization and linkage between contigs. Scaffolding improves the contiguity and overall accuracy of the genome assembly by bridging gaps and providing insights into the relative positions and orientations of contigs.

- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?

K-mers are contiguous subsequences of length k from the DNA sequence. The choice of k-mer size depends on the specific application and the characteristics of the sequence data. A smaller k-mer size (e.g., k=20) can reduce the chance of missing rare or low abundance sequences, increase the sensitivity of detection, and improve the accuracy of error correction. However, a small k-mer size can result in more false positives and increase the computational complexity of the analysis.

On the other hand, a larger k-mer size (e.g., k=100) can reduce the number of false positives and increase the specificity of detection. It can also reduce the computational complexity of the analysis by reducing the number of k-mers that need to be considered. However, a larger k-mer size may miss rare or low abundance sequences, and it may result in less accurate error correction.

Therefore, the choice of k-mer size should be carefully considered based on the specific application and the characteristics of the sequence data. 

Canu 16-mer for correction, 22-mer for trimming and 22-mer for unitigging. Which all are of the smaller k-mer size.

- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing? - How different do different assemblers perform for the same data? - Can you see any other letter apart from AGTC in your assembly? If so, what are
those
