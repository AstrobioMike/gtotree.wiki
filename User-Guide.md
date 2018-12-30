Coming soon, but there are example files and code in the "test_data" subdirectory.

## Inputs

## Outputs

## All options explained

## Tree-of-Life Example
More coming soon, but for now the manuscript tree-of-life example code and results are located in the `GToTree/ToL_example/` directory that comes with the repo.

Here is the run log:

```
# getting accessions for all refseq, complete, representative genomes (search originally performed on 20-Dec-2018)
esearch -query '"latest refseq"[filter] AND "complete genome"[filter] AND "representative genome"[filter] AND all[filter] NOT anomalous[filter]' -db assembly | esummary | xtract -pattern DocumentSummary -def "NA" -element AssemblyAccession > GToTree_ToL_accessions

# running GToTree:
time GToTree -a GToTree_ToL_accessions -H Universal_Hug_et_al.hmm -t -j 4 -o ToL -G 0.4
```