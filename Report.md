# Results

## Preprocessing - Quality analysis of reads
Before the reads are used to create an assembled genome, the quality of the reads has to be evaluated. Then the reads will be trimmed and evaluated again to investigate if there is any segments of questionable quality.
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
There are several different assembly methods available. With the data provided in this project, short Illumina reads and longer PacBio and Nanopore, there are two main methods that has been chosen. Those are Canu and Spades. Canu uses the Pacbio and Nanopore reads to create an assembly that is later polished using Pilon. Spades uses Nanopore and Illumina reads to create the assembly. These two methods will be evaluated and then the best of the two assemblies will be chosen to be annotated.
### Canu
genome size 3.2 mb https://www.ncbi.nlm.nih.gov/assembly/GCA_001750885.1
Both PacBio and Nanopore reads used for the genome assembly.

    canu -p E745_2 -d $output genomeSize=3.2m -nanopore $read1 -pacbio $read2 $read3 $read4 $read5 $read6 $read_7

The assembly produced 10 contigs with size .... With a completeness of roughly 85 %. Because of this, further polishing will be conducted with the supplementary Illumina reads.

### Spades

    spades.py \
    -1 Illumina_read1 \
    -2 Illumina_read2 \
    --nanopore Nanopore_read \
    -o $output


## Polishing
### Pilon
Pilon [manual](https://github.com/broadinstitute/pilon/wiki/Requirements-&-Usage)
Illumina reads were mapped to the canu assembled gemnome to polish the alignment. 

In order to do the polishing, the Illumina reads are mapped to the canu alignment. And the aligned Illumina reads are sorted and converted to .bam format

    bwa index $Assembly
    bwa mem $Assembly $Illumina_reads > Illumina_reference_aligned.sam
    samtools view -b Illumina_reference_aligned.sam > Illumina_reference_aligned.bam
    samtools sort -o Illumina_reference_aligned.sorted.bam Illumina_reference_aligned.bam
    samtools index Illumina_reference_aligned.sorted.bam

Then pilon can be run with the --frags setting for paired Illumina reads

    java -jar $PILON_HOME/pilon.jar --genome $input --frags Illumina_reference_aligned.sorted.bam --outdir $output

## Evalutation

### Quast
To check the quality, quast was applied to the assemblies. Together with reference genome [Genome](https://www.ncbi.nlm.nih.gov/data-hub/genome/?taxon=1352&reference_only=true)

- difficult to draw conclusions about the assembly

### MUMmerplot
Visualize the contiguity. 


### Artemis ACT
BLASTn first to create alignment and then visualize using Artemis

### Fix inversions - later
Map pacbio using minimap2
Visualize using igv and see cutog

## Annotation

### Prokka
Results from prokka is later used in the expression profiling.

## RNA-Mapping

### Burrow-Wheeler Aligner

The sample consists of 3 sequencing runs for each of the two mediums, BH and serum. The raw RNA data used in this project is generated from Trimmomatic. Hence the RNA data that is used for the mapping is the paired output from Trimmomatic. The 6 different sequencing data is run separately using BWA mem.

### Read-count

### HTseq
Input: Prokka output - annotated genome and mapping
The mapping is sorted after position by default in samtools - -r pos
-t CDS: bacteria - no exon and introns only CDS

### Expression profiling
Purine synthesis uppregulated
fatty acid synthesis down regulated
