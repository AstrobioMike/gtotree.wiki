GToTree is a more structured implementation of a workflow I would put together everytime I wanted to make a large-scale phylogenomic tree. What do I mean by large-scale? Anything from a full-blown Tree of Life with all 3 domains down to say all NCBI "complete" genomes of *Staphylococcus*. I will flesh this out more soon, but generally here's the overview of what GToTree does. 

## Overview
### Input files - any combination of fasta files, genbank files, and/or NCBI assembly accessions
* fasta files - will identify coding sequences (CDSs) with prodigal
* GenBank files - will extract CDSs if they are annotated in the GenBank file, if not will identify them with prodigal
* NCBI assembly accessions - uses NCBI's E-Direct to get the links to the appropriate ftp download, attempts to download just the amino acid (AA) sequences of CDSs if annotations exist for it, if not will download the assembly in fasta format and identify CDSs with prodigal

### Identify target genes  
* GToTree then uses HMMER3 to search each genome for the target genes using the user-provided HMM file  
  * 3 of these are provided with the software: one for all 3 domains (Hug et al.); one for archaea (Rinke et al.); and one for bacteria (newly developed with this program)
  * report estimated genome completeness and redundancy

### Estimate genome completeness/redundancy  
* using the information from the HMM search, reports estimates of % genome completeness and redundancy

### Filter gene hits and genomes 
* filter out genes based on length - get the median of all genes in that set, filter out those whose length is not within a certain range of the median length (20% by default)
* filter out genomes if they do not have hits to a least a certain fraction of the total genes searched (75% by default)

### Add needed gap-sequences  
* adds the appropriate-sized gap-sequences for target genes that are missing from genomes being retained in the analysis

### Align, trim, concatenate  
* align each gene set with Muscle
* perform automated trimming with Trimal
* concatenate all together into full alignment
  
### Optionally add more informative headers - making things easily searchable in the resulting tree and alignment
* this can be done in two ways (one or the other, or both together)
  * use TaxonKit for those genomes that had taxids associated with them (whether from NCBI accessions or found in the provided GenBank files) to get full lineages and add those to the genome labels
  * a two-column tab-delimited mapping file can be provided with either the NCBI accession or input file name in column 1, and the desired genome label in column 2

### Tree  
* tree with FastTree

### Outputs  
* Primary outputs include the tree file, an alignment file, and reports on what, if anything, was filtered at which steps
