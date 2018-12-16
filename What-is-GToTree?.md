GToTree is a more structured implementation of a workflow I would put together everytime I wanted to make a large-scale phylogenomic tree. What do I mean by large-scale? Anything from a full-blown Tree of Life with all 3 domains, down to, for example, all available genomes of *Staphylococcus*. At its heart it just takes in genomes and outputs a phylogenomic tree based on the specified HMM profiles (with several included). But its value comes from its flexibility with regard to input format, enabling the automation of required in-between-tool tasks such as filtering hits by gene-length, filtering out genomes with too few hits to the target genes, and swapping genome labels for something more useful, and its scalability – GToTree can turn 1,000 input genomes into a tree in 90 minutes on a standard laptop). It can be in parallel, substantially speeding up runtime, or in a serial fashion. Here's the general overview of what GToTree does. 

## Overview
### Input files - any combination of fasta files, GenBank files, and/or NCBI assembly accessions
* fasta files - will identify coding sequences (CDSs) with [prodigal](https://github.com/hyattpd/Prodigal)
* GenBank files - will extract CDSs if they are annotated in the GenBank file, if not will identify them with [prodigal](https://github.com/hyattpd/Prodigal)
* NCBI assembly accessions - uses [NCBI's E-Direct](https://www.ncbi.nlm.nih.gov/books/NBK179288/) to get the links to the appropriate ftp download and other information about the assembly, attempts to download just the amino acid (AA) sequences of CDSs if annotations exist for it, if not will download the assembly in fasta format and identify CDSs with [prodigal](https://github.com/hyattpd/Prodigal)

### Identify target genes  
* GToTree then uses [HMMER3](http://hmmer.org/) to search each genome for the target genes specified the provided HMM file  
  * 3 of these are provided with the software: one for all 3 domains ([Hug_et_al.hmm](https://www.nature.com/articles/nmicrobiol201648)); one for archaea ([Rinke_et_al.hmm](http://www.nature.com/nature/journal/v499/n7459/full/nature12352.html)); and one for bacteria ([Lee_BSCGs.hmm](https://github.com/AstrobioMike/GToTree/wiki/Bacterial-SCG-set-generation))

### Estimate genome completeness/redundancy  
* using the information from the HMM search, reports estimates of % completeness and redundancy for each genome

### Filter gene hits and genomes 
* filter out genes based on length - get the median of all genes in that set, filter out those whose length is not within a certain range of the median length (20% by default)
* filter out genomes if they do not have hits to at least a certain fraction of the total genes searched (75% by default)

### Add needed gap-sequences  
* adds the appropriate-sized gap-sequences for target genes that are missing from genomes being retained in the analysis

### Align, trim, concatenate  
* align each gene set with [Muscle](https://www.drive5.com/muscle/)
* perform automated trimming with [Trimal](http://trimal.cgenomics.org/)
* concatenate all together into full alignment
  
### Optionally add more informative headers - making things easily searchable in the resulting tree and alignment
* this can be done in two ways (one or the other, or both together)
  * use [TaxonKit](https://github.com/shenwei356/taxonkit) for those genomes that had taxids associated with them (whether from NCBI accessions or found in the provided GenBank files) to get full lineages and add those to the genome labels
  * a two-column tab-delimited mapping file can be provided with either the NCBI accession or input file name in column 1, and the desired genome label in column 2 (not all input genomes need to be provided)

### Tree  
* tree with [FastTree](http://www.microbesonline.org/fasttree/)

### Outputs  
* Primary outputs include the tree file, an alignment file, and reports on what, if anything, was filtered at which steps
