# Quality Analysis of reads
Before the reads are used to create an assembled genome, the quality of the reads have to be evaluated. The quality of the reads will be analysed from the raw data and after trimming to see if there is any segments that has questionable quality.

## FastQC
The quality will be assessed using the FastQC program.


"""
Read1

Read2
"""
Trimmomatic
The trimming of the Illumina reads is performed using the Trimmomatic software with the following command.

    trimmomatic PE -phred33 \
    Illumina_read1 Illumina_read2 forward_paired forward_unpaired reverse_paired reverse_unpaired\
    ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

The ILLUMINACLIP setting was chosen after the TruSeq3 library that was used in the sequencing. 