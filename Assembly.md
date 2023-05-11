With Illumina, PacBio and Nanopore sequencing data available there are several different assembly methods to chose from. There are two main methods that has been chosen, Canu and Spades. 

# Determining reference genome

Utilizing a reference genome when assembling a denovo genome is beneficial. Since the E. Faecium is a well known species with plenty of assembled genomes publicly available it is possible to find a well annotated genome to reference. In this project this [genome ](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009734005.1/) is a used as reference when assembling the genome of the E745 strain.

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
# Assembly with Spades
Spades uses Nanopore and Illumina reads to create the assembly. These two methods will be evaluated and then the best of the two assemblies will be chosen to be annotated.
With Illumina, PacBio and Nanopore sequencing data available there are several different assembly methods to chose from. There are two main methods that has been chosen, Canu and Spades. These two methods will be evaluated and then the best of the two assemblies will be chosen to be annotated.

# Determining reference genome

Utilizing a reference genome when assembling a denovo genome is beneficial. Since the E. Faecium is a well known species with plenty of assembled genomes publicly available it is possible to find a well annotated genome to reference. In this project this [genome ](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009734005.1/) is a used as reference when assembling the genome of the E745 strain.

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
# Assembly with Spades
Spades uses Nanopore and Illumina reads to create the assembly. 

It was executed using the following command:

   spades.py -1 Illumina_read1 -2 Illumina_read2 --nanopore Nanopore_read -o $output

