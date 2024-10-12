We will demonstrate an example run of PhaBOX2 on a small dataset here. We assume the tool has been installed according to the installation instructions.

# 📘&nbsp; Running phabox2 using an example

First, let's download the example dataset **exmaple_contigs.fa** and the phabox database (if you have not downloaded it yet), containing 390 sequences:

```bash
wget https://github.com/KennthShang/PhaBOX/releases/download/v2.0.0/example_contigs.fa
wget https://github.com/KennthShang/PhaBOX/releases/download/v2.0.0/phabox_db_v2.0.0.zip

# unzip the database
unzip phabox_db_v2.0.0.zip  > /dev/null

# In case you are in mainland CHINA and cannot reach the files, try Badidu Cloud
Link for example_contigs.fa:  https://pan.baidu.com/s/1zNNt9fURiIuobkuUy0xfiA PWD: d5py 
Link for the database: https://pan.baidu.com/s/115tXk6tHBBHh28T-t8b99w PWD: q1mc 
```

A screenshot of the **exmaple_contigs.fa** should look like:

``` bash
>example_0
AGATACTAACTCTGCTGCATAGACAAGAAATTCGTCTTTGCGGGAATATTTACCTGCAAG
GTATATTTTCACATTAACCTCTCAAAAAGCGTTTAACCACTGCTGGTACAACCCCATTTC
CACAGGCTCTAATCCTGTCCAACCGATTGGCAACCCTTGCAGCCACTCGACCCAGTCCGG
GTTCAGTTGACCACCAACCACATTCGGTAACTGGAAATTTCTGCTTGATGGGCCTTTCCA
·······
```

