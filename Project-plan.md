# Project plan
## Overview of the project
**Aim** The aim with this project is to assemble the genome of _Enterococcus faecium E745_ strain and investigate the gene expression levels under growth in different mediums based on the profiling techniques RNA-seq and Tn-seq. Using the data gathered in the article _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_ by Zhang et al, this project will further investigate the reproducibility of the results and analyses presented in the the article. 
***
**Sample** The vancomycin resistant E745 strain of _Enterococcus faecium_ was used in the study. The strain was gather from a - clade A-1 strain (concluded from assembly and phylogeny) that was isolated from a rectal swab of a patient (nephrology ward, Netherlands, 2000). The sample was grown in heat treated human serum and brain heart infusion broth at 37°C. 
***
**Data** The data used in this project is comprised of the following
| Type      | Technique | Data   |
| :---        |    :----:   |          ---: |
| Genome sequencing    |Illumina, PacBio, Nanopore | FASTQ,BAM  |
| RNA-seq      | Illumina | FASTQ   |
| Tn-seq      | Illumina | FASTQ   |

 Illumina, PacBio and Nanopore genome sequence data,
## Method - Analysis/softwares
|Genome assembly| Analysis      | Data | Software   |
|:----:| :---        |    :----:   |          ---: |
|1| Quality check     | FASTQ | FastQC  |
|2| Preprossing     | FASTQ | Trimmomatic  |
|3| Quality check     | FASTQ | FastQC  |
|4| Genome assembly PacBio and Nanopore      | FASTA | Canu  |
|5| Genome assembly Illumina      |  FASTQ| Spades  |
|6| Combine and align assemblies      |  BAM| BWA,Pilon  |
|7| Assembly evaluation     | Assembly | Quast  |
|8| Annotation    | Assembly | Prokka  |
## time frame
- attention to checkpoints
- plan for long running times
seminar
project planning
execution
## Data management plan
Keep track of what you have and where to find it
sort into raw data and trimmed files

