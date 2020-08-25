---

This page demonstrates a few examples from start-to-finish. The data files, run log, and results for most examples (except the large gene/presence visualization one) are packaged with GToTree.

---

# Examples

1. [***Alteromonas* example**](example-usage#alteromonas-example) – here we have a newly recovered genome of interest and we want to see where it fits into its evolutionary landscape with its closest known relatives 
2. [**Using GToTree with the Genome Taxonomy Database (GTDB)**]() – coming soon, but GTDB taxonomy info can be added by providing the `-D` flag, and a helper program is available as of v1.5.10 for searching the GTDB by taxonomy to grab input accessions for GToTree (see `gtt-get-accessions-from-GTDB -h`) 🙂
3. [**Visualization of gene presence/absence across the bacterial domain**](example-usage#visualization-of-gene-presenceabsence-across-the-bacterial-domain) – it can sometimes be useful to visualize the presence/absence of a gene or trait across a clade of interest or entire domain, as this may reveal interesting patterns about its evolutionary distribution
4. [**Tree of Life example**](example-usage#tol-example) – code for generating the 3-domain tree demonstrated in the [original GToTree paper](https://doi.org/10.1093/bioinformatics/btz188)
5. [**Using the alignment and partitions file with another program**](example-usage#using-the-alignment-and-partitions-file-with-another-program) – allowing for more functionality provided by dedicated tree-building programs, specifically mixed-model tree-building 

# *Alteromonas* example
The code and files for this example are in the `GToTree/example_run/` sub-directory, but can also be just followed along with below.

## The setup
During my PhD I had the privilege of working on a really cool, nitrogen-fixing, marine cyanobacterium called *Trichodesmium*. This bug seems to only live in perpetual association with a consortium of other microorganisms – there are no pure (axenic) cultures of *Trichodesmium* by itself, it just doesn't seem to be happy without its buddies. One of the highly conserved organisms (here meaning consistently present to some extent across all *Trichodesmium* samples, but not in non-*Trichodesmium* "controls") that came out of this work was an *Alteromonas* **m**etagenome-**a**ssembled **g**enome (MAG) – work on this is presented in [this paper](https://www.nature.com/articles/ismej201749). 

**Here we are going to use GToTree to generate a de novo phylogenomic tree with this "new" *Alteromonas* MAG and all of the *Alteromonas* genomes available in NCBI's RefSeq database.**

## Generating inputs
### Genomes
The inputs will be: 1) the fasta file of our "new" MAG; 2) a list of accessions of *Alteromonas* genomes from NCBI's RefSeq; and 3) an Alphaproteobacteria to serve as a root. 

**1)** We can download the MAG fasta file from NCBI and decompress it like such:

```bash
curl ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/002/271/865/GCA_002271865.1_ASM227186v1/GCA_002271865.1_ASM227186v1_genomic.fna.gz | gunzip - > GCA_002271865.1.fa
```

<a id="accessions"></a>
**2)** We can search [NCBI's assembly database](https://www.ncbi.nlm.nih.gov/assembly/) on their website to get the accessions for all RefSeq *Alteromonas* genomes with the following search string: `Alteromonas[ORGN] AND "latest refseq"[filter] AND "complete genome"[filter]` (when this was put together on 1-Jan-2019, this returned 31 hits). You can download a summary file by selecting "Send to:" at the top right, and setting the options as shown here:

<img src="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/GToTree-alteromonas-search.png">

Clicking create file will download these as "assembly_result.txt". Here we are using the RefSeq assembly accessions (those that start with "GCF_...", but GToTree also handles GenBank assembly accessions (those that start with "GCA_"). For us here we are going to take the RefSeq accessions from the 3rd column, but if you are following this and want to work with genomes available in GenBank but not in RefSeq, you would want to take the first column.  

In our case here, we can take just the RefSeq accessions with the following:

```bash
tail -n +2 assembly_result.txt | cut -f 3 > alteromonas_refseq_accessions.txt
```

If you're unfamiliar with this line of code, and want to get to know working at the command line better, a good place to start is [here](https://astrobiomike.github.io/unix/unix-intro) :) 

---
> **NOTE**: This part of the process (generating the accessions list of the reference genomes we want) can actually be done completely at the command line. [EDirect](https://dataguide.nlm.nih.gov/edirect/documentation.html) is a command-line tool for accessing NCBI's databases. It can have a bit of a learning curve, but is definitely worthwhile if you use information from NCBI databases frequently. EDirect comes installed with GToTree if installed with conda. With EDirect, this accessions file could be created at the command line as such: `esearch -query 'Alteromonas[ORGN] AND "latest refseq"[filter] AND "complete genome"[filter] AND (latest[filter] AND all[filter] NOT anomalous[filter])' -db assembly | esummary | xtract -pattern DocumentSummary -def "NA" -element AssemblyAccession > alteromonas_refseq_accessions.txt`. I have more examples of using EDirect at [this page here](https://astrobiomike.github.io/unix/ncbi_eutils) if interested 🙂

---

**3)** And to have an outgroup to root the tree with, and to incorporate a GenBank file which GToTree can handle as input as well, we'll take an alphaproteobacterium:

```bash
curl ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/011/365/GCF_000011365.1_ASM1136v1/GCF_000011365.1_ASM1136v1_genomic.gbff.gz | gunzip - > GCF_000011365.1.gbff
```
### Mapping file for labeling specific genomes
Often it is helpful to have specific labels for specific genomes in a tree. In this case we may want to have our "new" MAG labeled as "Our_Alteromonas_MAG", instead of just "GCA_002271865.1", and we may want to label our root as "Alpha_root" instead of "GCF_000011365.1". GToTree uses [TaxonKit](https://bioinf.shenwei.me/taxonkit/) to add lineage information to any genomes that have such information associated with them (whether provided as NCBI accessions or GenBank files), but we can also swap labels of specific genomes we know we care about and want to be able to find more easily.

To do that we just need to provide a 2-column, tab-delimited file that has the initial genome ID in the first column (this will be either the NCBI accession or the file name (depending on how the genome was provided). Here's how ours looks in this case:

```bash
cat genome_to_id_map.tsv
```
```
GCA_002271865.1.fa	Our_Alteromonas_MAG
GCF_000011365.1.gbff	GCF_000011365.1_Alpha_Outgroup
```
---
> **NOTE:** User-provided labels given to genomes listed in this mapping file (passed to the program with the `-m` flag) will always take precedence over any automated lineage swapping.

---

## Running GToTree
The accessions file can be provided as-is, but to tell GToTree which fasta and genbank files to work on, we need to put their names (or [paths](https://astrobiomike.github.io/unix/getting-started#the-unix-file-system-structure)) into files. In the case here, this will get the job done:

```bash
ls *.fa > fasta_files.txt
ls *.gbff > genbank_files.txt
```

Now we are set to run GToTree :)

We can check which [single-copy gene HMM profiles](https://github.com/AstrobioMike/GToTree/wiki/SCG-sets) are available by running `gtt-hmms`, and since *Alteromonas* is within the Gammaproteobacteria, we will use that one:

> **Note:** If you're not familiar with seeing things like the codeblock just below, you can ignore the backslashes (`\`) in here. They are only there to ["escape"](https://en.wikipedia.org/wiki/Backslash) the return characters so this can all be seen at once (instead of one long line you'd have to scroll), and so it can be copy-and-pasted if wanted 😊

```bash
GToTree -a alteromonas_refseq_accessions.txt -g genbank_files.txt \
        -f fasta_files.txt -H Gammaproteobacteria \
        -t -L Species,Strain -m genome_to_id_map.tsv -j 4 \
        -o Alteromonas_example
```

> **Code Breakdown:**
>  * **-a** – the file with the list of accessions  
>  * **-g** – the file holding the genbank paths  
>  * **-f** – the file holding the fasta paths  
>  * **-H** – the desired HMM profiles to use (can view all default available with `gtt-hmms`)  
>  * **-t** – specifies to use TaxonKit to add labels with lineage information to the tree  
>  * **-L** – specifies the ranks to add when adding lineage information to the tree, since here we are working with all *Alteromonas*, we don't really need more than the Species (or "specific name", which in NCBI includes the Genus) and Strain (if available)  
>  * **-m** – the mapping file specifying specific labels for specific input genomes  
>  * **-j** – the number of jobs to run in parallel when possible  
>  * **-o** – the output prefix for primary output files  

## Viewing/Editing the tree
The output tree file "Alteromonas_aligned_SCGs_mod_names.tre" is in newick format and can be viewed/edited with any general tree program. A good one for large trees that I have installed on my laptop and use regularly is [Dendroscope](http://dendroscope.org/). And a good web-based one is the [Interactive Tree of Life](https://itol.embl.de/). 

If we go to the [Interactive Tree of Life upload page](https://itol.embl.de/upload.cgi), we can upload the tree file we just created. After rooting at our alpha outgroup and coloring our "new" MAG blue, we can see it's among the *Alteromonas macleodii* references:

<img src="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/GToTree-alteromonas-full-tree.png">

And taking a closer look, based on these 172 gammaproteobacterial SCGs it is most closely related to reference strain Te101:

<img src="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/GToTree-alteromonas-pruned-tree.png">

Beyond taxonomy and knowing the most similar reference genome available, having some idea of this layout can help guide further decisions. For instance, if comparative genomics were the goal, it would help to know at the start that the species **A. macleodii** and **A. mediterranea** are much more closely related to each other than either are to **A. stellipolaris** or **A. naphthalenivorans**. Or if the goal is pursuing pangenomics with an analysis and visualization program like [anvi’o](http://merenlab.org/2016/11/08/pangenomics-v2/), knowing the evolutionary landscape like this can also help in choosing which reference genomes to include. 

---
---

# Visualization of gene presence/absence across the bacterial domain

<p align="center">
  <a href="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/FliT_bacterial_distribution.pdf" target="_blank"><img src="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/FliT_bacterial_distribution.png"></a>
  <br>
</p>

## The setup
Depending on the scope of the question being pursued, it can sometimes be useful to visualize a trait or characteristic across an entire domain or large clade, as this may reveal patterns about its evolutionary distribution. The presence or absence of a particular trait in a given genome can be acquired in any fashion – e.g., using annotations already available, using a program to identify a specific antibiotic resistance marker if that's your thing, or searching for genes of interest based on hidden Markov Models (HMMs) with [HMMER3](http://hmmer.org/). GToTree already uses these to find single-copy genes, but now supports the added functionality of searching for any additional target [PFam](https://pfam.xfam.org/) accessions. While downloading all genomes to find single-copy genes for building the tree, if provided a file of additional PFam targets, GToTree will also search for these in each genome and: 1) pull out and store the hit sequences; 2) generate a count table of hits per genome; and 3) generate an [Interactive Tree of Life](https://itol.embl.de/)-compatible file for each target so all can be easily visualized at their [upload site](https://itol.embl.de/upload.cgi)! 

Here we will demonstrate this searching for the presence of flagellar protein FliT ([PF05400.13](https://pfam.xfam.org/family/PF05400.13)) in 5,550 bacterial genomes pulled from NCBI’s RefSeq. 

>Note: This is not a particularly quick example because it is done at a large scale, so while it may not be great for following along executing the code, it shows the process. Things can be done the same way on any smaller subset of organisms with any PFam targets (or with any other metric for a characteristic, as discussed below). If you'd like to run a quick example, you can in the "test_data" directory that comes with GToTree. The data, results, and log files for this example are stored [here on figshare](https://figshare.com/articles/GTotree_gene_presence_absence_across_bacteria_example/8275073).

## Getting accessions
The accessions from NCBI's RefSeq could be attained with the following search string on NCBI's website `"bacteria"[filter] AND "latest refseq"[filter] AND ("reference genome"[filter] OR "representative genome"[filter])`, as shown above in the [*Alteromonas* example](https://github.com/AstrobioMike/GToTree/wiki/example-usage#genomes). These can also be retrieved entirely from the command line like so:

```bash
esearch -query '"bacteria"[filter] AND "latest refseq"[filter] AND ("reference genome"[filter] OR "representative genome"[filter])' -db assembly | esummary | xtract -pattern DocumentSummary -def "NA" -element AssemblyAccession > accessions.txt
```

When performed on 3-June-2019, this returned 5,550 genomes.  

## Specifying additional target PFams
For this example we're just looking for the flagellar protein FliT ([PF05400.13](https://pfam.xfam.org/family/PF05400.13)), but we could search for as many as we'd like. So for good measure let's add another one to the list, a ribosomal protein ([PF00238.19](https://pfam.xfam.org/family/PF00238.19)). Here's just throwing them into a file:

```bash
echo "PF00238.19\nPF05400.13" > pfam-targets.txt
```

## Running GToTree
With our NCBI assembly accessions stored in the file "accessions.txt":

```bash
head accessions.txt
```

```
GCF_000765805.2
GCF_000763135.2
GCF_000762875.2
GCF_000765745.2
GCF_000765905.2
GCF_002075285.3
GCF_000158095.2
GCF_000974685.2
GCF_001687475.2
GCF_000953855.2
```

>Note: As when running GToTree without additional PFam targets, we could provide any combination of NCBI accessions, GenBank, fasta, or amino acid files here, though we're just using accessions now. 

And our additional target PFam accessions stored in a file, here called "pfam-targets.txt":

```bash
head pfam-targets.txt
```

```
PF00238.19
PF05400.13
```

We're all set to run GToTree:

```bash
GToTree -a accessions.txt -H Universal -p pfam-targets.txt -t -j 50 -o FliT_bacterial_tree
```

>Note: I used the Universal SCG-set with just 15 targets to save time just for this example. But in general, it's best to use the SCG-set that is most specific to the breadth of organisms you are treeing, and here that would be the Bacteria SCG-set which has 74 targets. You can see all available SGC-sets that come with GToTree by running `gtt-hmms`. 

## Visualizing the tree
When that finishes, among other things, our output `FliT_bacterial_tree/` directory holds our final tree, `FliT_bacterial_tree.tre`, and a subdirectory holding information about our additional PFam targets called `additional_pfam_search_results/` that contains our FliT iToL-compatible file for coloring those branches on the tree 😊 

To get the figure pictured at the start of this example, we just need to drag-and-drop the `FliT_bacterial_tree.tre` file onto the [Interactive Tree of Life upload page](https://itol.embl.de/upload.cgi), and then after that loads we can drag-and-drop our `additional_pfam_search_results/PF05400.13-iToL.txt` file over the page to color the branches. Then I clicked "Unrooted", Labels "Off", and set the color of the regular branches to gray. That gets us to this point:

<p align="center">
  <img src="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/FliT_bacterial_distribution_iToL.png">
  <br>
</p>

Then I exported the tree from iToL and added the lines grouping major taxa and their names in a figure-editing program 😊 – I use [Affinity Designer](https://affinity.serif.com/en-us/designer/), which has a one-time purchase fee of $50, but [Inkscape](https://inkscape.org/) is a free and open-source alternative.
 
And that's how we end up with this:

<p align="center">
  <a href="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/FliT_bacterial_distribution.pdf" target="_blank"><img src="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/FliT_bacterial_distribution.png"></a>
</p>

>**NOTE:** If the characteristic you'd like to visualize does not come from PFams, GToTree has a helper script to create the iToL mapping file following a typical GToTree run. `GToTree-gen-iToL-map` takes as input the `All_genomes_summary_info.tsv` output file from a standard run, and a single-column file of the genomes that have the characteristic to be colored. 

---
---

# ToL Example
The code and files for this example are in the `GToTree/ToL_example/` sub-directory.

Run log:

```bash
# getting accessions for all refseq, complete, representative genomes (search originally performed on 20-Dec-2018)
esearch -query '"latest refseq"[filter] AND "complete genome"[filter] AND "representative genome"[filter] AND all[filter] NOT anomalous[filter]' -db assembly | esummary | xtract -pattern DocumentSummary -def "NA" -element AssemblyAccession > GToTree_ToL_accessions

# running GToTree:
GToTree -a GToTree_ToL_accessions -H Universal -t -j 4 -o ToL -G 0.4
```
> **NOTE:** This took about 60 minutes on my late 2013 MacBook Pro.

Taking the output tree file "ToL_aligned_SCGs_mod_names.tre" from that and loading it into a tree viewer/editor such as the web-hosted [Interactive Tree of Life](https://itol.embl.de/upload.cgi) gives us this view:  

<img src="https://github.com/AstrobioMike/AstrobioMike.github.io/blob/master/images/ToL_iToL_image.png">  

The [iToL](https://itol.embl.de/) is a pretty stellar program for viewing/editing trees. I also use [Dendroscope](http://dendroscope.org/) pretty regularly. 

---
---

# Using the alignment and partitions file with another program
Some tree-building programs allow for the incorporation of mixed models – meaning they will treat each gene differently rather than all the same. GToTree generates a partitions file that is compatible with most of these. If you wanted to do this, you might want to run GToTree in alignment-only mode (by adding the `-N` flag when running), and then take the alignment and partitions file into a stellar program like [iqtree](http://www.iqtree.org/) – which has [excellent documentation here](http://www.iqtree.org/doc/Home#documentation). While [iqtree](http://www.iqtree.org/) is installed with GToTree by default, running it within GToTree is doing things in a very standard, generic way. As discussed on the [Things to Consider page](https://github.com/AstrobioMike/GToTree/wiki/things-to-consider#an-important-caveat-on-the-idea-of-a-workflow-for-phylogenomics), you have to sacrifice some level of control as you broaden out to an entire workflow. So GToTree gives you the alignment and partitions file so if you'd like you can take them into something like [iqtree](http://www.iqtree.org/) and take advantage of all their functionality. If you're looking specifically for their information on mixed-model analysis, a good place to start is their [advanced documentation here](http://www.iqtree.org/doc/Advanced-Tutorial#partitioned-analysis-for-multi-gene-alignments).

Here is an example of one way you might do this with [iqtree](http://www.iqtree.org/) using the alignment and partitions outputs from the [*Alteromonas* example above](https://github.com/AstrobioMike/GToTree/wiki/example-usage#alteromonas-example). 

```bash
iqtree -s Alteromonas_example/Aligned_SCGs_mod_names.faa \
       -spp Alteromonas_example/run_files/Partitions.txt \
       -m MFP -bb 1000 -nt 4 -pre iqtree_out
```

> **Code Breakdown:**
>  * **-s** – the alignment file we got from GToTree  
>  * **-spp** – the partitions file we got from GToTree  
>  * **-m** – telling iqtree which model-finder settings to use  
>  * **-bb** – number of ["ultrafast" bootstraps](http://www.iqtree.org/doc/Tutorial#assessing-branch-supports-with-ultrafast-bootstrap-approximation) we want  
>  * **-nt** – number of threads we want to use  
>  * **-pre** – the prefix of the output files generated  


