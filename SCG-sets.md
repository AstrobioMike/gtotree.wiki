This will be formatted and all code added soon, but here is the gist of it for now.

1) I took all 17,929 Pfams from the current release and filtered out those that didn’t cover more than 50% (on average) of the underlying protein sequences that went into building that Pfams HMM (this ensure there will be no two Pfams from the same source protein included). This left 8,924 Pfams.

2) I then downloaded all “complete” bacterial genomes currently available from NCBI (11,405 as accessed a few days ago) and ran the HMM search counting how many hits were reported for each pfam, for each genome.

3) I then only kept Pfams with only 1 hit in greater than or equal to 90% of all genomes to make the Bacterial SCG-set, and did the same for all Phyla with greater than 99 genomes, and all Proteobacterial classes with greater than 99 genomes. 

So, for instance, if I am making a tree of all the *Staphylococcus* genomes I can get my hands on, I would use the Firmicutes SCG-set. 

## Code
### Downloading and filtering Pfams
### Retrieving the accessions for complete bacterial genomes from NCBI