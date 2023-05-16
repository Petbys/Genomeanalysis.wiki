

# Quast

To check the quality, quast was run for all the assemblies. Together with reference genome [Genome](https://www.ncbi.nlm.nih.gov/data-hub/genome/?taxon=1352&reference_only=true) the following command was run.

    quast.py $input -r $reference -o $output --gene-finding

For all the assemblies, the visualization with quast showed that there were a lot of misassemblies. So to further investigate the quality of the assemblies, MUMmer plot was used.




## Canu

The Canu assembly resulted in 10 contigs of with the longest being 2 767 054 bp long. The long contig most likely corresponds to the bacterial chromosomes and the remaining ones, shorter than 50 000 bp, corresponds to the 8 plasmids present in the E745 strain.

One of the contigs is misassembled. This contig is 2 767 054 long. Which means that there has been a duplication of the chormosome sequence.

## Spades

The spade assembly resulted in 79 contigs.

## Canu + Pilon

## Questions

- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

- How does your assembly compare with the reference assembly? What can have
caused the differences? - Why do you think your assembly is better/worse than the public one? - When running metaQuast for a metagenome, it may happen that very few contigsmap back to the reference genomes.

- Is this expected? - Does that mean your assembly is bad? Why

# MUMmerplot

MUMmer generates a dot plot that is used to visualize the contiguity of the assembly compared to the reference genome.

    nucmer --mum -p nucmer_spades $reference $input
    mummerplot -p nucmer_spades --png -l ./nucmer_spades.delta


## Canu



## Spades



![Spades](https://github.com/Petbys/Genomeanalysis/blob/main/nucmer_spades.png)


## Canu + Pilon

![Pilon](https://github.com/Petbys/Genomeanalysis/blob/main/nucmer_plion.png)

The plots of the two different assemblies gave different similarity toward the reference genome. Canu + Pilon had a good sequence similarity however with translocations and inversions. Whilst the Spades assembly has very good synteny with worse contiguity and sequence identity toward the reference.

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

 How relevant is the output format that you choose?
- How do the resulting hits vary when you change the minimum e-value?
- How is the alignment score calculated?
- How important is the number of threads when you blast against a database, or
against a particular sequence?


