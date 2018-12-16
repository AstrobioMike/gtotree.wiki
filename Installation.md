GToTree runs in a unix-like command-line environment. 

## Download

To install it, first you need to download the repository. So go somewhere you'd like to put it, and then download either through `git clone` like so:

```
git clone https://github.com/AstrobioMike/GToTree.git
```

Or with `wget` or `curl`, e.g.:

```
curl -O -L https://github.com/AstrobioMike/GToTree/archive/master.zip
unzip master.zip && mv GToTree-master/ GToTree/
```

## Add the bin to your PATH
Now we need to add the "bin" directory to our PATH (see [here](https://astrobiomike.github.io/bash/modifying_your_path) if you are unfamiliar with what the PATH is and you'd like to know more). 
One way we can do this is change directories into the bin, and use `pwd` inside an `echo` command to put the full path into our PATH:

```
cd GToTree/bin # make sure you are in this bin directory
echo "export PATH=\"${PWD}:\$PATH\"" >> ~/.bash_profile
```

## Add path to included HMM files
If you'd like to more easily be able to use the included single-copy gene HMM profiles, you can also add a variable to your bash profile so that you don't need to provide the full path to them whenever you use them. If you change directories into the "hmm_files" directory, this can be done in a similar way as above:

```
cd ../hmm_files/ # from where we were above
echo "export GToTree_HMM_dir=\"${PWD}:\$PATH\"" >> ~/.bash_profile
```

Last thing to do is `source` the ~/.bash_profile we just modified so those changes take effect in our current session:

```
source ~/.bash_profile
```

And now if you type `GToTree` with no arguments, you should see the help menu:

```
 ##############################################################################
                     GToTree - still under initial development

  This program takes input genomes from various sources and ultimately produces
  a phylogenomic tree. You can find detailed usage information at:
                                  github.com/AstrobioMike/GToTree/wiki

    Required inputs include:

      1) Input genomes in one or any combination of the following formats:
        - [-a <file>] single-column file of NCBI assembly accessions
        - [-g <file>] single-column file with the path to each GenBank file
        - [-f <file>] single-column file with the path to each fasta file

      2)  [-H <file>] the uncompressed hmm file being used

    Optional arguments include:

        - [-m <file>] specify desired genome IDs of input genomes
                  A two-column tab-delimited file where column 1 holds either the
                  file name or the NCBI accession of the genome to name (depending
                  on the input source), and column 2 holds the desired new genome ID.
                  (does not need to specify all input genomes)

        - [-t ] default: false
                  Provide this flag with no arguments if you'd like to add lineage
                  info to the sequence headers for any genomes with NCBI taxids.
                  (requires Taxonkit)

        - [-c <float>] default: 0.2
                  A float between 0-1 specifying the range about the median of
                  sequences to be retained. For example, if the median length of a
                  set of sequences is 100 AAs, those seqs longer than 120 or shorter
                  than 80 will be filtered out before alignment of that gene set

        - [-G <float>] default: 0.75
                  A float between 0-1 specifying the minimum fraction of hits a
                  genome must have of the SCG-set. For example, if there are 100
                  target genes in the HMM profile, and Genome X only has hits to 74
                  of them, it will be removed from analysis.

        - [-d ] default: false
                  Provide this flag with no arguments if you'd like to keep the
                  temporary directory. (mostly useful for debugging)

        - [-n <int> ] default: 2
                  The number of cpus you'd like ot use during the HMM search.

    Example usage:

	 GToTree -a ncbi_accessions.txt -g genbank_files.txt -f fasta_files.txt -H Lee_BSCGs.hmm -t

 ##############################################################################
```

## Installation of dependencies

### Essential dependencies

### Optional dependencies depending on use