The next step is to run phabox2 to classify these contigs. There are many options for users. Here, we only demonstrate the basic usage of running phabox2. Detailed options can be found in the [Options](https://github.com/KennthShang/PhaBOX/wiki/Outputs).


```bash
phabox2 --task end_to_end --contigs example_contigs.fa --outpth example_out --threads 40 --dbdir phabox_db_v2.0.0
```

Here, we set the output folder as `example_out` and use the `end_to_end` mode to run phabox2. In this mode, phabox2 will identify the viruses in the **exmaple_contigs.fa** and assign taxonomy classification, host, and lifestyle (if it's a prokaryotic virus) to the identified viruses. 

During the run, the logs in the console will show the current step in phabox2:
```bash
Running program: PhaMer (virus identification)
[1/7] filtering the length of contigs...
[2/7] calling genes with prodigal...
[3/7] running all-against-all alignment...
[4/7] converting sequences to sentences for language model...
[5/7] Predicting the viruses...
······
Running program: PhaGCN (taxonomy classification)
······
Running program: CHERRY (Host prediction)
······
Running program: PhaTYP (Lifestyle prediction)
······
```

If the run is completed successfully, in the end, we will see this console output providing some statistics about the number of hits that were found:

```bash
PhaMer finished! please check the results in example_out/final_prediction/phamer_prediction.tsv
PhaGCN finished! please check the results in example_out/final_prediction/phagcn_prediction.tsv
Cherry finished! please check the results in example_out/final_prediction/cherry_prediction.tsv
PhaTYP finished! please check the results in example_out/final_prediction/phatyp_prediction.tsv
Summarized finished! please check the results in example_out/final_prediction/final_prediction_summary.tsv
```

# 📘&nbsp; Interpreting the standard output

In the `end_to_end` mode, a summary file `final_prediction_summary.tsv` containing all the results is provided. It is the merged file of the four sub-programs. Because there are too many columns in this file, we will detail the output separately in this tutorial:

## 📊&nbsp; PhaMer (Identification)
We will inspect the beginning of the output file like so:
```bash
head example_out/final_prediction/phamer_prediction.tsv
```

Here, we will see the first ten lines of the file, showing predictions for ten contigs:
```bash
Accession       Length  Pred    Proportion      PhaMerScore     PhaMerConfidence
example_0       29445   virus   0.1             1.0             lower than reject threshold
example_2       5971    virus   0.86            1.0             high-confidence
example_3       7987    virus   0.19            1.0             low-confidence
example_4       15275   virus   0.14            1.0             low-confidence
example_5       5021    virus   0.2             0.99            low-confidence
example_7       10812   virus   0.22            1.0             low-confidence
example_8       10215   virus   0.22            1.0             low-confidence
example_9       6528    virus   0.67            1.0             medium-confidence
example_10      43803   virus   0.21            1.0             low-confidence
```
The file is generated in tabular-separated (TSV) format composed of six fields:
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **Pred**: virus or non-virus.
4. **Proportion**: the proportion of the proteins that can be aligned to the virus database (from 0 to 1).
5. **PhaMerScore**: the prediction score given by the deep learning model.
6. **PhaMerConfidence**: the confidence of prediction, determined by both **Proportion** and **PhaMerScore**. There are four kinds of value: high-confidence, medium-confidence, low-confidence, and lower than reject threshold (according to the --reject parameter, default: 0.1).

In the `end-to-end` mode, prediction with **non-virus** will be filtered in the following taxonomy, host, and lifestyle prediction tasks. For the virus with **low-confidence** and **lower than reject threshold**, we recommend you to run the `--task contamination` to check their sequence quality.


## 📊&nbsp; PhaGCN (Taxonomy)

Same as PhaMer, we will inspect the beginning of the output file like so:
```bash
head example_out/final_prediction/phagcn_prediction.tsv
```

Here, we will see the first ten lines of the file, showing predictions for ten contigs:
```bash 
Accession       Length  Lineage PhaGCNScore     Genus   GenusCluster
example_0       29445   superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes 1.00;1.00;1.00;1.00;1.00;1.00;0.58;0.58 -       singleton
example_10      43803   superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes 1.00;1.00;0.97;0.97;0.97;0.97           -       singleton
example_100     11962   superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes 1.00;1.00;1.00;1.00;1.00;1.00           -       singleton
example_101     9464    superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes 1.00;1.00;1.00;1.00;1.00;1.00           -       singleton
example_102     8878    superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes 1.00;1.00;1.00;1.00;1.00;1.00           -       singleton
example_103     11376   superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes;genus:Jasminevirus      1.00;1.00;1.00;1.00;1.00;1.00;1.00      Jasminevirus      known_genus
example_104     15229   superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes;subfamily:Arquatrovirinae       1.00;1.00;1.00;1.00;1.00;1.00;0.59      -       singleton
example_105     5278    superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes;order:Thumleimavirales  1.00;1.00;0.62;0.62;0.62;0.62;0.62      -       singleton
example_106     21345   superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes 1.00;1.00;1.00;1.00;1.00;1.00           -       singleton
```
The file is generated in tabular-separated (TSV) format composed of six fields:
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **Lineage**: the predicted taxonomy lineage (NCBI version) of the contigs. Each rank is separated by the ';'.
4. **PhaGCNScore**: the predicted score for each rank in the lineage. Each rank is separated by the ';'.
5. **Genus**: whether the contig has a genus level name ('-' means unknown).
6. **GenusCluster**: if the **Genus** is '-', the program will assign a genus-level grouping result: group_idx (idx = 1, 2, 3, ...) or singleton. This can be viewed as genus-level OTUs based on the average shared protein identities between sequences.


## 📊&nbsp; CHERRY (Host)
Same as PhaMer, we will inspect the beginning of the output file like so:
```bash
head example_out/final_prediction/cherry_prediction.tsv
```

Here, we will see the first ten lines of the file, showing predictions for ten contigs:
```bash
Accession       Length  Host                                            CHERRYScore     Method
example_99      6612    species:Halobiforma_lacisalsi                   1.00            CRISPR-based
example_98      13996   species:Salinispora_arenicola                   1.00            CRISPR-based
example_97      9627    species:Acidipropionibacterium_virtanenii       1.00            CRISPR-based
example_96      9544    species:Streptomyces_atratus                    1.00            CRISPR-based
example_95      16220   species:Streptomyces_viridosporus               1.00            CRISPR-based
example_94      12534   species:Actinocorallia_herbida                  1.00            CRISPR-based
example_93      5437    species:Neisseria_meningitidis                  1.00            CRISPR-based
example_9       6528    -                                               0.0             -
example_89      16141   species:Salinisphaera_halophila                 1.00            CRISPR-based
```
The file is generated in tabular-separated (TSV) format composed of five fields:
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **Host**: the predicted host (NCBI taxonomy) of the contigs. '-' means unknown host.
4. **CHERRYScore**: the predicted score from the model.
5. **Method**: 'AAI-based' or 'CRISPR-based'. 

## 📊&nbsp; PhaTYP (Lifestyle)
Same as PhaMer, we will inspect the beginning of the output file like so:
```bash
head example_out/final_prediction/phatyp_prediction.tsv
```

Here, we will see the first ten lines of the file, showing predictions for ten contigs:
```bash
Accession       Length  TYPE            PhaTYPScore
example_0       29445   virulent        1.0
example_2       5971    temperate       1.0
example_3       7987    temperate       0.64
example_4       15275   temperate       1.0
example_5       5021    temperate       0.91
example_7       10812   virulent        1.0
example_8       10215   temperate       1.0
example_9       6528    unpredicted     0.0
example_10      43803   virulent        0.99
```
The file is generated in tabular-separated (TSV) format composed of four fields:
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **TYPE**: virulent or temperate (virus).
4. **PhaTYPScore**: the prediction score given by the deep learning model.

## 📊&nbsp; Contamination
If you run the `--task contamination`, you can check the main results in example_out/final_prediction/contamination.tsv
```bash
Accession      Length   Total_genes  Viral_genes  Prokaryotic_genes  Kmer_freq  Contamination  Provirus   Pure_viral
example_270    6617            6            2            0           1.0        0              No         High quality
example_271    17630           28           9            0           1.0        0              No         High quality
example_272    9329            14           6            0           1.0        0              No         High quality
example_273    10701           14           2            0           1.0        0              No         High quality
example_274    7059            6            1            1           1.0        47.06          Yes        Low quality
example_275    10151           19           2            0           1.0        0              No         High quality
example_276    13338           19           6            2           1.0        0              No         High quality
example_277    5735            3            2            0           1.0        0              No         High quality
example_278    5372            9            0            0           1.0        0              No         High quality
example_279    6236            7            4            1           1.0        12.24          Yes        Low quality
```
The file is generated in tabular-separated (TSV) format composed of nine fields:
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **Total_genes**: number of genes in the contigs (predicted by prodigal-gv)
4. **Viral_genes**: number of viral marker genes
5. **Prokaryotic_genes**: number of prokaryotic marker genes
6. **Kmer_freq**: average frequency of 20-mer. This is a value to estimate the copy number of the genes; usually, the Kmer_freq of 99.9% virus is less than 1.25.
7. **Contamination**: 
8. **Provirus**: Whether the sequence is a provirus
9. **Pure_viral**: High quality or Medium quality or Low quality
