## Genome preparation
The proteome of each species was predicted with Prokka.

Bash command used for Prokka:

`$ prokka --outdir Petrotoga/gene_annotation/<specie's name> --prefix <specie-shortname> --genus <genus> --species <specie> --strain <strain> <genome>.fna`

## Specie determination

To identify species relationships, I utilized the Average Nucleotide Identity (ANI) metric with BLAST algorithm, specifically ANIb, from the web-based software JSpeciesWS. [4]

## Genus determination
To identify genus boundaries I used two methods, one developed by Qin et al. 2014 [5] defined as Percent of Conserved Proteins (POCP) and one defined by Barco et al. 2020 [6].

### POCP
The first step is an all-against-all BLASTP between all the predicted coding sequences of all species of interest that results in a XML file.

`$  makeblastdb -in all.faa -parse_seqids -dbtype prot`

`$ blastp -query Petrotoga/all.faa -db all.faa -out blastp\allvsall.xml -outfmt 5`

The POCP was calculated with the formula:

POCP=(P(AfoundinB) + P(BfoundinA))/(P(A) + P(B))

Where P represents a CDS and A and B are two species.

For each protein p(A) of A, I increased the count P(AfoundinB) if in the protein alignment results (with p(A) as the query) the best hit of B was satisfying the criteria of >50% coverage, >50% identity, and <10E-5 e-value. ->[script](https://github.com/matildecoin/masterproject-Petrotoga/blob/main/GenusBoundaries/pcos.py)


### Inflection point

First, the ANIg and AF values were calculated for each specie relative to the reference specie _P. miotherma_. Those values were calculated with the MiSI method that took as input the list of the predicted genes (.ffn) to which the 16S sequences have been eliminated.[7]

To establish the soft genus boundary, I modeled a fourth-order polynomial function on the ANI/AF data points and identified the inflection point. ->[script](https://github.com/matildecoin/masterproject-Petrotoga/blob/main/GenusBoundaries/inflectionpoint.R)

