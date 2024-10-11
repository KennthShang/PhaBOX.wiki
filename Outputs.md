We will detail all the output files of phabox2 and explain the format on this page. Please ensure you have gone through the [Tutorial](https://github.com/bbuchfink/diamond/wiki/1.-Tutorial) first.

All the outputs can be found in the `PATH_TO_OUT/final_prediction/` folder. According to the `--task` you run, the total number of files may differ:

# 📈&nbsp; general outputs
If you are running `--task` with `end_to_end`, `phamer`, `phagcn`, `cherry`, and `phatyp`, except for the prediction file, you will have another three files in the `final_prediction` folder:

```bash
1. alignment_results.tab: header [qseqids,sseqid,pident,length,mismatch,gapopen,qstart,qend,sstart,send,evalue]
           DIAMOND BLASTP results of the protein alignments with parameters: `--outfmt 6 --evalue 1e-5 --query-cover 50 --subject-cover 50`.
 
2. all_predicted_protein.fa: FASTA format
           predicted proteins of the input contigs using prodigal-gv -p meta

3. gene_annotation.tsv: header [Genome,ORF,Start,End,Strand,GC,Annotation]
           Gene annotation file according to the alignment results.
```

# 📈&nbsp; outputs for specific task

### ⌛️&nbsp; end_to_end
```bash
1. final_prediction_summary.tsv: header [Accession,Length,Pred,Proportion,PhaMerScore,PhaMerConfidence,Lineage,PhaGCNScore,Genus,GenusCluster,TYPE,PhaTYPScore,Host,CHERRYScore,Method]
            A file that merges all the prediction files from phamer, phagcn, cherry, phatyp
```

### ⌛️&nbsp; phamer
In `--task phamer` and `--task end_to_end`, a fasta file containing all the predicted viruses is provided:
```bash
1. predicted_virus.fa: FASTA format
```


### ⌛️&nbsp; phagcn & cherry
If you run end_to_end, phagcn, or cherry in phabox2, the program will generate similarity networks for the virus sequences. There are two TSV files that can be used for visualization:

```bash
1. [task]_network_edges.tsv: header [Source,Target,Weight]
2. [task]_network_nodes.tsv: header [Accession,Genus,TYPE]
```

We suggest you use [Cytoscape](https://cytoscape.org/) to visualize the network since these two files are in the standard format as inputs. Please try:
```bash
1. Go to File > Import > Network > File
2. Select your [task]_network_edges.tsv file
3. Go to File > Import > Table > File
4. Select your [task]_network_nodes.tsv file
5. Ensure the Accession column is mapped to the corresponding node attribute in Cytoscape.
```
A detailed tutorial on how to use Cytoscape can be found via [here](https://github.com/miriamposner/cytoscape_tutorials)


### ⌛️&nbsp; contamination
If you are running `--task contamination`, except for the main results `contamination.tsv`, there are four files that related to the contamination analysis can be found:
```
1. candidate_prophage.tsv: header [Accession,Contig_length,Total_genes,Viral_genes,Prokaryotic_genes,Provirus,Contamination,Proviral_length,Host_length,Region_types,Region_lengths,Region_coords_bp,Region_coords_genes,Region_viral_genes,Region_prokaryotic_genes]
2. marker_gene_from_contamination_search.tsv: header [Accession,Gene_num,Start,End,Strand,GC,marker_label,marker_name,Evalue,Score]
3. proviruses.fa: FASTA format
```
