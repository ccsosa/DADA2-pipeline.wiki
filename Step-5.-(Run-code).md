# Hierarchical organization of the R codes

## Exploratory codes
* 000_exploratory_graphics.R (R code to create graphic about production data)
* 000_trim_adapters.R (R code auxiliar function to use bbduk script)
* 000_filter_ASV_to_cowPI.R (R code to generate a fasta file from the ASVs to use cowPI) 
* 000_find_outlier_per_group.R (R code to remove samples that have outlier reads per group of study) 
* 000_rarefaction_curve.R (R code to create rarefaction curves using vegan)


### Step by step
1. 001_dada2.R (R code designed to get the amplicon sequence variants)
1. 002_blast_R.R (R code designed to perform BLAST using a local microbial NCBI installed db at 99% identity and classify using NCBI taxonomy)
1. 003_0_Assigning_OTU.R (R code designed to assign taxonomy using five taxonomical db using an RDP classifier of dada2 and queries at 100% identity to identify species)
1. 003_1_Phylogenetic_tree.R (R code designed to create a maximum likelihood phylogeny using DECIPHER as multiple alignment tool, GBlocks to remove non informative regions) 
1. 003_2_to_Phyloseq.R (R code designed to take the production data, the new taxonomical table and the count table to create a phyloseq object. 
1. 003_3_Filter_and_transform_DESeq2.R (R code designed to filter ASV at 5% of prevalence and prepare files to be used in DESeq2 and filter by taxonomic level)
1. 003_4_FDR.R (This R code performs Wilcoxon test adjusted to Benjamini-Hochberg procedure from genus to phylum level, and StructFDR at ASV level using the phylogeny information.
1. 003_5_Venn_unique.R (This R code extracted the number of species shared and unique between feed efficiency cohorts and rumen fractions)
1. 003_6_Correlation.R (This R code performs Spearman correlations between ASVs and production data variables) 
1. 003_6_1_Correlation_high_levels.R (This R code performs Spearman correlations between high taxonomical levels: genus to kingdom levels and production data variables) 
1. 003_7_Taxon_counts.R (It counts the number of animals per ASV) 
1. 004_0_abundances.R (This R code calculates alpha diversity indexes, perform Wilcoxon tests and boxplots comparing cohorts)
1. 004_2_Cluster_Beta.R (This R code calculates bet diversity calculating PERMANOVA, Jaccard and Bray-Curtis distances. While performs PCoA, redundancy analysis, hierarchical clustering, and 3D plots)
1. 005_CowPI.R (R code which uses the cowPI output from the galaxy server (https://share-galaxy.ibers.aber.ac.uk/)  and pastes the taxonomical information) DEPRECATED 
1. 005_CowPI_DESeq.R (This R script transforms the cowPI output to DESeq2 format and perform a rlog transformation. Then, this script collects the KEGG class through KEGGREST and perform a NIPALS to create a 3D visualization of the metabolic pathways counts

