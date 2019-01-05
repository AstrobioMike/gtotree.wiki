Page in progress – but there are example files and code packaged with GToTree as presented [on this page](example-usage).

```
                 GToTree v1.0 (github.com/AstrobioMike/GToTree)


 --------------------------------  HELP INFO  ---------------------------------

  This program takes input genomes from various sources and ultimately produces
  a phylogenomic tree. You can find detailed usage information at:
                                  github.com/AstrobioMike/GToTree/wiki

    Required inputs include:

      1) Input genomes in one or any combination of the following formats:
        - [-a <file>] single-column file of NCBI assembly accessions
        - [-g <file>] single-column file with the path to each GenBank file
        - [-f <file>] single-column file with the path to each fasta file

      2)  [-H <file>] location of the uncompressed HMM file being used, or just the
                      HMM name if you've set the environment variable 'GToTree_HMM_dir'
                      to the appropriate location (run 'gtt-hmms' by itself to view
                      the available gene-sets)

    Optional arguments include:

        - [-o <str>] default: GToTree_output
                  Specify the desired output directory.

        - [-m <file>] specify desired genome labels
                  A two- or three-column tab-delimited file where column 1 holds either
                  the file name or NCBI accession of the genome to name (depending
                  on the input source), column 2 holds the desired new genome label,
                  and column 3 holds something to be appended to either initial or
                  modified labels (e.g. useful for "tagging" genomes in the tree based
                  on some characteristic). Columns 2 or 3 can be empty, and the file does
                  not need to include all input genomes.

        - [-t ] default: false
                  Provide this flag with no arguments if you'd like to add lineage
                  info to the sequence headers for any genomes with NCBI taxids.

        - [-L <str>] default: Domain,Phylum,Class,Species,Strain
                  A comma-separated list of the taxonomic ranks you'd like added to
                  the labels if using TaxonKit (-t flag specified). E.g., all would be
                  "-L Domain,Phylum,Class,Order,Family,Genus,Species,Strain"

        - [-c <float>] default: 0.2
                  A float between 0-1 specifying the range about the median of
                  sequences to be retained. For example, if the median length of a
                  set of sequences is 100 AAs, those seqs longer than 120 or shorter
                  than 80 will be filtered out before alignment of that gene set

        - [-G <float>] default: 0.5
                  A float between 0-1 specifying the minimum fraction of hits a
                  genome must have of the SCG-set. For example, if there are 100
                  target genes in the HMM profile, and Genome X only has hits to 49
                  of them, it will be removed from analysis.

        - [-d ] default: false
                  Provide this flag with no arguments if you'd like to keep the
                  temporary directory. (mostly useful for debugging)

        - [-n <int> ] default: 2
                  The number of cpus you'd like to use during the HMM search.

        - [-j <int> ] default: 1
                  The number of jobs you'd like to run in parallel during steps
                  that are parallelizable. (requires GNU parallel)

    Example usage:

	 GToTree -a ncbi_accessions.txt -g genbank_files.txt -f fasta_files.txt -H Bacteria.hmm -t -j 4
```

## Inputs

## Outputs

## All options explained
