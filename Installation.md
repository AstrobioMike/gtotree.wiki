[GToTree](https://github.com/AstrobioMike/GToTree/wiki) runs in a unix-like command-line environment. It is tested most extensively in the *bash* shell, but is written to be as [POSIX](https://en.wikipedia.org/wiki/POSIX)-compliant as possible in hopes to run smoothly on as many unix variants as possible. Thanks to a [note](https://github.com/AstrobioMike/GToTree/issues/7) from [Vini Salazar](https://github.com/vinisalazar) we know now that it does not install or run successfully in the [*fish*](https://en.wikipedia.org/wiki/Friendly_interactive_shell) shell. More than likely, the default unix-like command-line environment you are working in will be totally fine, so don't worry about this if you're not familiar with these terms yet!

## Conda quickstart!
If you don't already have the glorious package manager [conda](https://conda.io/docs/), I **highly** recommend you get it. This really isn't the venue to go into why it's helpful, plus [this article](https://medium.freecodecamp.org/why-you-need-python-environments-and-how-to-manage-them-with-conda-85f155f4353c) covers things pretty nicely if you want to read up on it. 

To get conda up and running (which is very quick), you can follow the instructions to install miniconda (a light-weight version) for your appropriate system starting from [here](https://conda.io/en/latest/miniconda.html). I recommend going with a python 3.X version, though it won't matter for GToTree if you want a 2.X python. And more than likely you want a 64-bit version.

If you'd like to do things in a non-conda fashion, the dependencies are listed and linked below, but if you're not really comfortable with doing stuff at the command line yet, then conda is **definitely** the way to go and is worth installing :)

---
>**NOTE:**
If you had conda already, be sure the version is at least **`4.5.10`**. Things may fail if it is earlier than that. You can check which version of conda you have with **`conda --version`**, and if you need to update it you can do so with **`conda update conda`**. 

---
<a id="download"></a>
Once conda is installed or up-to-date (be sure to open a new terminal window), you can download and unpack/decompress GToTree wherever you'd like it to live on your system as follows:

```
curl -L https://github.com/AstrobioMike/GToTree/archive/v1.4.2.tar.gz -o GToTree-v1.4.2.tar.gz
tar -xzvf GToTree-v1.4.2.tar.gz
```

Change into the new GToTree directory and run this shell script to set up the conda environment:

```
cd GToTree-1.4.2/
. ./conda-setup.sh
```

### DONE!

Now if you run:

```
gtt-hmms
```

It should print out where the GToTree default HMMs directory is located, and list the available HMMs there. And if you enter `GToTree` with no arguments, you should see the help menu.

GToTree comes packaged with full example datafiles and outputs in the `example_run/` and the `ToL_example/` sub-directories as presented [here](example-usage), and you can run a quick test by changing into the `test_data/` sub-directory and running the following:

```
cd test_data/

GToTree -a ncbi_accessions.txt -g genbank_files.txt -f fasta_files.txt \
        -A amino_acid_files.txt -H Universal -m genome_to_id_map.tsv \
        -p pfam_targets.txt -t -j 4 -o GToTree_test
```

For which the end of the standard output should look like this:

```
#################################################################################
####                                 Done!!                                  ####
#################################################################################

  Overall, 12 genomes of the input 14 were retained (see notes below).

    Tree written to:
        GToTree_test/GToTree_test.tre

    Alignment written to:
        GToTree_test/Aligned_SCGs_mod_names.faa

    Summary file with comp./redund. estimates written to:
        GToTree_test/Genomes_summary_info.tsv

    Summary table with hits per target gene per genome written to:
        GToTree_test/SCG_hit_counts.tsv

    Files for additional PFam searches written to:
        GToTree_test/additional_pfam_search_results/

    Partitions (for downstream use with mixed-model treeing) written to:
        GToTree_test/run_files/Partitions.txt

________________________________________________________________________________

  Notes:

    1 accession(s) not successfully found at NCBI.
    1 genome(s) removed due to having too few hits to the targeted SCGs.
    1 genbank file(s) had no identified coding sequences.

        Reported in "GToTree_test/run_files/".
________________________________________________________________________________

    Log file written to:
        GToTree_test/gtotree-runlog.txt

    Programs used and their citations have been written to:
        GToTree_test/citations.txt

                                         Total process runtime: 0 hours and 2 minutes.
```
And if you took that output tree file "GToTree_test.tre" and threw it into a tree viewer, such as uploading it to the [Interactive Tree of Life site](https://itol.embl.de/upload.cgi), rooting it at the included archaeal sequence, and dragging and dropping in the "additional_pfam_search_results/PF05400.13-iToL.txt" file, it would look something like this:

<img src="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/test_data_tree.png">  

Where the blue branches go to those genomes in which the FliT protein involved in flagellar biosynthesis was detected (searched for by it's PFam, [PF05400.13](http://pfam.xfam.org/family/FliT), being specified in the "pfam_targets.txt" input file). 

You can clean out the results from the test run by running:

```
gtt-clean-after-test.sh
```

---

> **NOTE:** You can exit the conda environment with **`source deactivate`**. And you can re-enter it whenever you want to use GToTree with **`source activate gtotree`**.

---

## Updating to a newer version
If you installed an earlier version of GToTree following the above conda steps, and would like to update, run the following:

```
conda env remove --name gtotree --yes
```

Then remove the directory holding your current version of GToTree, then follow the above instructions again, starting with [downloading](https://github.com/AstrobioMike/GToTree/wiki/Installation#download) the latest version.

## Installation without conda

Download and unpack/decompress GToTree wherever you'd like it to live on your system:

```
curl -L https://github.com/AstrobioMike/GToTree/archive/v1.4.2.tar.gz -o GToTree-v1.4.2.tar.gz
tar -xzvf GToTree-v1.4.2.tar.gz
```

### Add the bin to your PATH
Now we need to add the "bin" directory to our PATH (see [here](https://astrobiomike.github.io/bash/modifying_your_path) if you are unfamiliar with what the PATH is and you'd like to know more). 
One way we can do this is change directories into the bin, and use `pwd` inside an `echo` command to put the full path into our PATH:

```
cd GToTree-1.4.2/bin # make sure you are in this bin directory
echo "export PATH=\"$(pwd):\$PATH\"" >> ~/.bash_profile
```

### Add path to included HMM files
If you'd like to more easily be able to use the included single-copy gene HMM profiles, you can also add a variable to your bash profile so that you don't need to provide the full path to them whenever you use them. If you change directories into the "hmm_sets" directory, this can be done in a similar way as above:

```
cd ../hmm_sets/ # from where we were above
echo "export GToTree_HMM_dir=\"$(pwd)/\"" >> ~/.bash_profile
```

Last thing to do is `source` the ~/.bash_profile we just modified so those changes take effect in our current session:

```
source ~/.bash_profile
```

You can run `gtt-hmms` with no arguments to make sure the default HMM directory is set, and see what taxa the currently available HMM files can more specifically target.

And now if you type `GToTree` with no arguments, you should see the help menu (but note that you still need to take care of the dependencies presented below before you're ready to rock):


```
               GToTree v1.4.2 (github.com/AstrobioMike/GToTree)


 --------------------------------  HELP INFO  ---------------------------------

  This program takes input genomes from various sources and ultimately produces
  a phylogenomic tree. You can find detailed usage information at:
                                  github.com/AstrobioMike/GToTree/wiki

    Required inputs include:

      1) Input genomes in one or any combination of the following formats:
        - [-a <file>] single-column file of NCBI assembly accessions
        - [-g <file>] single-column file with the paths to each GenBank file
        - [-f <file>] single-column file with the paths to each fasta file
        - [-A <file>] single-column file with the paths to each amino acid file,
                      each file should hold the coding sequences for just one genome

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

        - [-p <file>] single-column file of additiona PFam targets to search for.
                  Table of hit counts, fasta of hit sequences, and files compatible
                  with the iToL web-based tree-viewer will be generated for each
                  target. See visualization of gene presence/absence example at
                  github.com/AstrobioMike/GToTree/wiki/example-usage for example.

        - [-N] default: false
                  No tree. Generate alignment only.

        - [-T <str>] default: FastTree
                  Which program to use for tree generation. Currently supported are
                  "FastTree" and "IQ-TREE". As of now, these run with default settings
                  only (and IQ-TREE includes "-mset WAG,LG". To run either with more
                  specific options (and there is a lot of room for variation here), you
                  can use the output alignment file from GToTree as input.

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

        - [-n <int> ] default: 2
                  The number of cpus you'd like to use during the HMM search.

        - [-j <int> ] default: 1
                  The number of jobs you'd like to run in parallel during steps
                  that are parallelizable.

        - [-B ] default: false
                  Provide this flag with no arguments if you'd like to run GToTree
                  in "best-hit" mode. By default, if a SCG has more than one hit
                  in a given genome, GToTree won't include a sequence for that target
                  from that genome in the final alignment. With this flag provided,
                  GToTree will use the best hit. See here for more discussion:
                  github.com/AstrobioMike/GToTree/wiki/things-to-consider

        - [-d ] default: false
                  Provide this flag with no arguments if you'd like to keep the
                  temporary directory. (mostly useful for debugging)

    Example usage:

	 GToTree -a ncbi_accessions.txt -g genbank_files.txt -f fasta_files.txt -H Bacteria -t -j 4
```

## Installing dependencies without conda
By **far**, the easiest way to get all the dependencies up and running is with [conda](https://conda.io/docs/) as done above. But if you don't want to use conda, here are links to installing all the dependencies (be sure to install Easel along with HMMER3 as well if you are doing things the non-conda way).

### Essential dependencies
If you use GToTree, please cite these folks :) 

- **[Biopython](https://biopython.org/wiki/Download)** - [citation](https://academic.oup.com/bioinformatics/article/25/11/1422/330687)
- **[HMMER3](http://hmmer.org/download.html)** v3.2.1 - citation: they note in the [user manual](http://eddylab.org/software/hmmer/Userguide.pdf) to cite the website, but there is also [this paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002195)  
- **[Muscle](https://www.drive5.com/muscle/downloads.htm)** v3.8.1551 - [citation](https://academic.oup.com/nar/article/32/5/1792/2380623)  
- **[Trimal](http://trimal.cgenomics.org/downloads)** v1.4.1 - [citation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2712344/)  
- **[FastTree](http://www.microbesonline.org/fasttree/)** v2.1.10 - [citation](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0009490)  

### Optional dependencies depending on use
If you use GToTree in a manner that uses these tools, please cite these folks :)  

- **[Prodigal](https://github.com/hyattpd/Prodigal)** v2.6.3 - [citation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2848648/)  
  - *if providing input genomes in fasta format, or GenBank format with no CDS annotations, or NCBI accessions to genomes with no gene calls*
  - *if providing input genomes as NCBI assembly accessions*
- **[TaxonKit](https://bioinf.shenwei.me/taxonkit/)** v0.3.0 - citation: I'm not sure how to cite them yet
  - *if changing genome labels based on lineage information for input genomes with associated NCBI taxids*
- **[GNU Parallel](https://www.gnu.org/software/parallel/)** v20161122 - [citation info](https://www.gnu.org/software/parallel/parallel_design.html#Citation-notice)
  - *if running in parallel (can make a big difference even on a laptop)*
- **[IQ-TREE](http://www.iqtree.org/)** v1.6.9 - [citation](https://academic.oup.com/mbe/article/32/1/268/2925592)

---
>**NOTE:** If doing a non-conda installation, you may need to also temporarily change your terminal's localization settings (particularly if you're not in the United States or Australia), as GToTree expect things to be encoded a certain way. If you run **`locale`** in the terminal, you will get a list of these. If any do *not* say "en_US.UTF-8", then you can run these two commands to temporarily change them (for the current terminal session): **`export LC_ALL="en_US.UTF-8"`** and **`export LANG="en_US.UTF-8"`**. Now in this terminal window, GToTree will run appropriately. When you open a new terminal, your settings will be back to the way they were.
---