Table of Contents
=================
* [📚&nbsp; End to end task](#general)
* [📕&nbsp; Virus identification](#phamer)
* [📕&nbsp; Taxonomy classification](#phagcn)
* [📕&nbsp; Host prediction](#cherry)
* [📕&nbsp; Lifestyle Prediction](#phatye)
* [📗&nbsp; Contamination](#contamination)
* [📘&nbsp; vOTU grouping](#vOTU)
* [📙&nbsp; Phylogenetic tree](#Tree)


All the outputs can be found in the `PATH_TO_OUT/final_prediction/` folder. According to the `--task` you run, the total number of files may differ.



<a name="general"></a>
## 📚&nbsp; End to end task

```
final_prediction
├── final_prediction_summary.tsv
├── phamer_supplementary
│   ├── all_predicted_contigs.fa
│   ├── all_predicted_protein.fa
│   ├── predicted_virus.fa
│   ├── predicted_virus_protein.fa
│   ├── alignment_results.tab
│   └── gene_annotation.tsv
├── phagcn_supplementary
│   ├── phagcn_network_edges.tsv
│   └── phagcn_network_nodes.tsv
├── cherry_supplementary
│   ├── cherry_network_edges.tsv
│   └── cherry_network_nodes.tsv
└── phatye_supplementary
```

<a name="phamer"></a>
### 📕&nbsp; PhaMer (Virus identification)


```
final_prediction
├── phamer_prediction.tsv
└── phamer_supplementary
    ├── all_predicted_contigs.fa
    ├── all_predicted_protein.fa
    ├── predicted_virus.fa
    ├── predicted_virus_protein.fa
    ├── alignment_results.tab
    └── gene_annotation.tsv
```

<a name="phagcn"></a>
### 📕&nbsp; PhaGCN (Taxonomy)
```
final_prediction
├── phagcn_prediction.tsv
└── phagcn_supplementary
    ├── all_predicted_contigs.fa
    ├── all_predicted_protein.fa
    ├── alignment_results.tab
    ├── gene_annotation.tsv
    ├── phagcn_network_edges.tsv
    └── phagcn_network_nodes.tsv

```

<a name="cherry"></a>
### 📕&nbsp; CHERRY (Host)
```
final_prediction
├── cherry_prediction.tsv
└── cherry_supplementary
    ├── all_predicted_contigs.fa
    ├── all_predicted_protein.fa
    ├── alignment_results.tab
    ├── gene_annotation.tsv
    ├── cherry_network_edges.tsv
    └── cherry_network_nodes.tsv

```

<a name="phatye"></a>
### 📕&nbsp; PhaTYP (Lifestyle)
```
final_prediction
├── phatye_prediction.tsv
└── phatye_supplementary
    ├── all_predicted_contigs.fa
    ├── all_predicted_protein.fa
    ├── alignment_results.tab
    └── gene_annotation.tsv

```

<a name="contamination"></a>
### 📗&nbsp; Contamination
```
final_prediction
├── contamination_prediction.tsv
└── contamination_supplementary
    ├── proviruses.fa
    ├── candidate_prophage.tsv
    └── marker_gene_from_contamination_search.tsv

```


<a name="vOTU"></a>
### 📘&nbsp; vOTU grouping

```
final_prediction
├── ANI_based_vOTU.tsv (ANI-based)
└── AAI_based_vOTU.tsv (AAI-based)

```

<a name="Tree"></a>
### 📙&nbsp; Pylogenetic tree

```
final_prediction
├── combined_marker.msa (if msa =='Y')
├── combined.tree (if tree == 'Y')
└── tree_supplementary
    └── finded_marker_xxx_combined_db.fa
```
