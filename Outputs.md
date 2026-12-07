Table of Contents
=================
* [📕&nbsp; Virus identification](#phamer)
* [📕&nbsp; Taxonomy classification](#phagcn)
* [📕&nbsp; Host prediction](#cherry)
* [📕&nbsp; Lifestyle prediction](#phatyp)
* [📕&nbsp; Protein annotation](#phavip)
* [📚&nbsp; End to end task](#general)
* [📗&nbsp; Contamination](#contamination)
* [📘&nbsp; vOTU grouping](#vOTU)
* [📙&nbsp; Phylogenetic tree](#Tree)
* [📓&nbsp; Special usage of outputs](#special)

All the outputs can be found in the `PATH_TO_OUT/final_prediction/` folder. According to the `--task` you run, the total number of files may differ.


<a name="phamer"></a>
### 📕&nbsp; PhaMer (Virus identification)


```
final_prediction
├── phamer_prediction.tsv
└── phamer_supplementary
    ├── all_predicted_contigs.fa    || DNA sequences > --length
    ├── all_predicted_protein.fa    || Proteins predicted by prodigal-gv
    ├── gene_annotation.tsv         || protein annotation based on blastp
    ├── predicted_virus.fa          || Vrial DNA sequences
    ├── predicted_virus_protein.fa  || Vrial proteins
    ├── alignment_results.tab       || blastp results against db
    └── uncertain_sequences_for_contamination_task.fa      || please run contamination task

```


The main output `phamer_prediction.tsv` is generated in tabular-separated (TSV) format composed of six fields:
```bash
Accession       Length  Pred    Proportion      PhaMerScore     PhaMerConfidence
example_0       29445   non-virus  0.09         0.09            lower than reject threshold
example_2       5971    virus   0.86            1.0             high-confidence
```
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **Pred**: virus or non-virus.
4. **Proportion**: the proportion of the proteins that can be aligned to the virus database (from 0 to 1).
5. **PhaMerScore**: the prediction score given by the deep learning model.
6. **PhaMerConfidence**: the confidence of prediction, determined by both **Proportion** and **PhaMerScore**.
    - high-confidence
    - medium-confidence
    - low-confidence
    - lower than reject threshold. `--reject` is a percentage and defaults to `10` (10%). This corresponds to a `Proportion` threshold of `0.10`.

For the virus with **low-confidence** or **lower than reject threshold**, we recommend you to run the `--task contamination` to check their sequence quality.


<a name="phagcn"></a>
### 📕&nbsp; PhaGCN (Taxonomy)
```
final_prediction
├── phagcn_prediction.tsv
└── phagcn_supplementary
    ├── all_predicted_contigs.fa   || DNA sequences > --length
    ├── all_predicted_protein.fa   || Proteins predicted by prodigal-gv
    ├── alignment_results.tab      || blastp results against db
    ├── gene_annotation.tsv        || protein annotation based on blastp
    ├── phagcn_network_edges.tsv   || network file for cytoscape
    └── phagcn_network_nodes.tsv   || network file for cytoscape

```
The main output `phagcn_prediction.tsv` is generated in tabular-separated (TSV) format composed of six fields:
```bash 
Accession       Length  Lineage PhaGCNScore     Genus   GenusCluster
example_0       29445   superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes 1.00;1.00;1.00;1.00;1.00;1.00;0.58;0.58 -       singleton
example_103     11376   superkingdom:Viruses;clade:Duplodnaviria;kingdom:Heunggongvirae;phylum:Uroviricota;class:Caudoviricetes;genus:Jasminevirus      1.00;1.00;1.00;1.00;1.00;1.00;1.00      Jasminevirus      known_genus
```
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **Lineage**: the predicted taxonomy lineage (NCBI version) of the contigs. Each rank is separated by the ';'.
4. **PhaGCNScore**: the predicted score for each rank in the lineage. Each rank is separated by the ';'.
5. **Genus**: whether the contig has a genus level name ('-' means unknown).
6. **GenusCluster**: if the **Genus** is '-', the program will assign a genus-level grouping result: group_idx (idx = 1, 2, 3, ...) or singleton. This can be viewed as genus-level OTUs based on the average shared protein identities between sequences.


<a name="cherry"></a>
### 📕&nbsp; CHERRY (Host)
```
final_prediction
├── cherry_prediction.tsv
└── cherry_supplementary
    ├── all_predicted_contigs.fa   || DNA sequences > --length
    ├── all_predicted_protein.fa   || Proteins predicted by prodigal-gv
    ├── alignment_results.tab      || blastp results against db
    ├── gene_annotation.tsv        || protein annotation based on blastp
    ├── cherry_network_edges.tsv   || network file for cytoscape
    └── cherry_network_nodes.tsv   || network file for cytoscape

```


The main output `cherry_prediction.tsv` is generated in tabular-separated (TSV) format composed of five fields:
```
Accession       Length  Host                                            CHERRYScore     Method    Host_NCBI_lineage	Host_GTDB_lineage
example_95	16220	species:Streptomyces sp. PanSC9	0.91	CRISPR-based (DB)	d__Bacteria;p__Actinobacteria;c__Actinobacteria;o__Streptomycetales;f__Streptomycetaceae;g__Streptomyces;s__Streptomyces sp. PanSC9	d__Bacteria;p__Actinomycetota;c__Actinomycetes;o__Streptomycetales;f__Streptomycetaceae;g__Streptomyces;s__Streptomyces sp900105245
example_98	13996	species:Salinispora arenicola	0.91	CRISPR-based (DB)	d__Bacteria;p__Actinobacteria;c__Actinobacteria;o__Micromonosporales;f__Micromonosporaceae;g__Salinispora;s__Salinispora arenicola	Not found
```
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **Host**: the predicted host (NCBI taxonomy) of the contigs. '-' means unknown host.
4. **CHERRYScore**: the predicted score from the model.
5. **Method**: 
   - CRISPR-based(MAG): CRISPRs alignment results from provided MAG (if any).
   - CRISPR-based(DB): CRISPRs alignment results from database. 
   - AAI-based: predicting host based on virus-similarity.
6. **Host_NCBI_lineage**: full taxonomy lineage based on NCBI Taxonomy.
7. **Host_GTDB_lineage**: full taxonomy lineage based on GTDB Taxonomy.

<a name="phatyp"></a>
### 📕&nbsp; PhaTYP (Lifestyle)
```
final_prediction
├── phatyp_prediction.tsv
└── phatyp_supplementary
    ├── all_predicted_contigs.fa   || DNA sequences > --length
    ├── all_predicted_protein.fa   || Proteins predicted by prodigal-gv
    ├── alignment_results.tab      || blastp results against db
    └── gene_annotation.tsv        || protein annotation based on blastp

```
The main output `phatyp_prediction.tsv` is generated in tabular-separated (TSV) format composed of four fields:

```bash
Accession       Length  TYPE            PhaTYPScore
example_0       29445   virulent        1.0
example_2       5971    temperate       1.0
```
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **TYPE**: virulent or temperate (virus).
4. **PhaTYPScore**: the prediction score given by the deep learning model.

<a name="phavip"></a>
### 📕&nbsp; PhaVIP (Annotation)
**Please note that** running task `end_to_end`, `phamer`, `phagcn`, `phatyp`, and `cherry`, will automatically run `phavip`. The output files are the same but the supplementary files will be dumped into the corresponding task.

```
final_prediction
├── phavip_prediction.tsv
└── phavip_supplementary
    ├── all_predicted_contigs.fa   || DNA sequences > --length
    ├── all_predicted_protein.fa   || Proteins predicted by prodigal-gv
    ├── alignment_results.tab      || blastp results against db
    └── gene_annotation.tsv        || protein annotation based on blastp

```
The main outputs are `phavip_prediction.tsv` and `gene_annotation.tsv` 

`gene_annotation.tsv` is generated in tabular-separated (TSV) format composed of five fields:
```
Accession  Length  Protein_num     Annotated_num   Annotation_rate
example_0       29445   210     20      0.10
example_1       10965   100     0       0.00
example_2       5971    35      30      0.86
```
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **Protein_num**: total number of predicted proteins.
4. **Annotated_num**: number of proteins that have significant alignments.
5. **Annotation_rate**: percentage of proteins that have annotations.


`gene_annotation.tsv` is generated in tabular-separated (TSV) format composed of four fields:

```bash
Genome  ORF     Start   End     Strand  GC      Annotation      pident  coverage
example_0       example_0_1     1       72      -1      0.375   hypothetical protein (no hit)   0.00    0.00
example_0       example_0_2     74      1048    -1      0.55    DNA methyltransferase   40.70   1.00
example_0       example_0_3     1045    3228    -1      0.477   DNA methylase   45.30   1.00
```
1. **Genome**: the accession or the name of the input contigs.
2. **ORF**: the ID of the translated protein.
3. **Start**: start position on the genome.
4. **End**: end position on the genome.
5. **Strand**: forward (1) or backward(-1).
6. **GC**: GC content.
7. **Annotation**: the annotation of the proteins.

**Please note that** there are two kinds of `hypothetical protein`:
- hypothetical protein (no hit): a protein has no alignment results to the reference database.
- hypothetical protein: a protein has alignment results but the annotation is "hypothetical protein"

<a name="general"></a>
## 📚&nbsp; End to end task

```
final_prediction
├── final_prediction_summary.tsv
├── phamer_supplementary
│   ├── all_predicted_contigs.fa
│   ├── all_predicted_protein.fa
│   ├── gene_annotation.tsv         || outputs of phavip
│   ├── predicted_virus.fa
│   ├── predicted_virus_protein.fa
│   ├── alignment_results.tab
│   └── uncertain_sequences_for_contamination_task.fa      || please run contamination task
├── phagcn_supplementary
│   ├── phagcn_network_edges.tsv
│   └── phagcn_network_nodes.tsv
├── cherry_supplementary
│   ├── cherry_network_edges.tsv
│   └── cherry_network_nodes.tsv
└── phatyp_supplementary
```

In the `end-to-end` mode, except for the aforementioned `xxx_prediction.tsv` files, a `final_prediction_summary.tsv` is generated by merging the outputs of all subprograms. 

In addition, prediction with **non-virus** will not be used in the following taxonomy, host, and lifestyle prediction tasks. 


<a name="contamination"></a>
### 📗&nbsp; Contamination
```
final_prediction
├── contamination_prediction.tsv  
└── contamination_supplementary
    ├── proviruses.fa                               || proteinal provirues
    ├── low_quality_virus.fa                        || low quality viruses
    ├── medium_quality_virus.fa                     || medium quality viruses
    ├── high_quality_virus.fa                       || high quality viruses
    ├── candidate_provirus.tsv                      || information of the provirus
    └── marker_gene_from_contamination_search.tsv   || marker gene annoation

```
The main output `contamination_prediction.tsv` is generated in tabular-separated (TSV) format composed of nine fields:

```bash
Accession      Length   Total_genes  Viral_genes  Prokaryotic_genes  Kmer_freq  Contamination  Provirus   Pure_viral
example_270    6617            6            2            0           1.0        0              No         High quality
example_271    17630           28           9            0           1.0        0              No         High quality
```
The file is generated in tabular-separated (TSV) format composed of nine fields:
1. **Accession**: the accession or the name of the input contigs.
2. **Length**: the length of input contigs.
3. **Total_genes**: number of genes in the contigs (predicted by prodigal-gv)
4. **Viral_genes**: number of viral marker genes
5. **Prokaryotic_genes**: number of prokaryotic marker genes
6. **Kmer_freq**: average frequency of 20-mer. 
   - This is a value to estimate the copy number of the genes; usually, the Kmer_freq of 99.9% virus is less than 1.25.
7. **Contamination**: contamination rate
8. **Provirus**: Whether the sequence is a provirus
9. **Pure_viral**: High quality or Medium quality or Low quality


<a name="vOTU"></a>
### 📘&nbsp; vOTU grouping

```
final_prediction
├── ANI_based_vOTU.tsv (ANI-based)
└── AAI_based_vOTU.tsv (AAI-based)

```

The main output `xxx_based_vOTU.tsv` is generated in tabular-separated (TSV) format composed of four fields:
```
Sequence        vOTU            Representative  Length
contig_33       group_19        contig_33       49448
contig_34       group_19        contig_33       4484
```
1. **Accession**: the accession or the name of the input contigs.
2. **vOTU**: the cluster ID.
3. **Representative**: the representative genome.
4. **Length**: the length of input contigs.


<a name="Tree"></a>
### 📙&nbsp; Pylogenetic tree

```
final_prediction
├── combined_marker.msa (if msa =='Y')    || concatenate the MSA between different marker
├── combined.tree (if tree == 'Y')        || phylogenetic tree based on FastTree
└── tree_supplementary
    ├── found_marker_xxx_combined_db.fa  || the found marker and database marker
    └── marker_stats_db.tsv              || database marker metadata (with --msa Y --msadb Y)
```
The source file for `marker_stats_db.tsv` is `marker/marker_stats.tsv` in the database directory. `--msadb` defaults to `Y`.

<a name="special"></a>
### 📓&nbsp; Special usage of PhaBOX outputs
Some outputs from PhaBOX can help you to draw figures for your research. We will show some examples below. Hope they will help



#### Portein visualization
The protein annotation file `gene_annotation.tsv` can be used to generate the protein organization using [PyGenomeViz](https://github.com/moshi4/pyGenomeViz).

```
# Make sure you have installed the PyGenomeViz
# pip install pygenomeviz

#Load the data
import pandas as pd
data = pd.read_csv('gene_annotation.tsv', sep='\t')

# Convert your data into a format suitable for pygenomeviz. You need to extract relevant information:
# Extract the relevant columns
annotations = []
for index, row in data.iterrows():
    annotations.append({
        'seq_id': row['Genome'],
        'start': row['Start'],
        'end': row['End'],
        'strand': row['Strand'],
        'annotation': row['Annotation'],
    })

from pygenomeviz import GenomeViz

# Initialize GenomeViz
gv = GenomeViz()

# Add tracks for each sequence/annotation
for ann in annotations:
    # Add a feature track for each sequence ID
    track = gv.add_feature_track(seq_id=ann['seq_id'])
    
    # Add features (annotations) to the track
    track.add_feature(
        start=ann['start'],
        end=ann['end'],
        strand=ann['strand'],
        label=ann['annotation']
    )

# Render the visualization
gv.render()
# Save to a file
gv.savefig('genome_viz.png')
# Or display it
gv.show()
```
An example is:

<div style="text-align: center;">
<img src='imgs/annotation.png'>
</div>

#### Network visualization
The network files `xxx_edges.csv` and `xxx_nodes.csv` can be used to input the [Cytoscape](https://cytoscape.org/). 

```
Step1 Import the network: 
    - Go to File > Import > Table from File
    - select xxx_edges.csv
Step2 Import the network: 
    - Go to File > Import > Table from File
    - select xxx_nodes.csv
Setp3 Adjust the visualization:
    - choose a layout
    - color the nodes
```
An example is:

<div style="text-align: center;">
<img src='imgs/network.png'>
</div>

#### Tree visualization
The tree file `combined.tree` can be used as inputs to [iTOL](https://itol.embl.de/tree/).
The metadata of the reference genes can be found in PhaBOX2's database `marker/marker_stats.tsv`.

An example is:

<div style="text-align: center;">
  <img src='imgs/tree.png' alt='Tree'>
</div>


