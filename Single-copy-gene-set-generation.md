This will be formatted and all code added soon, but here is the gist of it for now.

1) I took all 17,929 Pfams from the current release and filtered out those that didn’t cover more than 50% (on average) of the underlying protein sequences that went into building that Pfams HMM (this ensure there will be no two Pfams from the same source protein included). This left 8,924 Pfams.

2) I then downloaded all “complete” bacterial genomes currently available from NCBI (11,405 as accessed a few days ago) and ran the HMM search counting how many hits were reported for each pfam, for each genome.

3) I then only kept Pfams with only 1 hit in greater than or equal to 90% of all genomes. 

This left 74, the hmm file can be found [here](https://github.com/AstrobioMike/GToTree/tree/master/hmm_sets).

|Pfam Accession|Pfam Name|
|:----:|------|
|PF01812.20|5-FTHF_cyc-lig|
|PF00406.22|ADK|
|PF01808.18|AICARFT_IMPCHas|
|PF00231.19|ATP-synt|
|PF00119.20|ATP-synt_A|
|PF00709.21|Adenylsucc_synt|
|PF01264.21|Chorismate_synt|
|PF00889.19|EF_TS|
|PF02601.15|Exonuc_VII_L|
|PF02609.16|Exonuc_VII_S|
|PF01025.19|GrpE|
|PF01725.16|Ham1p_like|
|PF01715.17|IPPT|
|PF00213.18|OSCP|
|PF00162.19|PGK|
|PF01195.19|Pept_tRNA_hydro|
|PF01252.18|Peptidase_A8|
|PF01416.20|PseudoU_synth_1|
|PF02033.18|RBFA|
|PF01193.24|RNA_pol_L|
|PF01192.22|RNA_pol_Rpb6|
|PF01765.19|RRF|
|PF02565.15|RecO_C|
|PF00825.18|Ribonuclease_P|
|PF00164.25|Ribosom_S12_S23|
|PF00687.21|Ribosomal_L1|
|PF00572.18|Ribosomal_L13|
|PF00238.19|Ribosomal_L14|
|PF00252.18|Ribosomal_L16|
|PF01196.19|Ribosomal_L17|
|PF00861.22|Ribosomal_L18p|
|PF01245.20|Ribosomal_L19|
|PF00453.18|Ribosomal_L20|
|PF00829.21|Ribosomal_L21p|
|PF00237.19|Ribosomal_L22|
|PF00276.20|Ribosomal_L23|
|PF01016.19|Ribosomal_L27|
|PF00828.19|Ribosomal_L27A|
|PF00830.19|Ribosomal_L28|
|PF00831.23|Ribosomal_L29|
|PF00297.22|Ribosomal_L3|
|PF01783.23|Ribosomal_L32p|
|PF00468.17|Ribosomal_L34|
|PF01632.19|Ribosomal_L35p|
|PF00573.22|Ribosomal_L4|
|PF00347.23|Ribosomal_L6|
|PF03948.14|Ribosomal_L9_C|
|PF00338.22|Ribosomal_S10|
|PF00411.19|Ribosomal_S11|
|PF00416.22|Ribosomal_S13|
|PF00312.22|Ribosomal_S15|
|PF00886.19|Ribosomal_S16|
|PF00366.20|Ribosomal_S17|
|PF00203.21|Ribosomal_S19|
|PF00318.20|Ribosomal_S2|
|PF01649.18|Ribosomal_S20p|
|PF01250.17|Ribosomal_S6|
|PF00177.21|Ribosomal_S7|
|PF00410.19|Ribosomal_S8|
|PF00380.19|Ribosomal_S9|
|PF02410.15|RsfS|
|PF03652.15|RuvX|
|PF00584.20|SecE|
|PF03840.14|SecG|
|PF00344.20|SecY|
|PF01668.18|SmpB|
|PF02367.17|TsaE|
|PF02130.17|UPF0054|
|PF02699.15|YajC|
|PF01809.18|YidD|
|PF01176.19|eIF-1a|
|PF17136.4|ribosomal_L24|
|PF00750.19|tRNA-synt_1d|
|PF01746.21|tRNA_m1G_MT|