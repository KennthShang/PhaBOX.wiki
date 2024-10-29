# Oct 29th, 2024
### Version 2.1.1

Updates:

- Integrate the [PhaVIP](https://academic.oup.com/bioinformatics/article/39/Supplement_1/i30/7210437) into phabox2, and provide more detailed protein annotations. In this version, phavip will be automatically called when running end_to_end, phamer, phatyp, phagcn, and cherry. The outputs are named `gene_annotation.tsv` in the `xxx_supplementary` folder.
- PhaMer will provide an additional file named `low_confident_virus.fa` and the outputs in the phamer_prediction.tsv will suggest the user run the contamination task to check the quality of these candidate viruses.
- CHERRY will provide a full lineage for the host in either the NCBI or GTDB version. However, because CHERRY is based on sequences from NCBI for prediction, some of them cannot find the corresponding lineage in GTDB.
- CHERRY will assign a score of 0 for the unpredicted host now rather than 'nan'.
- Fixed an issue where PhaTYP might not output anything when there was no alignment result for the input sequence.
- Fixed a possible problem when the length of the input sequence is equal to the filtering threshold.
- Revised some typos in the help documents.


# Oct 26th, 2024
### Version 2.1

Updates:
    - vOTU and tree modules are added for vOTU grouping and phylogenetic tree construction. Please check the [Options](https://github.com/KennthShang/PhaBOX/wiki/Command-line-options) for detailed information. 
