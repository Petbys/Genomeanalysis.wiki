# Project plan
## Overview of the project
**Aim** The aim with this project is to assemble the genome of _Enterococcus faecium E745_ strain and investigate the gene expression levels under growth in different mediums based on the profiling techniques RNA-seq and Tn-seq. Using the data gathered in the article _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_ by Zhang et al, this project will further investigate the reproducibility of the results and analyses presented in the the article. 
***
**Sample** The vancomycin resistant E745 strain of _Enterococcus faecium_ was used in the study. The strain was gather from a - clade A-1 strain (concluded from assembly and phylogeny) that was isolated from a rectal swab of a patient (nephrology ward, Netherlands, 2000). The sample was grown in heat treated human serum and brain heart infusion broth at 37°C. 
***
**Data** The data used in this project is comprised of the following
| Type      | medium|Technique | Data   |
| :---        |    :----:   | :----:   |          ---: |
| Genome sequencing|BHI    |Illumina, PacBio, Nanopore | FASTQ  |
| RNA-seq      |BH, Human serum| Illumina | FASTQ   |
| Tn-seq      |BHI, Human serum, serum| Illumina | FASTQ   |

 Illumina, PacBio and Nanopore genome sequence data,
## Method - Analysis/softwares
**1. Preprocessing**
| | Analysis      | Input Data|Output data | Software   |
|:----:| :---        |:----:|    :----:   |          ---: |
|1| Quality check     | FASTQ| Graph | FastQC  |
|2| Preprossing     | FASTQ |FASTQ| Trimmomatic  |
|3| Quality check     | FASTQ |Graph| FastQC  |

**2. Genome assembly**
| | Analysis      | Input Data|Output data | Software   |
|:----:| :---        |:----:|    :----:   |           ---: |
|1| Genome assembly PacBio and Nanopore      | Raw sequence |Reads, contigs, [more](https://canu.readthedocs.io/en/latest/tutorial.html#outputs)| Canu  |
|2| Genome assembly Nanopore Illumina      |  Raw Illumina + Nanopore|Contigs, Scaffolds, [more](https://cab.spbu.ru/files/release3.12.0/manual.html#sec3.5) | Spades  |
|3| Combine and align assemblies, Polish     |  Trimmed Illumina + Assembly|Polished alignment| [Pilon](https://denbi-nanopore-training-course.readthedocs.io/en/latest/polishing/medaka/pilon.html) |

**3. Evaluation**
|| Analysis      | Input Data|Output data |  Software   |
|:----:| :---        |:----:|    :----:   |          ---: |
|1| Assembly evaluation     |All assemblies| Evaluation | [Quast](https://quast.sourceforge.net/docs/manual.html)  |
|2| Visualization    | Assembly |Graph| MUMmerplot  |

**4. Annotation**
| | Analysis      | Input Data|Output data |  Software   |
|:----:| :---        |:----:|    :----:   |          ---: |
|1| Annotation    | Assembly || Prokka  |

**5. Synteny**
|| Analysis      | Input Data|Output data |  Software   |
|:----:| :---        |:----:|    :----:   |          ---: |
|1| Alignment   | FASTA || Blastn  |
|2| Visualization    | Blast file ||Aretmic Act  |

**6. Transcriptomics**
|| Analysis      | Input Data|Output data |  Software   |
|:----:| :---        |:----:|    :----:   |          ---: |
|1| RNA-seq mapping   | Raw DNA-seq + Assembly|Mapping (bam)| BWA  |
|2| RNA-seq Read counting    | Mapping(bam)|Counting|HTseq  |
|3| RNA-seq Differential expression    | ... ||DeSeq2  |
|4| Tn-seq mapping   | Raw Tn-seq + Assembly|Mapping (bam)| BWA  |
|5| Tn-seq Read counting    | Mapping(bam)|Counting|HTseq  |
|6| Tn-seq analysis   | ... ||DeSeq2  |

Number of reads in RNA number of trancripts
number of reads in Tn count of bacterial cells, sequencing only transposon
## time frame

|Task|  Deadline| Planned time for analyses   |
|:---|     :----:   |          ---: |
|Project planing|   29/3-2023 | ...|
|Preprocessing|  13/4-2023   |50 min per file  |
|Genome assembly    | 13/4-2023 |Spades 2h, Canu 2h |
|Evaluation   | 13/4-2023 |Quast 15 min, MUMmerplot 5 min |
|Annotation   | 13/4-2023 |Prokka 5 min|
|Alignment   | 13/4-2023 |pilon 30 min|
|Synteny comparison   | 19/4-2023 | ... |
|Differential Expression   | 10/5-2023| Htseq 2-7 h |
|Presentation   | 17/5-2023| ...|
|Project report   | 17/5-2023 | ...|

## Data management plan
The [Folder structure](https://github.com/Petbys/Genomeanalysis/blob/main/folders_structure.txt) showcases how the filed are stored.
Raw data are kept in their original directory and outputs from analyses are kept in their analyses corresponding directories.


