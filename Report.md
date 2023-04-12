# Results

## Preprocessing - Quality analysis of reads
### FastQC
Quality analysis of raw Illumina reads - good

    for file in /home/pette/Genome_Analysis_Local/Data/raw_data/genomics_raw/Illumina/Sequence_files
    do
    fastqc --outdir /home/pette/Genome_Analysis_Local/Analyses/01_preprocessing/FastQC/Illumina t --threads 1 $file
    done

### Trimmomatic

    trimmomatic PE -phred33 \
    Illumina_read1 Illumina_read2 forward_paired forward_unpaired reverse_paired reverse_unpaired\
    ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

Settings used: Illumina clip is based on the library prep method used for HiSeq sequencing. PE based on paired end reads

## Assembly
### Canu
genome size 3.2 mb https://www.ncbi.nlm.nih.gov/assembly/GCA_001750885.1

### Spades

    spades.py \
    -1 Illumina_read1 \
    -2 Illumina_read2 \
    --nanopore Nanopore_read \
    -o $output
