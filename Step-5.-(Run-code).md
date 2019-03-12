# Hierarchical organization of the R codes

## Exploratory codes
* 000_exploratory_graphics.R (R code to create graphic about production data)
* 000_trim_adapters.R (R code auxiliar function to use bbduk script)
* 000_filter_ASV_to_cowPI.R (R code to generate a fasta file from the ASVs to use cowPI) 

### Step by step
1. 001_dada2.R (R code designed to get the amplicon sequence variants)
1. 002_blast_R.R (R code designed to perform BLAST using a local microbial NCBI installed db at 99% identity and classify using NCBI taxonomy)
1. 003_0_Assigning_OTU.R (R code designed to assign taxonomy using five taxonomical db using an RDP classifier of dada2 and queries at 100% identity to identify species)
1. 003_1_Phylogenetic_tree.R (R code designed to create a maximum likelihood phylogeny using DECIPHER as multiple alignment tool, GBlocks to remove non informative regions) 
1. 
1. 
1. 
1. 
1. 
1. 
1. 
1. 
1. 
1. 
1. 



