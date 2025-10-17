# Oct 17, 2025
If you did not upgrade the database from v2 to v2.1, please also update it as below:
```
wget https://github.com/KennthShang/PhaBOX/releases/download/2.1.0/phabox_db_v2_1.zip
```

> [!IMPORTANT]
> The main upgrade is the host prediction module (CHERRY)
> We have added two major features:
> 1. Provide tRNA-based host prediction results (if bacteria/archaea MAGs are provided)
> 2. Provide a new file `cherry_multihost_prediction.tsv` containing the multi-host prediction results (if bacteria/archaea MAGs are provided)



# June 30, 2025
To use this version, please also update your phabox database as below:
```
wget https://github.com/KennthShang/PhaBOX/releases/download/v2/phabox_db_v2_1.zip
```

> [!IMPORTANT]
>  New functions were added to the taxonomy classification (--phagcn), host prediction (--cherry), and phylogenetic tree (--tree)
>  The taxonomy classification task allows classification of viruses at the species level.
>  The Host prediction task allows the user to provide the GTDB-tk taxonomy file (gtdbtk.tsv) for high-confidence filtering and labeling (--bgtdb gtdbtk.tsv).
>  The phylogenetic tree task allows running MSA and tree construction without genes from the database (--msadb Y or N).
>  A marker_stats.tsv file (information of marker genes in the database) will be copied to the final_prediction folder once the tree task is finished.

New added parameters in `--task cherry`
```
--bgtdb
    Path to the GTDB tsv file of the MAGs || default: None
```

New added parameters in `--task tree`
```
--msadba
    Whether run msa with database || default: Y || Y or N
    Y will run msa on the detected marker genes with the database
    N will run msa on the detected marker genes without the database
```



# March 6, 2025

> [!IMPORTANT]
> New functions were added to the cherry host prediction task
> We also adjust the host prediction logic as below:
> 1. CRISPRs from MAGs (if MAGs were provided)
> 2. BLASTN (prophage) from MAGs (if MAGs were provided)
> 3. Protein organization compared to the viruses in the database
> 4. Kmer frequency compared to MAGs (if MAGs were provided)
> 5. CRISPRs from database


New added parameters in `--task cherry`
```
--prolen
     Minimum alignment length for estimating potential prophage || default: 1000 || range from 0 to 100000
```


# Dec 26, 2024

> [!IMPORTANT]
>  Now, the end-to-end task allow to skip the PhaMer(virus identification). 
>  If users already have the viral contigs as their inputs, they can run end-to-end task using `--skip Y` to skip the virus identification
>  However, please noted that the default parameters is `--skip N`

We also added a log output that tells the user that PhaMer detected no viruses and stopped the following pipelines in the end-to-end task in  `--skip N` condition.


# Dec 9, 2024
### Version 2.1.9
> [!IMPORTANT]
>  Add a new column for the PhaGCN so that bacteriophages can be easily identified now.
>  Set a more flexible mode for diamond alignments


# Dec 6th, 2024
### Version 2.1.8
- Revised some typos in the name of the outputs and Wiki
- Allows more sensitive search during protein alignments
    - This may affect the results.
    - On the benchmark test set, this version improved the recall of the overall performance and the precision will not be affected.


# Nov 27th, 2024
### Version 2.1.7
> [!IMPORTANT]
> Adjust the default parameters for the phylogenetic task
>     - marker alignment coverage `--mcov`: 50
>     - marker alignment identity `--mpident`: 25
- Add message information when the calling program (diamond, blast+, fasttree, etc.) fails. 


# Nov 21th, 2024
### Version 2.1.6
- Revised some typos in the `--help` descriptions
- `Host` nodes are added to the cherry's network for better visualization

# Nov 11th, 2024
### Version 2.1.5
Updates:
- Fixed a bug that `--task tree` will incorrectly combine DNA and Protein sequences in one file
- Fixed some typos in the scripts

# Nov 6th, 2024
### Version 2.1.4
Updates:
- All the `os.system()` are replaced by `subprocess.run()`, providing standard error and return a non-zero exit code in case one of the calls fails.
- Providing a short parameters for `--dbdir` (`-d`) and `--outpth` (`-o`)

# Nov 4th, 2024
### Version 2.1.3
Updates:
- **PhaVIP** will provide an additional output `phavip_prediction.csv`. A detailed explanation of this file can be found via [PhaVIP outputs](https://github.com/KennthShang/PhaBOX/wiki/Outputs#phavip)
- The protein annotation file `gene_annotation.tsv` will provide the alignment identity and coverage information as new columns.
- Fixed a potential issue when running phylogenetic tree (FastTree) in the `tree` task. **Users should re-download the PhaBOX v2 database** if they would like to run the `tree` task. [Download link](https://github.com/KennthShang/PhaBOX/releases/download/v2/phabox_db_v2.zip)
- Fixed a typo in the PhaTYP program.


# Oct 30th, 2024
### Version 2.1.2
Updates:
- **End_to_end** mode will only make predictions on the predicted viruses. For **low-confidence viruses** and non-viruses with a flag **lower than the viral score threshold**, we provide a file named `uncertain_sequences_for_contamination_task.fa`. We suggest the user run the contamination task to check the quality of their sequences first.
- The **contamination** task will provide four more fasta files for users: `low_quality_virus.fa`, `medium_quality_virus.fa`, `high_quality_virus.fa` and a **cropped** `proviruses.fa`. Users can use them to re-run other tasks.


# Oct 29th, 2024
### Version 2.1.1
Updates:

- Integrate the [PhaVIP](https://academic.oup.com/bioinformatics/article/39/Supplement_1/i30/7210437) into phabox2, and provide more detailed protein annotations. In this version, phavip will be automatically called when running end_to_end, phamer, phatyp, phagcn, and cherry. The outputs are named `gene_annotation.tsv` in the `xxx_supplementary` folder.
- **End_to_end/PhaMer** will provide an additional file named `uncertain_sequences_for_contamination_task.fa` and the outputs in the phamer_prediction.tsv will suggest the user run the contamination task to check the quality of these sequences (probability proviruses or novel viruses.
- **CHERRY** will provide a full lineage for the host in either the NCBI or GTDB version. However, because CHERRY is based on sequences from NCBI for prediction, some of them cannot find the corresponding lineage in GTDB.
- **CHERRY** will assign a score of 0 for the unpredicted host now rather than 'nan'.
- Fixed an issue where PhaTYP might not output anything when there was no alignment result for the input sequence.
- Fixed a possible problem when the length of the input sequence is equal to the filtering threshold.
- Revised some typos in the help documents.


# Oct 12th, 2024
### Version 2.1

Updates:

- A vOTU task is added for vOTU grouping. 
- A tree task is added for phylogenetic tree construction.
- Please check the [Options](https://github.com/KennthShang/PhaBOX/wiki/Command-line-options) for detailed information. 
