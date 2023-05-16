# Quality Analysis of reads
Before the reads are used to create an assembled genome, the quality of the reads have to be evaluated. The quality of the reads will be analysed from the raw data and after trimming to see if there is any segments that has questionable quality.

## Questions
- What is the structure of a FASTQ file?

The FASTQ file format consists of the DNA sequence together with a quality score of each nucleotide ranging from 0 to 40.

- How is the quality of the data stored in the FASTQ files? How are paired reads
identified?



 - How is the quality of your data? - What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?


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

Input Read Pairs: 1666667 Both Surviving: 1666347 (99,98%) Forward Only Surviving: 320 (0,02%) Reverse Only Surviving: 0 (0,00%) Dropped: 0 (0,00%)

## Questions

- _How many reads have been discarded after trimming?_

320 reads were dropped, of which all were reverse reads.

- _How can this affect your future analyses and results?_

As the quality of the reads does not differ that much before and after trimming, the assembly will be based on the untrimmed reads to not risk any loss in information.

- _How is the quality of your data after trimming?_

It is good, however, there is not a significant difference from before trimming.

- _What do the LEADING, TRAILING and SLIDINGWINDOW options do?_

**LEADING** Removes bases with low quality, from the 5' end. Here its set below quality 3

**TRAILING** Removes bases with low quality, from the 3' end . Here its set below quality 3

**SLIDING WINDOW** Scans the read for average quality of a 4-base wide sliding window below 15, where it cuts.

## FastQC after Trimmomatic

There was no significant difference in the trimming, if something it unnecessarily removed segments of the sequecne. Hence, the initial reads will be used in the assembly.





