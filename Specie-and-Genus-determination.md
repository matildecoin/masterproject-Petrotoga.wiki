## Genome preparation
The proteome of each species was predicted with Prokka.

Bash command used for Prokka:

`$ prokka --outdir Petrotoga/gene_annotation/<specie's name> --prefix <specie-shortname> --genus <genus> --species <specie> --strain <strain> <genome>.fna`

## Specie determination

To identify species relationships, I utilized the Average Nucleotide Identity (ANI) metric with BLAST algorithm, specifically ANIb, from the web-based software JSpeciesWS. [4]

## Genus determination
To identify genus boundaries I used two methods, one developed by Qin et al. 2014 [5] defined as Percent of Conserved Proteins (POCP) and one defined by Barco et al. 2020 [6].

### POCP
First step is an all-against-all BLASTP between all the predicted coding sequences of all species of interest.

