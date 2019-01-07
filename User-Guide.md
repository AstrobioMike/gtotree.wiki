This page serves as the general user guide for GToTree. For jumping right into practical ways GToTree can be helpful, it may be more useful to start with the [Example-usage page](../example-usage) :) 

--- 

# User-Guide Contents

* [**Required inputs**](user-guide#required-inputs)
  * [**Input genomes**](user-guide#input-genomes)
  * [**Specifying which single-copy gene-set to use**](user-guide#specifying-which-single-copy-gene-set-to-use)
* [**Outputs**](user-guide#outputs)
  * [**Primary output files**](user-guide#primary-output-files)
  * [**Report output files**](user-guide#report-output-files)
* [**Optional arguments and parameters**](user-guide#optional-arguments-and-parameters)
  * [**Input genomes**](user-guide#input-genomes)

---

> **NOTE:** Running `GToTree` with no arguments will provide the help menu.

---

# Required Inputs
The minimum required inputs to GToTree are specifying the genomes you want to incorporate (provided via any combination of NCBI Accessions, GenBank files, and/or fasta files) and specifying which single-copy gene-set to use. 

## Input Genomes
Input genomes can be specified as any combination of NCBI assembly accessions, GenBank files, and/or fasta files.

### NCBI Accessions
You can specify which NCBI-archived genomes you'd like to incorporate by providing a single-column file holding NCBI assembly accessions to the **`-a`** argument. This file can be created "manually" by searching NCBI's website and downloading a results table, or it can be generated at the command line by using [Entrez-Direct](https://dataguide.nlm.nih.gov/edirect/install.html) – examples of doing both are presented on the [examples page here](../example-usage#accessions). 
 
* Those provided can have version numbers (what comes after the "." in the accession, e.g. GCF_000153765.1), or they can be version-less (e.g. GCF_000153765). In the case where no version is provided, GToTree will automatically take the newest released version of that accession. 
* If any of the provided accessions cannot be found at NCBI, they will be printed to the screen at the start of the run and will be reported in the output directory in the file "NCBI_accessions_not_found.txt". 
* An example input accessions file can be found in the GToTree sub-directory here: `GToTree/test_data/ncbi_accessions.txt`.

### GenBank files
To specify which GenBank files to include, you need to provide a single-column file that holds the file names (or [paths](https://astrobiomike.github.io/bash/basics#absolute-vs-relative-path)) to each of the GenBank files you'd like incorporated. This is passed to the **`-g`** argument. 
* An example file can be found in the GToTree sub-directory here: `GToTree/test_data/genbank_files.txt`.

### Fasta files
Fasta files are provided similarly to the GenBank files, but passed to the **`-f`** argument. You need to provide a single-column file that holds the file names (or [paths](https://astrobiomike.github.io/bash/basics#absolute-vs-relative-path)) to each of the fasta files you'd like incorporated. 
* An example file can be found in the GToTree sub-directory here: `GToTree/test_data/fasta_files.txt`.

## Specifying which single-copy gene-set to use
GToTree also needs to know which SCG-set to use – passed with the **`-H`** flag. There are 14 provided with the program that are stored in the `hmm_sets` sub-directory (discussed in some more detail [here](../scg-sets)). If you followed the [conda quick-start installation instructions](../installation#conda-quickstart), or set up the appropriate environment variable yourself as detailed [here](../installation#add-path-to-included-hmm-files), you can view which HMM files are available by running **`gtt-hmms`** by itself (and you don't need to specify the full path to the HMM file, just the name as printed by `gtt-hmms`, e.g. `-H Bacterial.hmm`).

# Outputs
Each GToTree run creates an output directory to hold all of the output files. This defaults to "GToTree_output", but can be specified with the **`-o`** argument, and the names of the files below that include "GToTree_output" would be changed accordingly.

### Primary output files
**Tree**
* GToTree_output.tre

### Report output files
## Optional arguments and parameters




If you run `GToTree` with no arguments you can see the help menu:

```
               GToTree v1.0.1 (github.com/AstrobioMike/GToTree)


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
