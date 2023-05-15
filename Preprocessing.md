# Quality Analysis of reads
Before the reads are used to create an assembled genome, the quality of the reads have to be evaluated. The quality of the reads will be analysed from the raw data and after trimming to see if there is any segments that has questionable quality.

## Initial FastQC
The quality will be assessed using the FastQC program.

![](https://github.com/Petbys/Genomeanalysis/blob/main/Fastqc_1.png)

![](https://github.com/Petbys/Genomeanalysis/blob/main/fastqc_2.png)

As seen in these graphs, the quality is good throughout the reads. With the first one being slightly better.


## Trimmomatic
The trimming of the Illumina reads is performed using the Trimmomatic software with the following command.

    trimmomatic PE -phred33 \
    Illumina_read1 Illumina_read2 forward_paired forward_unpaired reverse_paired reverse_unpaired\
    ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

The ILLUMINACLIP setting was chosen after the TruSeq3 library that was used in the sequencing. 

 How many reads have been discarded after trimming?
- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?


## FastQC after Trimmomatic

There was no significant difference in the trimming, if something it unnecessarily removed segments of the sequecne. Hence, the initial reads will be used in the assembly.
