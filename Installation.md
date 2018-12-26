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

You can run `gtt-hmms` to see if this is set up, and what the available HMM files are.

Last thing to do is `source` the ~/.bash_profile we just modified so those changes take effect in our current session:

```
source ~/.bash_profile
```

And now if you type `GToTree` with no arguments, you should see the help menu:

```
      GToTree v0.1 (still under initial development; December, 2018)
         This software lives at: github.com/AstrobioMike/GToTree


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

        - [-o <str>] default: GToTree
                  Specify the desired output prefix.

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

## Dependencies
By **far**, the easiest way to get all the dependencies up and running is with [conda](https://conda.io/docs/) - a stellar package and environment management system. You can find the well-documented installation instructions for conda [here](https://conda.io/docs/user-guide/install/index.html). When you go to the installation-instructions page for your system, feel free to choose the more lightweight miniconda version. And while both should work with GToTree, I'd recommend installing a python3 version. 

I'll link to each dependency's installation page below, but if you have conda (and you should get it if you don't!), these commands will install all dependencies: 

```
# required no matter what
conda install -c anaconda biopython
conda install -c biocore hmmer
conda install -c bioconda muscle
conda install -c bioconda trimal
conda install -c bioconda fasttree

# required depending on usage
conda install -c bioconda prodigal
conda install -c bioconda taxonkit
conda install -c au-eoed gnu-parallel
```

If all that worked, you should be good to go. Switch into the GToTree/test_data directory and try to run the command in the `example_run_log`. If you get a message saying "Can't locate HTML/Entities.pm...", then there is one more snag we have to try to address. See [below]().


### Essential dependencies
If you use GToTree, please cite these folks :) 

- **[Biopython](https://biopython.org/wiki/Download)** - [citation](https://academic.oup.com/bioinformatics/article/25/11/1422/330687)
- **[HMMER3](http://hmmer.org/download.html)** - citation: they note in the [user manual](http://eddylab.org/software/hmmer/Userguide.pdf) to cite the website, but there is also [this paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002195)  
- **[Muscle](https://www.drive5.com/muscle/downloads.htm)** - [citation](https://academic.oup.com/nar/article/32/5/1792/2380623)  
- **[Trimal](http://trimal.cgenomics.org/downloads)** - [citation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2712344/)  
- **[FastTree](http://www.microbesonline.org/fasttree/)** - [citation](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0009490)  

### Optional dependencies depending on use
If you use GToTree in a manner that uses these tools, please cite these folks :)  

- **[Prodigal](https://github.com/hyattpd/Prodigal)** - [citation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2848648/)  
  - *if providing input genomes in fasta format, or GenBank format with no CDS annotations, or NCBI accessions to genomes with no gene calls*
  - *if providing input genomes as NCBI assembly accessions*
- **[TaxonKit](https://bioinf.shenwei.me/taxonkit/)** - citation: I'm not sure how to cite them yet
  - *if changing genome labels based on lineage information for input genomes with associated NCBI taxids*
- **[GNU Parallel](https://www.gnu.org/software/parallel/)** - [citation info](https://www.gnu.org/software/parallel/parallel_design.html#Citation-notice)
  - *if running in parallel (can make a big difference even on a laptop)*


