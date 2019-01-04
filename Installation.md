GToTree runs in a unix-like command-line environment. 

## Conda quickstart!
If you don't have the glorious package manager [conda](https://conda.io/docs/) already, you can install miniconda from [here](https://conda.io/miniconda.html). I recommend going with a python 3.X version. 

Clone GToTree wherever you'd like it to live on your system (if you don't have git yet, you can install it with `conda install git`):

```
git clone https://github.com/AstrobioMike/GToTree
```

Change into the new GToTree directory and run this shell script to set up our conda environment:

```
cd GToTree/ 
. ./conda-setup.sh
```

### DONE!

You can test the install and variables by running:

```
gtt-hmms
```

Which should print out where the GToTree default HMMs directory is located, and list the available HMMs there. And if you enter `GToTree` with no arguments, you should see the help menu.

And you can test a full run and look at some example files by changing into the test_data directory and running the following:

```
cd test_data/

GToTree -a ncbi_accessions.txt -g genbank_files.txt -f fasta_files.txt -H Universal_Hug_et_al.hmm -m genome_to_id_map.tsv -t -j 4
```

Or you can look at a full example treeing out a newly recovered *Alteromonas* genome with reference genomes [here](full-example).

---

You can exit the conda environment with `source deactivate`. And you can re-enter it whenever you want to use GToTree with `source activate gtotree`.

---

> Note: `parallel` will keep popping up a notice about a citation until you silence it. To do so, run `parallel --citation` and then enter "will cite" when prompted. 

---

## Installation without conda

To install it, first you need to download the repository. So go somewhere you'd like to put it, and then download either through `git clone` like so:

```
git clone https://github.com/AstrobioMike/GToTree.git
```

Or with `wget` or `curl` if you don't have `git`, e.g.:

```
curl -O -L https://github.com/AstrobioMike/GToTree/archive/master.zip
unzip master.zip && mv GToTree-master/ GToTree/
```

### Add the bin to your PATH
Now we need to add the "bin" directory to our PATH (see [here](https://astrobiomike.github.io/bash/modifying_your_path) if you are unfamiliar with what the PATH is and you'd like to know more). 
One way we can do this is change directories into the bin, and use `pwd` inside an `echo` command to put the full path into our PATH:

```
cd GToTree/bin # make sure you are in this bin directory
echo "export PATH=\"$(pwd):\$PATH\"" >> ~/.bash_profile
```

### Add path to included HMM files
If you'd like to more easily be able to use the included single-copy gene HMM profiles, you can also add a variable to your bash profile so that you don't need to provide the full path to them whenever you use them. If you change directories into the "hmm_files" directory, this can be done in a similar way as above:

```
cd ../hmm_files/ # from where we were above
echo "export GToTree_HMM_dir=\"$(pwd):\$PATH\"" >> ~/.bash_profile
```

Last thing to do is `source` the ~/.bash_profile we just modified so those changes take effect in our current session:

```
source ~/.bash_profile
```

You can run `gtt-hmms` with no arguments to make sure the default HMM directory is set, and what the available HMM files are.

And now if you type `GToTree` with no arguments, you should see the help menu:

```

      GToTree v0.1.1 (still under initial development; December, 2018)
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

	 GToTree -a ncbi_accessions.txt -g genbank_files.txt -f fasta_files.txt -H Bacteria.hmm -t
```

## Installing dependencies without conda
By **far**, the easiest way to get all the dependencies up and running is with [conda](https://conda.io/docs/) - a stellar package and environment management system as noted above. You can find the well-documented installation instructions for conda [here](https://conda.io/docs/user-guide/install/index.html). When you go to the installation-instructions page for your system, feel free to choose the more lightweight miniconda version. And while both should work with GToTree, I'd recommend installing a python3 version. 

If you don't want to use conda, here are links to installing all the dependencies (be sure to install Easel along with HMMER3 as well if you are doing things the non-conda way).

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


