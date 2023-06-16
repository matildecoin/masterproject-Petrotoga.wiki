The pangenome was created with Roary on the base of the GFF files of predicted CDS with the following command:

`roary  -e -n -r -i 50 -v -cd 100 -f <out-directory> <gff directory>/*.gff`

## Functional annotation

Functional annotation of gene sets of interest (core, specific) was done by RPS-BLAST against the COG database.

`$ makeprofiledb -title COG -in Cog.pn -out Cog -dbtype rps -index true`

`$ rpsblast -i <input gene set>.faa -d cdd/Cog -P 1 -m7 > <output name>.xml`

The list of amino acid sequences was created by filtering a proteome file for only the genes of interest identified with the help of the "gene_presence_absence.csv" table, output from Roary.

The results of the RPS-BLAST were then parsed to identify the COG domain with the best hit for each protein, to discard as "non-significant" all the hits with an e-value greater than 0.01 and to assign a category to each significant hit based on the most recent COG domain list. 

## Superpangenome


## Marker genes identification