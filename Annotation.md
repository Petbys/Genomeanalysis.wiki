# Prokka

Prokka is used to effeciently annotate the assembled genome with both function and structure based on related species or strains.

    prokka \
    --outdir /home/pette/Genome_Analysis_Local/Analyses/04_Annotation/Prokka_canu_pilon \
    --prefix /Canu_pilon_annotation_prokka \
    --genus Enterococcus \
    --species faecium \
    --strain E745 \
    --gram pos \

The annotation of the genome is based on the species information given as arguments in the command.
The results from prokka is later used in the expression profiling.