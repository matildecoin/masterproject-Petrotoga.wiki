The pangenome was created with Roary on the base of the GFF files of predicted CDS with the following command:

`$ roary  -e -n -r -i 50 -v -cd 100 -f <out-directory> <gff directory>/*.gff`

## Functional annotation

Functional annotation of gene sets of interest (core, specific) was done by RPS-BLAST against the COG database.

`$ makeprofiledb -title COG -in Cog.pn -out Cog -dbtype rps -index true`

`$ rpsblast -i <input gene set>.faa -d cdd/Cog -P 1 -m7 > <output name>.xml`

The list of amino acid sequences was created by filtering a proteome file for only the genes of interest identified with the help of the "gene_presence_absence.csv" table, output from Roary.

The results of the RPS-BLAST were then parsed to identify the COG domain with the best hit for each protein, to discard as "non-significant" all the hits with an e-value greater than 0.01, and to assign a category to each significant hit based on the most recent COG domain list. ->[script](https://github.com/matildecoin/masterproject-Petrotoga/blob/main/Pangenome/functional_categories.py)

Pathways were predicted with GhostKoala, the result pathway page was copied in a file for each genome and summarized in a .csv file. ->[script](https://github.com/matildecoin/masterproject-Petrotoga/blob/main/Pangenome/pathways_parsing.py)

## Superpangenome

For analysis of specific core-genomes, we constructed a superpangenome by applying the pangenome analysis on the core genome of the _Petrotoga_ genus and the group of _Geotoga/Oceanotoga/Tepiditoga_. 

Since Roary takes as input a proteome in format.gff3, I reconstructed a .gff file for each core genome filtering the core genes from the proteome file of the organism used as the reference from each pangenome. -> [script](https://github.com/matildecoin/masterproject-Petrotoga/blob/main/Pangenome/supergenomegff.py)

## Sinteny of core genes

The representation of synteny between core genes in the genomes was done in Python 3 with the package [pygenomeviz](https://moshi4.github.io/pyGenomeViz/).
->[script to make gene links](https://github.com/matildecoin/masterproject-Petrotoga/blob/main/Pangenome/Synteny/make_links.py)

## Marker genes identification

To identify potential gene markers of the genus _Petrotoga_, I performed a BLASTP search (protein query against protein database) of the _Petrotoga_ core proteome against the RefSeq non-redundant database excluding protein sequences of _Petrotoga spp_.

`$ blastp -query core.faa -db nr/nr  -negative_taxids 28236 -max_target_seqs 1 -out blastp_core.xml -outfmt 5`

The results were filtered in order to find the proteins of the _Petrotoga_ core-proteome that had either no hits or hits with a sequence identity lower than 30%. ->[script](https://github.com/matildecoin/masterproject-Petrotoga/blob/main/Pangenome/find_markergenes.py)

