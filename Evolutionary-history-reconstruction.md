## Ancestral genome reconstruction

The ancestral gene reconstruction analysis was conducted using the software Count with the Wagner analysis.
The inputs needed by the software are a solid phylogenetic tree and a table that contains the number of copies of each gene family in each genome.

The pangenome from the group of organisms was constructed.
The tree was a maximum likelihood tree based on the core genome, constructed with the software Seaview [8], with the PhyML algorithm and a bootstrap value of 100.
The table was constructed on the basis of the table "gene_presence_absence.csv" from Roary. ->[script](https://github.com/matildecoin/masterproject-Petrotoga/blob/main/AncestralGenomes/count-input-table.py)

An output table reporting the number of copies of each gene family at each node of the tree can be downloaded.
This table was parsed and used to calculate which genes were lost and gained in each branch.
For the steps of functional annotation with COG, a proteome file with one representative for each gene family was created with Python scripts and was used as an RPS-BLAST query. 
Moreover, this total proteome and the output table were used to reconstruct the proteome of the internal nodes to predict the pathway with GhostKoala. ->[script](https://github.com/matildecoin/masterproject-Petrotoga/blob/main/AncestralGenomes/make-faa-count.py)

## Hydrocarbon genes identification

The functional domains linked with some of the enzymes involved in the first step of hydrocarbon degradation were retrieved from the CDD database.
Those domains were searched with RPS-BLAST in the CDS of the _Petrotogaceae_ pangenome to individuate the gene families containing those domains and analyze their evolutionary history. 